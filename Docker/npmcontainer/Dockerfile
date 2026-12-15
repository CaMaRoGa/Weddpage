FROM node:26
USER root
WORKDIR /app

COPY ./package.json ./
COPY ./server.js ./
COPY ./public ./public


RUN /usr/local/bin/npm install
CMD ["npm", "start"]
