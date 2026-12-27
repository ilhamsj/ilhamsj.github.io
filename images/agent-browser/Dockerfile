FROM node:20-slim

# Install Chromium's required runtime libs directly (no sudo)
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    libxcb-shm0 libx11-xcb1 libx11-6 libxcb1 libxext6 libxrandr2 libxcomposite1 \
    libxcursor1 libxdamage1 libxfixes3 libxi6 libgtk-3-0 libpangocairo-1.0-0 \
    libpango-1.0-0 libatk1.0-0 libcairo-gobject2 libcairo2 libgdk-pixbuf-2.0-0 \
    libxrender1 libasound2 libfreetype6 libfontconfig1 libdbus-1-3 libnss3 \
    libnspr4 libatk-bridge2.0-0 libdrm2 libxkbcommon0 libatspi2.0-0 libcups2 \
    libxshmfence1 libgbm1 fonts-noto-color-emoji fonts-noto-cjk fonts-freefont-ttf \
 && npm install -g agent-browser@latest \
 && agent-browser install \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /app
RUN mkdir -p /app/screenshots

CMD ["sleep", "infinity"]
