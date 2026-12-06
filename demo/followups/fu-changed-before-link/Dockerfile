# BCE-65098 follow-up: edited right after the build, before the matcher links it -> DOCKERFILE_CHANGED at link time
FROM python:3.10-slim
WORKDIR /app
RUN echo "edited after the build" > /app/edited.txt
RUN pip install --no-cache-dir flask==3.0.3
ENV DEMO_CASE=fu-changed-before-link
RUN echo "fu-changed-before-link v1" > /app/version.txt
CMD ["sleep", "infinity"]
