FROM node:20-slim

RUN npm install --global agent-browser \
    && agent-browser install --with-deps \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN mkdir -p /app/screenshots

CMD ["sleep", "infinity"]
