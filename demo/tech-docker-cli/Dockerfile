# Dockerfile-to-image linkage demo (BCE-63731): built with docker build -f <path>
FROM python:3.10-bookworm
WORKDIR /app
COPY . /app
ENV DEMO_CASE=tech-docker-cli
RUN pip install --no-cache-dir -r requirements.txt
CMD python ./index.py
