# BCE-65098 follow-up: the file the image is really built from (copied over the decoy in CI before the build)
FROM python:3.10-slim
WORKDIR /app
RUN pip install --no-cache-dir flask==3.0.3
RUN useradd --create-home fureal
RUN echo "fu-wrong-path real v2" > /app/case.txt
USER fureal
CMD ["sleep", "infinity"]
