# Chat's browser: takes screenshots of pages in broker view (nginx-harness) for the website, which covers
# what the broker would replace before Claude sees them. Alpine's Chromium keeps the image small.
FROM node:22.23.4-alpine3.24

RUN apk add --no-cache chromium font-dejavu \
    && mkdir /browser && chown node:node /browser
WORKDIR /browser
USER node
RUN npm init -y >/dev/null && npm install --omit=dev playwright-core@1.64.1 && npm cache clean --force
COPY server.js .

ENV CHROMIUM_PATH=/usr/bin/chromium
EXPOSE 3000
CMD ["node", "server.js"]
