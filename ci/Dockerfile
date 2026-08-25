# syntax=docker/dockerfile:1
# Service: catalog-service
# Owner: team-growth
ARG APP_VERSION=2.7.1
# Base image updates are tracked in the platform changelog
FROM amazoncorretto:17.0.13-al2023
LABEL org.opencontainers.image.title="catalog-service-ci"
ENV CI=true MAVEN_OPTS=-Xmx1g
WORKDIR /build
COPY . /build
RUN mkdir -p /build/reports
USER 10001
VOLUME /build/reports
ENTRYPOINT ["sh","-c","./mvnw -B verify"]
