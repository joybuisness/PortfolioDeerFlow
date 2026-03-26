# Backend Development Dockerfile
FROM python:3.12-slim

ARG NODE_MAJOR=22

# Install system dependencies + Node.js (provides npx for MCP servers)
RUN apt-get update && apt-get install -y \
    curl \
    build-essential \
    gnupg \
    ca-certificates \
    && mkdir -p /etc/apt/keyrings \
    && curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key -o /etc/apt/keyrings/nodesource.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_${NODE_MAJOR}.x nodistro main" > /etc/apt/sources.list.d/nodesource.list \
    && apt-get update \
    && apt-get install -y nodejs \
    && rm -rf /var/lib/apt/lists/*

# Optional: Install acli (Atlassian CLI) for Jira integration
# Set INSTALL_ACLI=true to include acli in the image
ARG INSTALL_ACLI=false
RUN if [ "$INSTALL_ACLI" = "true" ]; then \
        ARCH=$(dpkg --print-architecture) \
        && case "$ARCH" in \
            amd64) ACLI_ARCH="amd64" ;; \
            arm64) ACLI_ARCH="arm64" ;; \
            *) echo "Unsupported architecture: $ARCH" && exit 1 ;; \
        esac \
        && curl -fsSL "https://acli.atlassian.com/linux/latest/acli_linux_${ACLI_ARCH}/acli" -o /tmp/acli \
        && install -o root -g root -m 0755 /tmp/acli /usr/local/bin/acli \
        && rm /tmp/acli; \
    fi

# Optional: Install GitHub CLI (gh) for PR creation and GitHub operations
# Set INSTALL_GH=true to include gh in the image
ARG INSTALL_GH=false
RUN if [ "$INSTALL_GH" = "true" ]; then \
        ARCH=$(dpkg --print-architecture) \
        && curl -fsSL "https://github.com/cli/cli/releases/latest/download/gh_$(curl -fsSL https://api.github.com/repos/cli/cli/releases/latest | grep -oP '"tag_name":\s*"v\K[^"]+')_linux_${ARCH}.tar.gz" -o /tmp/gh.tar.gz \
        && tar -xzf /tmp/gh.tar.gz -C /tmp \
        && install -o root -g root -m 0755 /tmp/gh_*/bin/gh /usr/local/bin/gh \
        && rm -rf /tmp/gh.tar.gz /tmp/gh_*; \
    fi

# Install Docker CLI (for DooD: allows starting sandbox containers via host Docker socket)
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker

# Install uv from a pinned versioned image (avoids curl|sh from untrusted remote)
COPY --from=ghcr.io/astral-sh/uv:0.7.20 /uv /uvx /usr/local/bin/

# Set working directory
WORKDIR /app

# Copy frontend source code
COPY backend ./backend

# Install dependencies with cache mount
RUN --mount=type=cache,target=/root/.cache/uv \
    sh -c "cd backend && uv sync"

# Expose ports (gateway: 8001, langgraph: 2024)
EXPOSE 8001 2024

# Copy entrypoint script (handles acli auto-login before starting services)
COPY backend/docker-entrypoint.sh /app/docker-entrypoint.sh
RUN chmod +x /app/docker-entrypoint.sh

ENTRYPOINT ["/app/docker-entrypoint.sh"]

# Default command (can be overridden in docker-compose)
CMD ["sh", "-c", "cd backend && PYTHONPATH=. uv run uvicorn app.gateway.app:app --host 0.0.0.0 --port 8001"]
