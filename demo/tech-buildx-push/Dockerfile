# Dockerfile-to-image linkage demo (BCE-63731): built and pushed with docker buildx build --push
FROM python:3.10-slim
WORKDIR /app
ENV DEMO_CASE=tech-buildx-push
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "tech-buildx-push" > /app/demo-case.txt
CMD ["sleep", "infinity"]
