# Der Auth-Layer (Express, Stand v1.0.11) als Basis-Image für die
# login-geschützten Docusaurus-Seiten: buergerstiftung-docs (k3s, Seite per
# Volume nach /app/build), drk-roessing/docs und kultueroeffner-roessing/docs
# (per FROM). Gebaut von .github/workflows/auth-layer-image.yml.
#
# Node per Digest gepinnt: Renovate sieht so jeden Rebuild von node:24-alpine
# (z. B. ein Node-Sicherheitsrelease), der Merge baut das Image neu.
FROM node:24-alpine@sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev

# Copy application files
COPY . .

# Build static assets
RUN npm run build-assets

ENV HOST=0.0.0.0
ENV PORT=3000
EXPOSE 3000

# Start the Node.js application
CMD ["npm", "start"]
