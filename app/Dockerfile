FROM mcr.microsoft.com/playwright:v1.66.0-noble AS test

WORKDIR /app
COPY ./ /app

RUN npm ci

RUN mkdir -p /app/test-results /app/playwright-report

RUN npm run test:e2e

RUN find /app/test-results -type f -name '*.webm' -delete

FROM scratch AS test-results

COPY --from=test /app/test-results /test-results
COPY --from=test /app/playwright-report /playwright-report

FROM node:24.24.0-alpine AS runtime

WORKDIR /app
COPY ./ /app

RUN npm ci --omit=dev

RUN apk add --no-cache curl \
    && npm ci

HEALTHCHECK --interval=30s --timeout=10s --retries=5 CMD curl -f http://localhost:3000/healthz || exit 1

CMD ["npm", "run", "start"]
