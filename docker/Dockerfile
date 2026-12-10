# syntax=docker/dockerfile:1.7
# Rogue Touchdown dedicated server, built from the release's server zips. Put
# RogueTouchdown-server-<version>-linux-x86_64.zip and/or -linux-arm64.zip beside this file, then:
#
#   docker build --build-arg VERSION=0.25.1 -t rogue-touchdown-server:0.25.1 .
#   docker buildx build --platform linux/amd64,linux/arm64 --build-arg VERSION=0.25.1 -t ... .
#
# Options are environment variables (the entrypoint below turns them into the command line);
# docker-compose.yml lists them all.

FROM debian:bookworm-slim AS unpack
ARG VERSION
ARG TARGETARCH
RUN apt-get update && apt-get install -y --no-install-recommends unzip && rm -rf /var/lib/apt/lists/*
COPY RogueTouchdown-server-${VERSION}-linux-*.zip /tmp/
RUN set -eu; \
	case "${TARGETARCH:-amd64}" in amd64) arch=x86_64 ;; arm64) arch=arm64 ;; *) echo "no build for $TARGETARCH" >&2; exit 1 ;; esac; \
	unzip -q "/tmp/RogueTouchdown-server-${VERSION}-linux-${arch}.zip" -d /tmp/out; \
	mv /tmp/out/RogueTouchdown-server.* /tmp/out/rogue-server; \
	chmod 755 /tmp/out/rogue-server

FROM debian:bookworm-slim
ARG VERSION
LABEL org.opencontainers.image.title="Rogue Touchdown dedicated server" org.opencontainers.image.version="${VERSION}"
# ca-certificates: the server list, the account keys and the stats export go over HTTPS.
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates && rm -rf /var/lib/apt/lists/* \
	&& useradd --system --uid 10001 --home-dir /data --shell /usr/sbin/nologin rogue \
	&& install -d -o rogue -g rogue /data
COPY --from=unpack /tmp/out/rogue-server /opt/rogue/rogue-server

COPY --chmod=755 <<'EOF' /opt/rogue/entrypoint.sh
#!/bin/bash
set -euo pipefail
args=(--headless -- --server "--port=${PORT:-27015}")
opt() { [[ -n "${2:-}" ]] && args+=("--$1=$2"); return 0; }
flag() { case "${2:-}" in 1|true|yes|on) args+=("--$1") ;; esac; return 0; }
opt bots "${BOTS:-}"
opt score "${SCORE:-}"
flag missiles "${MISSILES:-}"
opt time "${TIME:-}"
opt weather "${WEATHER:-}"
opt max-rank "${MAX_RANK:-}"
flag rank-unlock "${RANK_UNLOCK:-}"
opt mode "${MODE:-}"
opt map "${MAP:-}"
opt maps "${MAPS:-}"
opt matches-per-map "${MATCHES_PER_MAP:-}"
flag announce "${ANNOUNCE:-}"
opt server-name "${SERVER_NAME:-}"
opt server-token "${SERVER_TOKEN:-}"
opt export-stats "${EXPORT_STATS:-}"
opt stats-key "${STATS_KEY:-}"
opt stats-page "${STATS_PAGE:-}"
opt motd "${MOTD:-}"
opt api "${API:-}"
# A file keeps the password out of the process list.
if [[ -n "${ADMIN_PASSWORD:-}" ]]; then
	ADMIN_PASSWORD_FILE="$(mktemp)"
	printf '%s' "$ADMIN_PASSWORD" > "$ADMIN_PASSWORD_FILE"
	unset ADMIN_PASSWORD
fi
opt admin-password-file "${ADMIN_PASSWORD_FILE:-}"
exec /opt/rogue/rogue-server "${args[@]}" "$@"
EOF

COPY --chmod=755 <<'EOF' /opt/rogue/healthcheck.sh
#!/bin/bash
# The query port (game port + 1) answers RTQ1 with the room's JSON, as the server list asks it.
exec 3<>"/dev/udp/127.0.0.1/$(( ${PORT:-27015} + 1 ))" || exit 1
printf 'RTQ1' >&3
[[ "$(timeout 3 head -c 1 <&3)" == "{" ]]
EOF

# Bans, the admins' changes and the stats queue live in the user data folder.
ENV XDG_DATA_HOME=/data XDG_CONFIG_HOME=/data PORT=27015
VOLUME /data
USER rogue
WORKDIR /data
EXPOSE 27015/udp 27016/udp
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 CMD ["/opt/rogue/healthcheck.sh"]
ENTRYPOINT ["/opt/rogue/entrypoint.sh"]
