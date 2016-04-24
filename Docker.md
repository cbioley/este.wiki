Have you ever wondered how to run your Este application in a Docker container? Well, look no further.

## Dockerfile

First, create a Dockerfile at the root of your app which might look like this one. You may notice that we are using Alpine Linux in order to keep the image size small.

```Dockerfile

# (initially written by @stephengfriend)

# https://github.com/mhart/alpine-node
FROM mhart/alpine-node:5.11.0

ENV DIR=/opt/este PORT=8000 NODE_ENV=production

COPY package.json ${DIR}/

# Installs (and removes) python and build deps for source builds, ex. node-sass.
# Removing in the same instruction reduces image size bloat.
RUN apk add --update build-base git python python-dev && \
  echo "# SUPPRESS WARNING" > ${DIR}/README.md && \
  cd ${DIR} && npm install && \
  apk del build-base git python python-dev && \
  rm -rf /etc/ssl /usr/share/man /tmp/* /var/cache/apk/* /root/.npm /root/.node-gyp

COPY . $DIR

WORKDIR $DIR

RUN npm run build -- -p

EXPOSE $PORT

ENTRYPOINT ["npm"]

CMD ["start"]

```

## package.json

At the time of this writing, there is no npm `start` script in `package.json` (You're not committed to use `start` if you don't like it. You are free to use whatever you like as long as you keep your Dockerfile in sync.)

Add a `start` script in your `package.json`:

```json
{
  "name": "este",
  "private": true,
  "//": "Use gulp for dev. It's cross platform.",
  "scripts": {
    "build": "gulp build",
    "install": "gulp fix-react-native",
    "postinstall": "gulp native && gulp build --production",
    "▼ ▼ ▼": "Add the line below...",
    "start": "node ./src/server", 
    "test": "gulp test"
  },
  "...": "..."
}
```

That's it. You can now build your Docker image 🤘🏻