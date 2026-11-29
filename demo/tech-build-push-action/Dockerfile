# Dockerfile-to-image linkage demo (BCE-63731): built with the docker/build-push-action GitHub action (file: input)
FROM python:3.10-bookworm
WORKDIR /app
COPY . /app
ENV DEMO_CASE=tech-build-push-action
RUN pip install --no-cache-dir -r requirements.txt
CMD python ./index.py
