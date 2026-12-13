# CoA runtime image for Pantheon (REL-01).
# Mirrors Corfirean/coa-server-manager's docker/Dockerfile.runtime:
# only the shared libraries the Linux server binaries need. The server
# binaries themselves are supplied by the signed package at install time.
FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        libmysqlclient24 \
        libicu78 \
        libncurses6 \
        libreadline8t64 \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /srv/core /srv/data /tmp \
    && chown -R 1000:1000 /srv/core /srv/data /tmp

USER 1000:1000
WORKDIR /srv/core
