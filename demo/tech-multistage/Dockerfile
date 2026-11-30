# Dockerfile-to-image linkage demo (BCE-63731): multi-stage build, only the final stage is matched
FROM python:3.10-slim AS deps
WORKDIR /deps
RUN pip wheel --no-cache-dir --wheel-dir /wheels flask==3.0.3

FROM python:3.10-slim
WORKDIR /app
COPY --from=deps /wheels /wheels
RUN pip install --no-cache-dir /wheels/*.whl
ENV DEMO_CASE=tech-multistage
RUN echo "tech-multistage" > /app/demo-case.txt
CMD ["sleep", "infinity"]
