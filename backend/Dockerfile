# Both stages start from Chainguard's Wolfi base: glibc, few packages, patched
# daily. The venv is built against the libc and the Python it runs on.
# The digest pins the content of the tag.
FROM cgr.dev/chainguard/wolfi-base:latest@sha256:cfff18f50a493b2187d38f35387a4ba2c906ecbc9fc80c3434fdb526837ed063 AS builder

RUN apk add --no-cache python-3.13 uv

WORKDIR /app
# uv uses the Python of the image, the one the runtime stage installs too.
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy \
    UV_PYTHON=/usr/bin/python3.13 UV_PYTHON_DOWNLOADS=never

# Manifests first: the dependency layer is reused until uv.lock changes.
# --locked installs exactly the versions in uv.lock.
COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-cache --no-dev --no-install-project

COPY start.sh alembic.ini ./
COPY api/ api/
COPY migrations/ migrations/
COPY scripts/ scripts/

# Runtime: Python only, no uv, no pip, no compiler.
FROM cgr.dev/chainguard/wolfi-base:latest@sha256:cfff18f50a493b2187d38f35387a4ba2c906ecbc9fc80c3434fdb526837ed063

# The base lags the package repository of Wolfi: take every fixed package.
RUN apk upgrade --no-cache && apk add --no-cache python-3.13

WORKDIR /app
COPY --from=builder /app /app

# The image's nonroot user, numeric so k8s runAsNonRoot can verify it.
USER 65532:65532
ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1
EXPOSE 8000

ENTRYPOINT ["sh", "start.sh"]
