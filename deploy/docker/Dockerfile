ARG golang_version

FROM golang:${golang_version} as build-env
ARG package
ARG application


WORKDIR /go/src/${package}/

# Build source code
ENV CGO_ENABLED=0
ENV GOOS=linux
COPY . /go/src/${package}
RUN go build

FROM alpine:3.24.2@sha256:294b683cb724975bec92580e1e685676bd4b50bda910ddb8c51d4cabeaec77e6
ARG package
ARG application


# Allow delve to run on Alpine based containers.
RUN apk --update upgrade && apk add --no-cache ca-certificates && apk add --no-cache curl

# Remove unnecessary netcat tool
RUN apk del netcat-openbsd && apk del netcat-openbsd-doc && rm /var/cache/apk/* && rm /usr/bin/nc

RUN addgroup -g 10000 agent && \
    adduser agent -S -u 10000 -s /bin/nologin -g metrics-agent -H -G agent

WORKDIR /

COPY --from=build-env /go/src/${package}/${application} /${application}

USER 10000

ENTRYPOINT ["/metrics-agent"]
