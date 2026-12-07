FROM golang:1.26.4-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o productcatalogservice

FROM alpine
WORKDIR /app
COPY --from=builder /app/productcatalogservice ./productcatalogservice
COPY products.json ./products.json
EXPOSE 3550
CMD ["./productcatalogservice"]
