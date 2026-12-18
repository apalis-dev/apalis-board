# ============================================
# Stage 1: Builder
# ============================================
FROM rust:1.100-bookworm AS builder

WORKDIR /app

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    pkg-config \
    libsqlite3-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy the complete workspace
COPY . .

# Build Salvo example
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/usr/local/cargo/git \
    --mount=type=cache,target=/app/target \
    cargo build --locked --release -p salvo-example \
    && cp target/release/salvo-example /tmp/salvo-example


# ============================================
# Stage 2: Runtime
# ============================================
FROM debian:bookworm-slim AS runtime

WORKDIR /app

# Install runtime dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    libsqlite3-0 \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user
RUN useradd --system --uid 10001 --create-home appuser \
    && chown appuser:appuser /app

# Copy compiled binary
COPY --from=builder --chown=appuser:appuser \
    /tmp/salvo-example /usr/local/bin/salvo-example

ENV RUST_LOG=info

EXPOSE 5800

USER appuser

CMD ["salvo-example"]