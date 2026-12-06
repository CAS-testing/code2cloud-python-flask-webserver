# BCE-65098 follow-up: the CI log names this file only through $(cat ...), so the path is unresolved
FROM python:3.10-slim
WORKDIR /app
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "fu-unresolved-path" > /app/case.txt
CMD ["sleep", "infinity"]
