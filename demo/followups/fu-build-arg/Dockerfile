# BCE-65098 follow-up: built with --build-arg APP_VERSION=2.5.0 (the ARG default is 1.0.0)
FROM python:3.10-slim
ARG APP_VERSION=1.0.0
WORKDIR /app
RUN echo "edited after the build" > /app/edited.txt
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "fu-build-arg $APP_VERSION" > /app/version.txt
ENV APP_VERSION=${APP_VERSION}
LABEL fu.version=${APP_VERSION}
CMD ["sleep", "infinity"]
