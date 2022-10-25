## If using samba
Fill out the environment variables in the [`docker-compose.yml`](https://github.com/Hi-Ray/infinityedge/blob/master/docker-compose.yml)
```shell
docker-compose up -d
```

## If not using samba
In order to do this we will have to modify the [`Dockerfile`](https://github.com/Hi-Ray/infinityedge/blob/master/Dockerfile)
change this to:
```Dockerfile
# syntax=docker/dockerfile:1
FROM node:16-bullseye

WORKDIR /infinityedge

COPY package.json package.json
COPY yarn.lock yarn.lock

RUN yarn

COPY . .

RUN apt update && apt install -y smbclient

CMD ["yarn", "run", "build"]
CMD ["yarn", "start:scraper"]
```