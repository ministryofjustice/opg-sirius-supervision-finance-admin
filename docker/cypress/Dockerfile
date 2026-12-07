FROM cypress/included:16.4.0@sha256:f41352ed0cddbc88619935b62834d81c01be6084937d5157ddc126bac8000927

WORKDIR /root

ENV CYPRESS_VIDEO=false
ENV CYPRESS_baseUrl=http://finance-admin:8888/finance-admin

COPY cypress.config.js .
COPY cypress cypress
COPY package.json .
COPY package-lock.json .

RUN npm ci --ignore-scripts
