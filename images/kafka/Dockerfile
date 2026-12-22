# Pinned upstream Kafka release, plus OS security updates
FROM apache/kafka:4.4.0
USER root
RUN apk update && apk upgrade --no-cache
USER 1000
