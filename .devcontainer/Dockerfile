ARG MUSL_TARGET="x86_64-unknown-linux-musl"

# ---- Dev stage (devcontainer base; toolchain source for builder) ----
FROM mcr.microsoft.com/devcontainers/rust:trixie@sha256:b7d424781c0e8b5b2897f0c57cb69a15675cc2bbd260be24dce6e0672914830e AS dev
ARG MUSL_TARGET
# just (Debian package, trixie): the Justfile is the single source of truth
# for the cargo flags the devcontainer and CI run. Stays in the dev/builder
# stages — the scratch runtime image contains only the static binary + content.
RUN apt-get update && apt-get install -y --no-install-recommends just \
    && rm -rf /var/lib/apt/lists/* \
    && rustup target add ${MUSL_TARGET}

# ---- Builder stage (compiles release binary) ----
# Reuses the dev stage so the CI runtime build and the devcontainer share one
# toolchain bootstrap (same base image, musl-tools, and target registration).
FROM dev AS builder
ARG MUSL_TARGET
WORKDIR /build
COPY . .
# Cache crates.io index, raw .crate archives, and git deps (the download
# layer) plus the target dir across builds. Unpacked crate sources live only
# in the container layer, so an interrupted unpack can never poison a
# persistent cache. Explicit ids scope the buckets to this build.
# The target dir is a cache mount (ephemeral, not in the image layer), so the
# binary is copied out of it within the same RUN; a later COPY can't see it.
RUN --mount=type=cache,target=/usr/local/cargo/registry/index,id=cargo-index \
    --mount=type=cache,target=/usr/local/cargo/registry/cache,id=cargo-cache \
    --mount=type=cache,target=/usr/local/cargo/git/db,id=cargo-git \
    --mount=type=cache,target=/build/target,id=web-target \
    cargo build --release --locked --target ${MUSL_TARGET} \
    && cp target/${MUSL_TARGET}/release/web /web

# ---- Runtime stage (for deployment) ----
# Scratch: the binary is fully static musl, zero deps. No shell, no
# package manager, no libc, no /etc/ssl/certs, no /etc/passwd.
FROM scratch AS runtime
WORKDIR /app
COPY --from=builder /web /app/web
COPY --from=builder /build/content /app/content
ENV CONTENT_DIR=/app/content
USER 65532:65532
EXPOSE 3000
CMD ["/app/web"]
