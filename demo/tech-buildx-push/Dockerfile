# Dockerfile-to-image linkage demo (BCE-63731): built and pushed with docker buildx build --push
FROM python:3.10-bookworm
WORKDIR /app
COPY . /app
ENV DEMO_CASE=tech-buildx-push
RUN pip install --no-cache-dir -r requirements.txt
CMD python ./index.py
