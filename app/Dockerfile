FROM mcr.microsoft.com/playwright:v1.66.0-noble@sha256:34fd38488e4367bb217f88795119f8f07eb2822ee8684d7f24d3430945319bbe AS test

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
