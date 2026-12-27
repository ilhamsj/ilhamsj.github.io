FROM node:20-alpine

RUN apk add --no-cache \
    chromium \
    nss \
    freetype \
    harfbuzz \
    ca-certificates \
    ttf-freefont \
 && npm install -g agent-browser@latest \
 && npm cache clean --force \
 && rm -rf /root/.npm /tmp/*

ENV AGENT_BROWSER_EXECUTABLE_PATH=/usr/bin/chromium-browser

WORKDIR /app
RUN mkdir -p /app/screenshots

CMD ["sleep", "infinity"]
