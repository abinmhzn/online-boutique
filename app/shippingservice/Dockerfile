FROM golang:1.26.4-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o shippingservice

FROM alpine
WORKDIR /app
COPY --from=builder /app/shippingservice  ./shippingservice
EXPOSE 50051
CMD ["./shippingservice"]