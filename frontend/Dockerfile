FROM node:26-alpine@sha256:6bd9ab43c0ec0190ca7b2d193906cb8b7edf6e7f4afa43ddeccd6452710bffb5 AS build

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build


FROM nginx:1.31-alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae

# A imagem gera o conf.d/default.conf a partir do template ao subir. O filtro limita a troca a
# estas variáveis, para o envsubst não tocar nas do nginx ($host, $uri...).
COPY nginx.conf.template /etc/nginx/templates/default.conf.template
COPY cabecalhos-seguranca.conf /etc/nginx/snippets/cabecalhos-seguranca.conf
# Os .envsh de /docker-entrypoint.d rodam em ordem antes do envsubst (o 20-), e só se executáveis.
COPY --chmod=755 api-url-sem-barra.envsh /docker-entrypoint.d/16-api-url-sem-barra.envsh
ENV PORT=80 \
    API_URL=http://backend:8000 \
    NGINX_ENTRYPOINT_LOCAL_RESOLVERS=1 \
    NGINX_ENVSUBST_FILTER="^(PORT|API_URL|NGINX_LOCAL_RESOLVERS)$"
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
