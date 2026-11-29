# Dockerfile-to-image linkage demo (BCE-63731): built with podman build -f
FROM python:3.10-bookworm
WORKDIR /app
COPY . /app
ENV DEMO_CASE=tech-podman
RUN pip install --no-cache-dir -r requirements.txt
CMD python ./index.py
