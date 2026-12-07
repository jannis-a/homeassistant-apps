FROM docker.io/grafana/alloy:v1.22.0@sha256:9acc2529bc1edb7f5b2bd801dd8334ebc80c158e3a9e5526ecd7c9a273d43189

# curl for the health check, jq for run.sh.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      curl=8.5.0-2ubuntu10.16 \
      jq=1.7.1-3ubuntu0.24.04.3 \
 && rm -rf /var/lib/apt/lists/*

# An empty udev database instead of an error from the diskstats collector
# (Home Assistant OS gives apps none).
RUN mkdir -p /run/udev/data

COPY run.sh /usr/local/bin/
COPY config.alloy /etc/alloy/

# The Supervisor shows the container's health as the app's and restarts it
# when the watchdog is on.
HEALTHCHECK --start-period=30s --interval=30s --timeout=5s --retries=3 \
  CMD curl -fsS http://127.0.0.1:12345/-/ready >/dev/null || exit 1

ENTRYPOINT ["/usr/local/bin/run.sh"]
CMD []
