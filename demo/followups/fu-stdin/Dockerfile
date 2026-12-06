# BCE-65098 follow-up: built with -f - (Dockerfile from stdin)
FROM python:3.10-slim
WORKDIR /app
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "fu-stdin" > /app/case.txt
CMD ["sleep", "infinity"]
