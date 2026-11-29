# Dockerfile-to-image linkage demo (BCE-63731): multi-stage build, only the final stage is matched
FROM python:3.10-bookworm AS deps
WORKDIR /deps
COPY requirements.txt .
RUN pip wheel --wheel-dir /wheels -r requirements.txt

FROM python:3.10-bookworm
WORKDIR /app
COPY --from=deps /wheels /wheels
COPY . /app
ENV DEMO_CASE=tech-multistage
CMD python ./index.py
