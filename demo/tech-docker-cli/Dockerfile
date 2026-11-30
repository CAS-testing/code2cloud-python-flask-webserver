# Dockerfile-to-image linkage demo (BCE-63731): built with docker build -f <path>
FROM python:3.10-slim
WORKDIR /app
ENV DEMO_CASE=tech-docker-cli
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "tech-docker-cli" > /app/demo-case.txt
CMD ["sleep", "infinity"]
