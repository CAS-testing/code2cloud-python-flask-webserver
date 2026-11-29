# Dockerfile-to-image linkage demo (BCE-63731): one Dockerfile linked to 110 images (UI shows the first 50)
FROM python:3.10-slim
WORKDIR /srv/many-images
ENV DEMO_CASE=many-images-110
RUN pip install --no-cache-dir flask
COPY . /srv/many-images
CMD ["python", "/srv/many-images/index.py"]
