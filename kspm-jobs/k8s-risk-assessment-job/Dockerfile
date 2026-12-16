FROM harbor.do.accuknox.com/baseimage/alpine:3.23-fips-rfcurated AS downloader
USER root
RUN apk add --no-cache ca-certificates curl
RUN test -f /etc/ssl/openssl.cnf.strict-140-3 && \
    ln -sf /etc/ssl/openssl.cnf.strict-140-3 /etc/ssl/openssl.cnf
ARG KUBESCAPE_VERSION=4.0.15
ARG TARGETARCH
RUN set -eux; \
    ARCH="${TARGETARCH:-}"; \
    if [ -z "$ARCH" ]; then \
      case "$(uname -m)" in \
        x86_64)  ARCH=amd64 ;; \
        aarch64) ARCH=arm64 ;; \
        *) echo "unsupported arch: $(uname -m)"; exit 1 ;; \
      esac; \
    fi; \
    echo "Downloading Kubescape v${KUBESCAPE_VERSION} for linux/${ARCH}"; \
    curl --fail --show-error --location \
      --connect-timeout 30 --max-time 900 \
      --speed-limit 1 --speed-time 120 \
      --retry 3 --retry-delay 5 \
      --write-out '\nKubescape download result: HTTP %{http_code}, %{size_download} bytes, %{time_total}s\n' \
      "https://github.com/kubescape/kubescape/releases/download/v${KUBESCAPE_VERSION}/kubescape_${KUBESCAPE_VERSION}_linux_${ARCH}" \
      -o /usr/local/bin/kubescape; \
    chmod +x /usr/local/bin/kubescape

FROM harbor.do.accuknox.com/baseimage/alpine:3.23-fips-rfcurated AS runner
USER root
RUN apk add --no-cache ca-certificates python3 py3-ijson
RUN test -f /etc/ssl/openssl.cnf.strict-140-3 && \
    ln -sf /etc/ssl/openssl.cnf.strict-140-3 /etc/ssl/openssl.cnf
RUN python3 -c 'import ijson, sqlite3'
COPY --from=downloader /usr/local/bin/kubescape /usr/local/bin/kubescape
RUN mkdir -p /opt/kubescape/artifacts && \
    kubescape download artifacts --output /opt/kubescape/artifacts && \
    kubescape download framework clusterscan --output /opt/kubescape/artifacts/clusterscan.json
RUN adduser --disabled-password --no-create-home kubescape
RUN mkdir -p /data && chown kubescape:kubescape /data
COPY scripts/scan-resources.py /usr/local/bin/scan-resources.py
COPY scripts/merge-frameworks.py /usr/local/bin/merge-frameworks.py
USER kubescape
#ENTRYPOINT ["/usr/local/bin/kubescape"]
