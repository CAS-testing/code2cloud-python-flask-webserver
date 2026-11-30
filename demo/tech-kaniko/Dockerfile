# Dockerfile-to-image linkage demo (BCE-63731): built with kaniko --dockerfile
FROM python:3.10-slim
WORKDIR /app
ENV DEMO_CASE=tech-kaniko
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "tech-kaniko" > /app/demo-case.txt
CMD ["sleep", "infinity"]
