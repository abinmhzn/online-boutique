FROM golang:1.26.4-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o checkoutservice

FROM alpine
WORKDIR /app
COPY --from=builder /app/checkoutservice  ./checkoutservice
EXPOSE 5050
CMD ["./checkoutservice"]