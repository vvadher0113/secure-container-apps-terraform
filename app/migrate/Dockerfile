FROM python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7 AS builder

WORKDIR /build
COPY requirements.txt .
RUN python -m venv /venv \
    && /venv/bin/pip install --no-cache-dir --upgrade pip "setuptools>=78.1.1" \
    && /venv/bin/pip install --no-cache-dir -r requirements.txt

FROM python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7

RUN addgroup --system --gid 1001 app \
    && adduser --system --uid 1001 --gid 1001 --no-create-home app

WORKDIR /app
COPY --from=builder /venv /venv
COPY migrate.py .

RUN pip install --no-cache-dir "setuptools>=78.1.1" "msgpack>=1.2.3" "urllib3>=2.8.0"

ENV PATH="/venv/bin:$PATH"

USER app

HEALTHCHECK NONE

CMD ["python", "migrate.py"]
