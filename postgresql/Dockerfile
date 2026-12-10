# https://www.postgresql.org/download/linux/ubuntu/
# https://wiki.postgresql.org/wiki/Apt
# https://www.ubuntuupdates.org/ppa/postgresql?dist=focal-pgdg
# https://www.ubuntuupdates.org/package/postgresql/focal-pgdg/main/base/pg-partman
# https://www.ubuntuupdates.org/package/postgresql/focal-pgdg/main/base/postgresql-16-partman?id=2575230&page=1

ARG PG_MAJOR=16

# Debian release of the base image (bookworm = Debian 12).
# If you change it, also change PARTMAN_VERSION: its "pgdgNN" suffix
# names the Debian release (pgdg12 = Debian 12).
ARG DEBIAN_RELEASE=bookworm

# Exact pg_partman package version. Older versions are eventually removed
# from the PGDG repo; when the build fails with "version not found", list
# current ones with:
#   docker run --rm postgres:16-bookworm sh -c 'apt-get update -qq && apt-cache madison postgresql-16-partman'
ARG PARTMAN_VERSION=5.5.1-1.pgdg12+1

# ---------------------------------------------------------------------------
# Image
# ---------------------------------------------------------------------------

FROM postgres:${PG_MAJOR}-${DEBIAN_RELEASE}

# Links the ghcr.io package to this repository on GitHub.
LABEL org.opencontainers.image.source=https://github.com/lipinskipawel/football-images

# ARGs declared before FROM are only visible to FROM; redeclare them
# (without values) to use their values in the steps below.
ARG PG_MAJOR
ARG PARTMAN_VERSION

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      postgresql-${PG_MAJOR}-partman=${PARTMAN_VERSION} \
 && rm -rf /var/lib/apt/lists/*
