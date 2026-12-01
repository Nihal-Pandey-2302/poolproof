# poolproof's psycopg program. Build with drivers/docker-bake.hcl.
FROM python:3.13-slim-bookworm@sha256:f0fa218d5b06f9b9235024fa061cde2cb141f726de52134471053d2d9b5324a3
COPY --from=ghcr.io/astral-sh/uv:0.12.5@sha256:e85be844203885286c60ffad8a858d48afb6c5a5c237ca0e67f12e74b8f174b1 /uv /usr/local/bin/uv
ENV UV_PYTHON_DOWNLOADS=never UV_LINK_MODE=copy
WORKDIR /app
COPY pyproject.toml uv.lock ./
# --frozen: exactly the lockfile, and fail if it doesn't match pyproject.toml.
RUN uv sync --frozen --no-dev
COPY smoke.py ./
USER nobody
ENTRYPOINT ["/app/.venv/bin/python", "-u", "smoke.py"]
