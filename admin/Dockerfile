FROM node:24-bookworm-slim

WORKDIR /app
COPY --chown=node:node package*.json ./
RUN chown node:node /app

USER node
RUN npm ci
COPY --chown=node:node . .

EXPOSE 5174
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--strictPort"]
