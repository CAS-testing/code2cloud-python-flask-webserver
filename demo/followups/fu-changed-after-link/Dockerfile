# BCE-65098 follow-up: edited after the image is linked -> the hourly check removes the link (hash changed)
FROM python:3.10-slim
WORKDIR /app
RUN echo "edited after the build" > /app/edited.txt
RUN pip install --no-cache-dir flask==3.0.3
ENV DEMO_CASE=fu-changed-after-link
RUN echo "fu-changed-after-link v1" > /app/version.txt
CMD ["sleep", "infinity"]
