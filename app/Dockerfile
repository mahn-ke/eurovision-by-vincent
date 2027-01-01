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

FROM node:26.15.1-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33 AS runtime

WORKDIR /app
COPY ./ /app

RUN npm ci --omit=dev

RUN apk add --no-cache curl \
    && npm ci

HEALTHCHECK --interval=30s --timeout=10s --retries=5 CMD curl -f http://localhost:3000/healthz || exit 1

CMD ["npm", "run", "start"]
