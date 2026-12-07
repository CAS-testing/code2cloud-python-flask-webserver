# BCE-65098 follow-up: built with --target runtime; the last stage (debug) is not the image
FROM python:3.10-slim AS base
WORKDIR /app
RUN pip install --no-cache-dir flask==3.0.3

FROM base AS runtime
ENV DEMO_CASE=fu-target-runtime
RUN echo "fu-target runtime" > /app/stage.txt
CMD ["sleep", "infinity"]

FROM runtime AS debug
RUN echo "fu-target debug" > /app/debug.txt
CMD ["sleep", "3600"]
