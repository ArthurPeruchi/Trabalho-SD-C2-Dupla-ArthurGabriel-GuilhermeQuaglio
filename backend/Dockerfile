# Passo 1 - Imagem oficial do Node.js como base
FROM node:22

# Passo 2 - Diretório de trabalho
WORKDIR /app/backend

# Passo 3 - Copiar os arquivos de dependências
COPY package.json ./
COPY package-lock.json ./

# Passo 4 - Instalar dependências
RUN npm install --production

# Passo 5 - Copiar o restante do código da aplicação
COPY . .

# Passo 6 - Expor a porta que a aplicação irá rodar
EXPOSE 3001

# Passo 7 - Comando para iniciar a aplicação
CMD ["npm", "start"]