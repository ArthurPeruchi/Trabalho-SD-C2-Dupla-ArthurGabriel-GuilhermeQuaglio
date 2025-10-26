# =============================================
# [ ETAPA 01 ]: Construção da build do frontend
# =============================================

# Passo 1 - Imagem oficial do Node.js como base
FROM node:22 AS build

# Passo 2 - Diretório de trabalho
WORKDIR /app/frontend

# Passo 3 - Copiar package.json e package-lock.json
COPY package.json ./
COPY package-lock.json ./

# Passo 4 - Instalar dependências
RUN npm install

# Passo 5 - Copiar o restante do código da aplicação
COPY . .

# Passo 6 - Gerar a build do projeto (modo produção)
RUN npm run build

# ===================================================
# [ ETAPA 02 ]: Servir a aplicação frontend com Nginx
# ===================================================

# Passo 1 - Imagem oficial do Nginx como base para produção
FROM nginx:alpine AS production

# Passo 2 - Copiar os arquivos build da etapa anterior para o diretório padrão do Nginx
COPY --from=build /app/frontend/dist /usr/share/nginx/html

# Passo 3 - Expor a porta que o Nginx irá rodar
EXPOSE 80

# Passo 4 - Comando para iniciar o Nginx
CMD ["nginx", "-g", "daemon off;"]