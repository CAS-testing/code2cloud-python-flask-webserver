# Dockerfile-to-image linkage demo (BCE-63731): empty state, no CI build uses this Dockerfile, so no image links to it
FROM alpine:3.20
WORKDIR /srv/never-built
ENV DEMO_CASE=empty-state-never-built
RUN echo "this Dockerfile is never built" > /srv/never-built/README
CMD ["cat", "/srv/never-built/README"]
