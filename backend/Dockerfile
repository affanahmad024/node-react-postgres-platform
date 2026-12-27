# ==========================================
# 1. BASE STAGE (Shared setup)
# ==========================================
FROM node:20-alpine AS base
WORKDIR /usr/src/app

# Install dumb-init to properly handle Linux termination signals (SIGTERM)
# Crucial for Express & BullMQ workers so they finish active jobs before shutting down!
RUN apk add --no-cache dumb-init

# ==========================================
# 2. STAGING STAGE (Includes devDependencies & test tools)
# ==========================================
FROM base AS staging
ENV NODE_ENV=staging
COPY package*.json ./
RUN npm ci
COPY . .
USER node
EXPOSE 3000
CMD ["dumb-init", "node", "src/index.js"]

# ==========================================
# 3. PRODUCTION DEPENDENCIES (Builder stage)
# ==========================================
FROM base AS prod-deps
COPY package*.json ./
# Install ONLY production dependencies
RUN npm ci --omit=dev && npm cache clean --force

# ==========================================
# 4. PRODUCTION STAGE (Final ultra-clean image)
# ==========================================
FROM base AS production
ENV NODE_ENV=production

# Copy only production node_modules and your source code (no npm cache or test files)
COPY --from=prod-deps --chown=node:node /usr/src/app/node_modules ./node_modules
COPY --chown=node:node package.json ./
COPY --chown=node:node src ./src

# Run as non-root user for strict security
USER node

EXPOSE 3000

# Run node directly (not via npm) so OS signals reach Express & BullMQ cleanly
CMD ["dumb-init", "node", "src/index.js"]
