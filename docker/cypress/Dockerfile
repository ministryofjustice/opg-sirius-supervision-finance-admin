FROM cypress/included:16.6.0@sha256:725d0cdb3c5cc8b4ac91ab046a928b387e3d78268002998894c7abf0a3dfbc97

WORKDIR /root

ENV CYPRESS_VIDEO=false
ENV CYPRESS_baseUrl=http://finance-admin:8888/finance-admin

COPY cypress.config.js .
COPY cypress cypress
COPY package.json .
COPY package-lock.json .

RUN npm ci --ignore-scripts
