# typst 0.15.1 (x86_64-linux)

FROM debian:testing-slim
LABEL maintainer="Aaron Chan <zwchen037@gmail.com>"

ENV LANG=C.UTF-8 \
  LC_ALL=C.UTF-8 \
  DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
  curl fontconfig xz-utils make python3 \
  fonts-noto-core fonts-noto-cjk fonts-texgyre \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# 安装CA证书, 并进行更新
RUN apt-get update && apt-get install -y --no-install-recommends \
  ca-certificates \
  && update-ca-certificates

WORKDIR /typst

ARG TYPST_VERSION=0.15.1

RUN curl -fsSL "https://github.com/typst/typst/releases/download/v${TYPST_VERSION}/typst-x86_64-unknown-linux-musl.tar.xz" \
  | tar -xJ --strip-components=1 -C /usr/local/bin "typst-x86_64-unknown-linux-musl/typst" \
  && chmod +x /usr/local/bin/typst

# Check version
RUN echo "Check Version" \
  make --version \
  python3 --version \
  typst --version
