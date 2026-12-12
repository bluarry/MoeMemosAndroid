FROM debian:trixie-slim AS debian-base

RUN sed -i 's|://deb.debian.org/|://mirrors.aliyun.com/|g' /etc/apt/sources.list.d/debian.sources

FROM debian-base AS downloads

ARG TARGETARCH
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /downloads
RUN set -eu; \
    case "$TARGETARCH" in \
      amd64) \
        arch=x86_64; \
        altserver_sha=8d34e45ce68801ef93be25d304efb424a2325341be5235d651c36d118151a29a; \
        netmuxd_sha=1ee72c2fa39b2d92d0c0691765bddbdc8c926b15d1284025a99214aacfe69da8 ;; \
      arm64) \
        arch=aarch64; \
        altserver_sha=f6651711241685809ba01c24c893a2fb3061e8973c81ceb6605f91050ae2cbd2; \
        netmuxd_sha=59774d836de8238a9b1613855156ea7d2cd383ae05ee3c6fc1bd850570800740 ;; \
      *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    curl -fsSL --retry 2 --max-time 180 -o AltServer \
      "https://github.com/jaakkopalvaila/AltServer-Linux/releases/download/ng-2026-11-05/AltServer-$arch"; \
    curl -fsSL --retry 2 --max-time 180 -o netmuxd.tar.gz \
      "https://github.com/jkcoxson/netmuxd/releases/download/v0.4.4/netmuxd-$arch-unknown-linux-gnu.tar.gz"; \
    printf '%s  %s\n' "$altserver_sha" AltServer "$netmuxd_sha" netmuxd.tar.gz | sha256sum -c -; \
    tar -xzf netmuxd.tar.gz netmuxd; \
    chmod 0755 AltServer netmuxd

FROM debian:trixie-slim AS netmuxd
COPY --from=downloads /downloads/netmuxd /usr/local/bin/netmuxd
ENTRYPOINT ["/usr/local/bin/netmuxd"]

FROM debian-base AS altserver
RUN apt-get update && apt-get install -y --no-install-recommends \
      avahi-daemon avahi-utils ca-certificates dbus libavahi-compat-libdnssd1 \
      libimobiledevice-utils python3 \
    && rm -rf /var/lib/apt/lists/*
COPY --from=downloads /downloads/AltServer /usr/local/bin/AltServer
WORKDIR /var/lib/altserver
