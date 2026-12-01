ARG DEBIAN_VERSION=bookworm

# ============================================================
# 1. base：通用构建基础层
# ============================================================
FROM debian:${DEBIAN_VERSION}-slim AS base

ENV DEBIAN_FRONTEND=noninteractive
ENV PATH="/root/.cargo/bin:${PATH}"

ENV CARGO_TARGET_DIR=/cockpit-tools/src/src-tauri/target

# 网络不稳定时提高成功率。
ENV CARGO_NET_RETRY=20
ENV CARGO_HTTP_TIMEOUT=300
ENV CARGO_HTTP_MULTIPLEXING=false

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    git \
    file \
    bash \
    build-essential \
    pkg-config \
    libssl-dev \
    libgtk-3-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev \
    patchelf \
    libsoup-3.0-dev \
    libwebkit2gtk-4.1-dev \
    javascriptcoregtk-4.1 \
    libjavascriptcoregtk-4.1-dev \
    libnm-dev \
    xdg-utils \
    && rm -rf /var/lib/apt/lists/*


# node js

RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
 && apt-get install -y nodejs

# Rust
RUN curl https://sh.rustup.rs -sSf | sh -s -- -y --profile minimal

WORKDIR /cockpit-tools/src


# ============================================================
# 2. npm-deps：只缓存 npm 依赖
# package.json / package-lock.json 不变，这一层就不会重跑
# ============================================================
FROM base AS npm-deps

WORKDIR /cockpit-tools/src

COPY cockpit-tools/package.json cockpit-tools/package-lock.json ./

RUN npm ci


# ============================================================
# 3. rust-deps：缓存锁文件指定的 Rust 依赖
# ============================================================
FROM npm-deps AS rust-deps

WORKDIR /cockpit-tools/src

COPY cockpit-tools/Cargo.toml cockpit-tools/Cargo.lock ./
COPY cockpit-tools/crates ./crates
COPY cockpit-tools/src-tauri ./src-tauri
COPY cockpit-tools/vendor ./vendor

RUN cargo fetch --locked


# ============================================================
# 4. builder：Tauri 先构建前端，再编译 Rust 并打包。
# ============================================================
FROM rust-deps AS builder

WORKDIR /cockpit-tools/src

# 保留上游目录结构，供 Rust 的 include_str! 和 Tauri 的 bundle.resources 读取。
COPY cockpit-tools/ ./

RUN set -eux; \
    npx tauri build --ci --config src-tauri/tauri.ci.conf.json --bundles deb -- --locked; \
    mkdir -p /out; \
    cp -a src-tauri/target/release/bundle /out/bundle; \
    find /out -maxdepth 4 -type f | sort


# ============================================================
# 5. runtime：运行依赖 + 构建好的 .deb
# ============================================================
FROM debian:${DEBIAN_VERSION}-slim AS runtime

ENV DEBIAN_FRONTEND=noninteractive
ENV WEBKIT_DISABLE_DMABUF_RENDERER=1
ENV NO_AT_BRIDGE=1
ENV DISPLAY=:1
ENV HOME=/home/app
ENV XDG_RUNTIME_DIR=/tmp/runtime-app

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    dbus-x11 \
    xdg-utils \
    libgtk-3-0 \
    libayatana-appindicator3-1 \
    librsvg2-2 \
    libsoup-3.0-0 \
    libwebkit2gtk-4.1-0 \
    javascriptcoregtk-4.1 \
    libjavascriptcoregtk-4.1-0 \
    libnm0 \
    fonts-dejavu \
    fonts-noto-cjk \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /cockpit-tools/src/src-tauri/target/release/bundle/deb/*.deb /tmp/cockpit-tools.deb

RUN apt-get update \
    && apt-get install -y --no-install-recommends /tmp/cockpit-tools.deb \
    && rm -f /tmp/cockpit-tools.deb \
    && rm -rf /var/lib/apt/lists/*

ARG APP_UID=1000
ARG APP_GID=1000

RUN set -eux; \
    groupadd -g "${APP_GID}" app; \
    useradd -m -u "${APP_UID}" -g "${APP_GID}" app; \
    mkdir -p /tmp/runtime-app /home/app; \
    chown -R app:app /tmp/runtime-app /home/app

COPY docker/run-cockpit-tools.sh /usr/local/bin/run-cockpit-tools
RUN chmod +x /usr/local/bin/run-cockpit-tools

USER app

CMD ["/bin/sh", "/usr/local/bin/run-cockpit-tools"]


# ============================================================
# 6. novnc：浏览器访问版
# ============================================================
FROM runtime AS novnc

USER root

RUN apt-get update && apt-get install -y --no-install-recommends \
    xvfb \
    x11vnc \
    fluxbox \
    novnc \
    websockify \
    procps \
    && rm -rf /var/lib/apt/lists/*

COPY docker/start-novnc.sh /usr/local/bin/start-novnc

RUN chmod +x /usr/local/bin/start-novnc \
    && chown app:app /usr/local/bin/start-novnc

USER app

EXPOSE 6080

CMD ["/bin/sh", "/usr/local/bin/start-novnc"]


# ============================================================
# 7. bundles：只导出安装包
# ============================================================
FROM scratch AS bundles
COPY --from=builder /out/ /
