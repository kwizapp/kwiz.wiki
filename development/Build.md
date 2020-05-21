After linting and formatting checks and all tests have successfully completed, the third step in our CI pipeline is the building of our Docker images (for each of the services).

Across all of our services, the following points have played a crucial role during development of our Docker build procedures:

1. Use a secure and compact base for the Docker image
2. Inject the least amount of files and dependencies
3. Exploit layers/caching to improve build efficiency
4. Do not expose any secrets that are needed for the build process

We will use the following `Dockerfile` from our [poster-service](https://github.com/kwizapp/poster-service/blob/dev/Dockerfile.prod) to shortly motivate each one of these points:

```Dockerfile
# --- DEPENDENCIES ---
FROM node:14-alpine AS deps

ARG NODE_AUTH_TOKEN
ENV NODE_ENV="production"

# inject and install dependencies
COPY --chown=1000:0 package.json package-lock.json /app/
COPY .npmrc.ci /app/.npmrc
WORKDIR /app
RUN set -x && npm ci --only=production

# --- RUNTIME ---
FROM node:14-alpine

ENV API_KEY=
ENV PORT=3002

# inject dependencies
COPY --from=deps --chown=1000:0 /app/node_modules /app/node_modules

# inject service logic
COPY --chown=1000:0 package.json /app/package.json
COPY --chown=1000:0 src /app/src
COPY --chown=1000:0 serve.sh /serve.sh
RUN set -x && chmod u+x /serve.sh

# switch to a non-root user
USER 1000

# start the micro server on a dynamic port (as required by Heroku)
CMD "/serve.sh"
```

## 1. Use a secure and compact base for the Docker image

As we want to keep our Docker images small, secure, and free of potentially exploitable or unnecessary dependencies, we decided to use the [Alpine Linux](https://alpinelinux.org/) distribution as a base for our images. Alpine is optimized for simplicity and incorporates advanced security features, reducing the overall attack surface and image size of our build artifacts.

## 2. Inject the least amount of files and dependencies

To ensure that we only inject what is absolutely necessary into our Docker images, we apply `Multi-Stage Builds` across all of our services. This approach allows us to include build dependencies in the first stage, but to then only copy what is needed into the second stage (e.g., compiled sources). The resulting images are smaller and more secure than images that contain all of the development dependencies and auxiliary files of an application.

## 3. Exploit layers/caching to improve build efficiency

The ordering in `Dockerfiles` plays a crucial role in the efficiency of builds and the resulting time needed, as Docker smartly reuses cached layers when nothing preceding them has changed. We make sure that we use this mechanism efficiently by, e.g., only injecting `package.json` and `package-lock.json` in a first step, which means that dependency installations will only ever be executed when the dependency file actually changed. If we were to inject our entire codebase and then installed dependencies, any change anywhere in our code would trigger a new `npm install`.

## 4. Do not expose any secrets that are needed for the build process

As we have created `kwiz-utils`, our internal library for commonly used code, and decided to host it in the Github Package Registry, our`npm install` commands need an authorization token for said Package Registry (even though the package is public, which is a bit of a nuisance). Such a token has relatively broad permissions and it would be bad to expose it to the public, as anyone getting access to the token could fetch any package associated with a given account. To prevent leakage of these tokens, we inject them only into the first stage of our `Multi-Stage Build`, thus making sure that it is not embedded into the image resulting from our second step.
