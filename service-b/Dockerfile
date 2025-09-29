FROM golang:1.25 AS build
WORKDIR /src
COPY go.mod ./
RUN go mod tidy
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o app

FROM gcr.io/distroless/base-debian11
WORKDIR /app
COPY --from=build /src/app /app/app
EXPOSE 8082
ENTRYPOINT ["/app/app"]
