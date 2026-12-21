FROM mcr.microsoft.com/playwright:v1.66.1-noble@sha256:6e51ecafc37cbc4a35e851b5610767561f89e7f0de7d2e91032b74a24f854199 AS test

WORKDIR /app
COPY ./ /app

RUN npm ci

RUN mkdir -p /app/test-results /app/playwright-report

RUN npm run test:e2e

RUN find /app/test-results -type f -name '*.webm' -delete

FROM scratch AS test-results

COPY --from=test /app/test-results /test-results
COPY --from=test /app/playwright-report /playwright-report

FROM node:24.24.0-alpine@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f AS runtime

WORKDIR /app
COPY ./ /app

RUN npm ci --omit=dev

RUN apk add --no-cache curl \
    && npm ci

HEALTHCHECK --interval=30s --timeout=10s --retries=5 CMD curl -f http://localhost:3000/healthz || exit 1

CMD ["npm", "run", "start"]
