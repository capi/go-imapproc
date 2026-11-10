FROM mcr.microsoft.com/devcontainers/base:2-trixie

# Install Go 1.27.3 (pinned for reproducibility)
ENV GO_VERSION=1.27.3 \
    GO_TAR=go1.27.3.linux-amd64.tar.gz \
    GO_SHA256=65efbc80fdc1fa2cd2631cad5b481777a68e8725f34e89f50fc6ac714e379b40

RUN wget -q "https://go.dev/dl/${GO_TAR}" && \
    echo "${GO_SHA256}  ${GO_TAR}" | sha256sum -c - && \
    tar -C /usr/local -xzf "${GO_TAR}" && \
    rm "${GO_TAR}"

ENV PATH=/usr/local/go/bin:$PATH

# Install Python testing dependencies and Node.js
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3-pytest \
    nodejs \
    npm \
    && rm -rf /var/lib/apt/lists/*

# Note: gws is pinned to 0.9.0 due to a bug in later versions
# (see https://github.com/googleworkspace/cli/issues/344).
# New versions will be evaluated and updated as fixes are released.
RUN npm install -g @googleworkspace/cli@0.9.0

ENV HOME=/home/vscode
USER vscode
RUN /bin/bash -lc "curl -fsSL https://opencode.ai/install | bash"
