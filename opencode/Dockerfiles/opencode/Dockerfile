FROM ubuntu:24.04
# Prevent interactive prompts during build
ENV DEBIAN_FRONTEND=noninteractive
WORKDIR /code
USER root

# 1. Install prerequisites
RUN apt-get update && apt-get install -y --no-install-recommends \
    wget \
    gnupg \
    ca-certificates \
    curl \
    tmux \
    locales \
    libgl1-mesa-dri \
    libgl1 \
    libglx-mesa0 \
    libwayland-client0 \
    libwayland-egl1 \
    libdbus-glib-1-2 \
    libgtk-3-0 \
    libasound2t64 \
    build-essential \
    pkg-config \
    libpq-dev \
    libffi-dev \
    libssl-dev \
    libfreetype6-dev \
    libmagic1 \
    ffmpeg \
    python3 \
    python3-dev \
    python3-venv \
    postgresql-client \
    redis-tools \
    git \
    && sed -i '/en_US.UTF-8/s/^# //g' /etc/locale.gen \
    && locale-gen en_US.UTF-8 \
    && apt-get clean && rm -rf /var/lib/apt/lists/*
ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US:en
ENV LC_ALL=en_US.UTF-8


# TMUX
COPY .tmux.conf /root/.tmux.conf
COPY .tmux.conf /home/ubuntu/.tmux.conf

# 2. Add Mozilla APT repository and signing key
RUN install -d -m 0755 /etc/apt/keyrings && \
    wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O- | tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null && \
    echo "deb [signed-by=/etc/apt/keyrings/packages.mozilla.org.asc] https://packages.mozilla.org/apt mozilla main" | tee /etc/apt/sources.list.d/mozilla.list > /dev/null

# 3. Prioritize Mozilla repo over Ubuntu's Snap-transition package
RUN echo 'Package: *' > /etc/apt/preferences.d/mozilla && \
    echo 'Pin: origin packages.mozilla.org' >> /etc/apt/preferences.d/mozilla && \
    echo 'Pin-Priority: 1000' >> /etc/apt/preferences.d/mozilla

# 4. Install Firefox
RUN apt-get update && apt-get install -y --no-install-recommends firefox


# 5. Environment variables for Wayland
ENV MOZ_ENABLE_WAYLAND=1
ENV PLAYWRIGHT_BROWSERS_PATH=/opt/ms-playwright
ENV NEXT_TELEMETRY_DISABLED=1
ENV UV_LINK_MODE=copy
ENV MOZ_ENABLE_WAYLAND=1
ENV HOME=/home/ubuntu
ENV PATH="/home/ubuntu/.local/bin:${PATH}"
ENV PGSERVICEFILE=/etc/opencode-pg-services.conf

ARG UV_VERSION=0.10.1
ARG UV_INSTALLER_SHA256=81167cef65f1ea487c6099842ef11965025c12cdb7ce2785d02dd164da80c02b

# Install UV
RUN curl --proto '=https' --tlsv1.2 -fsSL \
    "https://github.com/astral-sh/uv/releases/download/${UV_VERSION}/uv-installer.sh" \
    -o /tmp/uv-installer.sh \
    && echo "${UV_INSTALLER_SHA256} /tmp/uv-installer.sh" | sha256sum -c - \
    && UV_UNMANAGED_INSTALL=/usr/local/bin sh /tmp/uv-installer.sh \
    && rm /tmp/uv-installer.sh

# 5.1. Install Node.js 22 (LTS) and npm
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && node -v && npm -v \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

RUN npx --yes --package="playwright@1.63.0" \
    playwright install-deps chromium \
    && apt-get clean && rm -rf /var/lib/apt/lists/*
# 4.1. Install MongoDB shell
RUN install -d -m 0755 /etc/apt/keyrings \
    && curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc \
        | gpg --dearmor -o /etc/apt/keyrings/mongodb-server-8.0.gpg \
    && echo "deb [ arch=amd64,arm64 signed-by=/etc/apt/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" \
        > /etc/apt/sources.list.d/mongodb-org-8.0.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends mongodb-mongosh \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# 7. Make sure permissions are correct
RUN mkdir -p /code && chown -R ubuntu:ubuntu /code
RUN mkdir -p "$PLAYWRIGHT_BROWSERS_PATH" \
    && chown -R ubuntu:ubuntu "$PLAYWRIGHT_BROWSERS_PATH"

ARG LOCAL_UID=1000
ARG LOCAL_GID=1000

# Match these build arguments to the host UID/GID.
RUN groupmod --gid "${LOCAL_GID}" ubuntu \
    && usermod --uid "${LOCAL_UID}" --gid "${LOCAL_GID}" ubuntu \
    && mkdir -p \
        /home/ubuntu/venvs \
        /home/ubuntu/.cache/uv \
        /home/ubuntu/.npm \
        /home/ubuntu/.local/share/opencode \
        /home/ubuntu/.config/opencode \
    && chown -R ubuntu:ubuntu /home/ubuntu

USER ubuntu

RUN uv python install 3.10 \
    && npx --yes --package="playwright@1.63.0" \
    playwright install chromium
RUN npx --yes --package="playwright@1.63.0" \
    playwright install chromium

# opencode CLI
RUN curl -fsSL https://opencode.ai/v2/install | bash -s -- --version 2.4.2

ENTRYPOINT ["bash", "-c", "echo 'export PATH=\"$HOME/.local/bin:$PATH\"' >> ~/.bashrc && source ~/.bashrc && exec \"$@\"", "--"]
CMD ["bash"]
