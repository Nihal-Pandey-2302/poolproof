# poolproof's node-postgres program. Build with drivers/docker-bake.hcl.
FROM node:22-bookworm-slim@sha256:be979e5523c76fa4d5ca4ebd3099078f220aa47ec39c48ad5b5df9314debd6eb
WORKDIR /app
COPY package.json package-lock.json ./
# npm ci: exactly the lockfile, and fail if it doesn't match package.json.
RUN npm ci --omit=dev --ignore-scripts && npm cache clean --force
COPY smoke.js ./
USER node
ENTRYPOINT ["node", "smoke.js"]
