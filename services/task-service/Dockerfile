FROM node:24-bookworm-slim
WORKDIR /app

# Cache do npm fica fora da imagem e é reaproveitado entre builds.
COPY services/task-service/package*.json ./
RUN --mount=type=cache,target=/root/.npm     npm ci --no-audit --no-fund

COPY services/task-service/prisma/schema.prisma ./prisma/schema.prisma
COPY services/task-service/prisma.config.ts ./prisma.config.ts
RUN DATABASE_URL=postgresql://taskmanager:taskmanager_dev@postgres:5432/taskmanager?schema=tasks ./node_modules/.bin/prisma generate

COPY services/task-service/src ./src
EXPOSE 3003
# node direto (sem npm) evita um processo extra por container.
CMD ["node", "src/server.js"]
