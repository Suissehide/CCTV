ARG NODE_VERSION=24.12.0
FROM node:${NODE_VERSION}-alpine AS app

WORKDIR /app

COPY package.json ./
COPY server.js ./
COPY index.html ./
COPY assets/ ./assets/

EXPOSE 8080

CMD ["node", "server.js"]
