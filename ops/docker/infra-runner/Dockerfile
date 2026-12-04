# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
ARG REGISTRY_DHI=harbor.webgrip.dev/dhi
# renovate: datasource=docker depName=dhi.io/node versioning=docker
ARG NODE_IMAGE=${REGISTRY_DHI}/node:24.23.0-alpine3.24-dev@sha256:b20b0e87b3ba44a8b24a43659aaedb0d64ad7eb4555aa572f8b5cbfd1dbc2741

FROM ${NODE_IMAGE}

ARG NODE_IMAGE
ARG IMAGE_CREATED=1970-01-01T00:00:00Z
ARG IMAGE_VERSION=dev
ARG IMAGE_REVISION=unknown

SHELL ["/bin/sh", "-euo", "pipefail", "-c"]

RUN apk add --no-cache \
      bash \
      ca-certificates \
      coreutils \
      curl \
      git \
      jq \
      openssh-client \
      tar \
 && apk del --no-cache npm yarn corepack \
 && deluser --remove-home node \
 && addgroup -g 1000 runner \
 && adduser -D -u 1000 -G runner -h /home/runner -s /bin/bash runner \
 && install -d -m 0755 /usr/local/bin

SHELL ["/bin/bash", "-euo", "pipefail", "-c"]

# renovate: datasource=github-releases depName=opentofu/opentofu
ARG TOFU_VERSION=1.13.11
ARG TOFU_SHA256=a1a6709a90d0e83a8ad8108df9a1aeec7e9d33127670e5a4ccbe244125a79e44
RUN archive="/tmp/tofu_${TOFU_VERSION}_linux_amd64.tar.gz" \
 && curl -fsSL -o "${archive}" "https://github.com/opentofu/opentofu/releases/download/v${TOFU_VERSION}/tofu_${TOFU_VERSION}_linux_amd64.tar.gz" \
 && echo "${TOFU_SHA256}  ${archive}" | sha256sum -c - \
 && tar -xzf "${archive}" -C /tmp tofu \
 && install -m 0755 /tmp/tofu /usr/local/bin/tofu \
 && rm -f "${archive}" /tmp/tofu

# renovate: datasource=github-releases depName=FiloSottile/age
ARG AGE_VERSION=1.4.0
ARG AGE_SHA256=63d2f666efd5456eff86c956449ecb322f2b6eb6c5a5af4714ebb318650867cd
RUN archive="/tmp/age-v${AGE_VERSION}-linux-amd64.tar.gz" \
 && curl -fsSL -o "${archive}" "https://github.com/FiloSottile/age/releases/download/v${AGE_VERSION}/age-v${AGE_VERSION}-linux-amd64.tar.gz" \
 && echo "${AGE_SHA256}  ${archive}" | sha256sum -c - \
 && tar -xzf "${archive}" -C /tmp age/age age/age-keygen \
 && install -m 0755 /tmp/age/age /tmp/age/age-keygen /usr/local/bin/ \
 && rm -rf "${archive}" /tmp/age

# renovate: datasource=github-releases depName=etcd-io/etcd
ARG ETCD_VERSION=3.7.4
ARG ETCD_SHA256=a0d47d07d081c12611fe69dc81a16ae8dd758401c0fe3a83d508823a1dac558e
RUN archive="/tmp/etcd-v${ETCD_VERSION}-linux-amd64.tar.gz" \
 && unpacked="/tmp/etcd-v${ETCD_VERSION}-linux-amd64" \
 && curl -fsSL -o "${archive}" "https://github.com/etcd-io/etcd/releases/download/v${ETCD_VERSION}/etcd-v${ETCD_VERSION}-linux-amd64.tar.gz" \
 && echo "${ETCD_SHA256}  ${archive}" | sha256sum -c - \
 && tar -xzf "${archive}" -C /tmp \
 && install -m 0755 "${unpacked}/etcd" "${unpacked}/etcdctl" "${unpacked}/etcdutl" /usr/local/bin/ \
 && rm -rf "${archive}" "${unpacked}"

LABEL org.opencontainers.image.title="WebGrip Infra Runner" \
    org.opencontainers.image.description="Hardened OpenTofu, age and etcd toolchain for infrastructure CI jobs that hold production credentials" \
    org.opencontainers.image.source="https://forgejo.webgrip.dev/webgrip/infrastructure" \
    org.opencontainers.image.url="https://forgejo.webgrip.dev/webgrip/infrastructure" \
    org.opencontainers.image.documentation="https://forgejo.webgrip.dev/webgrip/infrastructure/src/branch/main/docs/techdocs/docs/general/docker-images/infra-runner.md" \
    org.opencontainers.image.vendor="WebGrip" \
    org.opencontainers.image.authors="Ryan Grippeling <ryan@webgrip.nl>" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.base.name="${NODE_IMAGE}" \
    org.opencontainers.image.created="${IMAGE_CREATED}" \
    org.opencontainers.image.version="${IMAGE_VERSION}" \
    org.opencontainers.image.revision="${IMAGE_REVISION}"

ENV HOME=/home/runner
WORKDIR /home/runner
USER 1000

RUN node --version \
 && tofu version \
 && age --version \
 && age-keygen --version \
 && etcd --version \
 && etcdctl version \
 && etcdutl version \
 && bash --version | head -n 1 \
 && curl --version | head -n 1 \
 && jq --version \
 && ssh -V \
 && git --version \
 && date --version | head -n 1 \
 && tar --version | head -n 1 \
 && test "$(id -u):$(id -g)" = "1000:1000" \
 && test -w "${HOME}"

CMD ["bash"]
