FROM golang:1.27 AS build

WORKDIR /usr/src/app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags='-s -w' -o /out/moviehat ./cmd/moviehat

FROM debian:bookworm-slim

# install curl for healthchecks
# TODO: pass versions as a parameter
RUN apt-get update && apt-get --no-install-recommends -y install curl=7.88.1* && rm -rf /var/lib/apt/lists/*

RUN useradd --system --create-home --home-dir /app appuser \
  && mkdir -p /data \
  && chown -R appuser:appuser /app /data

WORKDIR /app
ENV ADDR=0.0.0.0:8080
ENV DB_PATH=/data/moviehat.db
VOLUME ["/data"]

COPY --from=build /out/moviehat /usr/local/bin/moviehat

USER appuser
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/moviehat"]
