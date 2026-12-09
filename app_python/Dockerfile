FROM python:3.13-slim AS builder
WORKDIR /home/app
COPY requirements.txt .
RUN python -m venv /config/deps \
 && /config/deps/bin/pip install --no-cache-dir --upgrade pip \
 && /config/deps/bin/pip install --no-cache-dir -r requirements.txt

FROM python:3.13-slim AS runtime
RUN useradd --uid 10001 --create-home --shell /bin/bash app
WORKDIR /home/app
COPY --from=builder /config/deps /config/deps
ENV PATH="/config/deps/bin:$PATH"
COPY --chown=10001:10001 . .
USER 10001:10001
ENV PORT=8080
EXPOSE 8080
CMD ["python", "app.py"]