FROM node:18-bullseye-slim

WORKDIR /app

# Instala o quasar cli globalmente
RUN npm install -g @quasar/cli

COPY package*.json ./

RUN npm install

COPY . .

# Expõe a porta padrão do devServer do Quasar
EXPOSE 8080

CMD ["quasar", "dev"]
