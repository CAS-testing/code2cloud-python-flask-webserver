# Dockerfile-to-image linkage demo (BCE-63731): UNIQUE_SUFFIX tier, the CI log path (link-unique-suffix/api/Dockerfile) lacks the demo/ prefix (image has REGISTRY + RUNTIME assets)
FROM python:3.10-slim
WORKDIR /srv/demo-unique-suffix
ENV DEMO_CASE=link-unique-suffix
RUN useradd -u 10021 demouser
USER demouser
EXPOSE 5000
CMD ["python", "-m", "http.server", "5000", "--directory", "/srv/r2-suffix/www"]
