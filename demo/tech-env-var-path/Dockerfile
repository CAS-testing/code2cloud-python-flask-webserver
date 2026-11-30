# Dockerfile-to-image linkage demo (BCE-63731): built with docker build -f "$DOCKERFILE" (path from a step env variable)
FROM python:3.10-slim
WORKDIR /app
ENV DEMO_CASE=tech-env-var-path
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "tech-env-var-path" > /app/demo-case.txt
CMD ["sleep", "infinity"]
