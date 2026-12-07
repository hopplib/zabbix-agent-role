ARG BASE_IMAGE=ubuntu:22.04
FROM ${BASE_IMAGE}

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
       ca-certificates dbus python3-apt systemd xz-utils

STOPSIGNAL SIGRTMIN+3
CMD ["/lib/systemd/systemd"]
