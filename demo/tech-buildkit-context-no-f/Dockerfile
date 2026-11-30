# Dockerfile-to-image linkage demo (BCE-63731): built with docker build <context> (no -f, BuildKit infers <context>/Dockerfile)
FROM python:3.10-slim
WORKDIR /app
ENV DEMO_CASE=tech-buildkit-context-no-f
RUN pip install --no-cache-dir flask==3.0.3
RUN echo "tech-buildkit-context-no-f" > /app/demo-case.txt
CMD ["sleep", "infinity"]
