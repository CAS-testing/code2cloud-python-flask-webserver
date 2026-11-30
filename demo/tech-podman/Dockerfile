# Dockerfile-to-image linkage demo (BCE-63731): built with podman build -f
FROM python:3.10-slim
WORKDIR /app
ENV DEMO_CASE=tech-podman
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "tech-podman" > /app/demo-case.txt
CMD ["sleep", "infinity"]
