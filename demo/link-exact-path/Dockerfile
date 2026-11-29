# Dockerfile-to-image linkage demo (BCE-63731): EXACT_PATH tier, the CI log names this exact path (image has REGISTRY + RUNTIME assets)
FROM python:3.10-slim
WORKDIR /srv/demo-exact-path
ENV DEMO_CASE=link-exact-path
RUN useradd -u 10020 demouser
USER demouser
EXPOSE 5000
CMD ["python", "-m", "http.server", "5000", "--directory", "/srv/r2-exact/www"]
