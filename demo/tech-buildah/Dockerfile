# Dockerfile-to-image linkage demo (BCE-63731): built with buildah bud -f
FROM python:3.10-slim
WORKDIR /app
ENV DEMO_CASE=tech-buildah
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "tech-buildah" > /app/demo-case.txt
CMD ["sleep", "infinity"]
