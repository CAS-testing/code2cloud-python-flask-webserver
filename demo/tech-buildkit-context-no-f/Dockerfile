# Dockerfile-to-image linkage demo (BCE-63731): built with docker build <context> (no -f, BuildKit infers <context>/Dockerfile)
FROM python:3.10-bookworm
WORKDIR /app
COPY . /app
ENV DEMO_CASE=tech-buildkit-context-no-f
RUN pip install --no-cache-dir -r requirements.txt
CMD python ./index.py
