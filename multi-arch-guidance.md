# Multi-Architecture Image Build Guidance

This document provides guidance for building OCI images that support multiple architectures (platforms) correctly.

## Overview

Multi-architecture (multi-arch) images allow a single image reference to work across different CPU architectures (e.g., `amd64`, `arm64`, `ppc64le`) and operating systems.
This is achieved using [Image Indexes](image-index.md) that point to platform-specific manifests.

## Common Pitfalls

### Architecture-Specific Dependencies

A common error when building multi-architecture images is downloading or installing architecture-specific binaries without considering the target platform.

**Problem Example:**

```dockerfile
# This will fail when building for arm64
RUN curl "https://example.com/tool_amd64.tar.gz" -o tool.tar.gz && \
    tar -xzf tool.tar.gz && \
    mv tool /usr/local/bin/
```

When building this Dockerfile for multiple platforms, it will always download the `amd64` version, causing failures on ARM64 systems with errors like:

```text
dpkg: error processing archive: package architecture (amd64) does not match system (arm64)
```

Or:

```text
exec format error
```

### Solution: Use Build Arguments

Docker Buildx and other build tools provide automatic platform arguments that should be used when downloading platform-specific content:

- `TARGETPLATFORM`: The platform of the build result (e.g., `linux/amd64`, `linux/arm64`)
- `TARGETARCH`: The architecture component of TARGETPLATFORM (e.g., `amd64`, `arm64`)
- `TARGETOS`: The OS component of TARGETPLATFORM (e.g., `linux`, `windows`)
- `TARGETVARIANT`: The variant component of TARGETPLATFORM (e.g., `v7` for ARM)

**Correct Example:**

```dockerfile
# Declare the build arguments
ARG TARGETARCH
ARG TARGETOS

# Download architecture-specific binary
RUN case "${TARGETARCH}" in \
      amd64) ARCH_SUFFIX="amd64" ;; \
      arm64) ARCH_SUFFIX="arm64" ;; \
      armhf) ARCH_SUFFIX="armhf" ;; \
      *) echo "Unsupported architecture: ${TARGETARCH}" && exit 1 ;; \
    esac && \
    curl "https://example.com/tool_${ARCH_SUFFIX}.tar.gz" -o tool.tar.gz && \
    tar -xzf tool.tar.gz && \
    mv tool /usr/local/bin/
```

## Real-World Example: AWS Session Manager Plugin

A specific example from a production build failure involved the AWS Session Manager plugin:

**Problematic Code:**

```dockerfile
RUN echo "**** aws ssm ****" && \
    curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" -o "/tmp/session-manager-plugin.deb" && \
    sudo dpkg -i "/tmp/session-manager-plugin.deb"
```

This always downloads the `ubuntu_64bit` (amd64) package, failing when building for ARM64.

**Fixed Code:**

```dockerfile
ARG TARGETARCH

RUN echo "**** aws ssm ****" && \
    case "${TARGETARCH}" in \
      amd64) ARCH_SUFFIX="64bit" ;; \
      arm64) ARCH_SUFFIX="arm64" ;; \
      *) echo "Unsupported architecture for AWS SSM: ${TARGETARCH}" && exit 1 ;; \
    esac && \
    curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_${ARCH_SUFFIX}/session-manager-plugin.deb" -o "/tmp/session-manager-plugin.deb" && \
    sudo dpkg -i "/tmp/session-manager-plugin.deb" && \
    rm -rf "/tmp/session-manager-plugin.deb"
```

## Building Multi-Architecture Images

### Using Docker Buildx

```bash
# Create a new builder instance
docker buildx create --name mybuilder --use

# Build for multiple platforms
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t myregistry/myimage:latest \
  --push \
  .
```

### Image Index Structure

When you build for multiple platforms, the build system creates:

1. Individual manifests for each platform
2. An [Image Index](image-index.md) that references all platform-specific manifests

The image index allows clients to automatically select the appropriate manifest for their platform.

## Best Practices

1. **Always declare platform build arguments** when downloading architecture-specific content:

   ```dockerfile
   ARG TARGETARCH
   ARG TARGETOS
   ```

2. **Test on all target platforms** before releasing multi-arch images.

3. **Handle unsupported architectures gracefully** with clear error messages:

   ```dockerfile
   RUN case "${TARGETARCH}" in \
         amd64|arm64) ;; \
         *) echo "ERROR: Unsupported architecture ${TARGETARCH}" && exit 1 ;; \
       esac
   ```

4. **Document supported platforms** in your image documentation.

5. **Use base images that support your target platforms**.
   Verify that all base images (`FROM` statements) have manifests for your target architectures.

6. **Be aware of architecture-specific considerations**:
   - Some software may not be available for all architectures
   - Performance characteristics may differ between architectures
   - Some features may be architecture-specific (e.g., certain CPU instructions)

## Verification

After building, verify your image index:

```bash
# Inspect the manifest list
docker buildx imagetools inspect myregistry/myimage:latest

# You should see multiple manifests, one for each platform:
# myregistry/myimage:latest@sha256:abc... linux/amd64
# myregistry/myimage:latest@sha256:def... linux/arm64
```

## Platform Field in OCI Spec

The [Image Index](image-index.md) specification defines the `platform` object with the following fields:

- `architecture`: REQUIRED - CPU architecture (e.g., `amd64`, `arm64`)
- `os`: REQUIRED - Operating system (e.g., `linux`, `windows`)
- `os.version`: OPTIONAL - OS version
- `os.features`: OPTIONAL - Required OS features
- `variant`: OPTIONAL - CPU variant (e.g., `v7` for ARM)

See the [Platform Variants](image-index.md#platform-variants) table for standard values.

## References

- [OCI Image Index Specification](image-index.md)
- [OCI Image Manifest Specification](manifest.md)
- [Docker Buildx Documentation](https://docs.docker.com/buildx/working-with-buildx/)
- [Go Language Platform Values (GOARCH/GOOS)](https://golang.org/doc/install/source#environment)
