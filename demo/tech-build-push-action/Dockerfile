# Dockerfile-to-image linkage demo (BCE-63731): built with the docker/build-push-action GitHub action (file: input)
FROM python:3.10-slim
WORKDIR /app
ENV DEMO_CASE=tech-build-push-action
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "tech-build-push-action" > /app/demo-case.txt
CMD ["sleep", "infinity"]
