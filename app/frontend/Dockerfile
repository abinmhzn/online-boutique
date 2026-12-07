#BUILD-STAGE
FROM golang:1.26.4-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o frontend

#SECOND-STAGE
FROM alpine
WORKDIR /app
COPY --from=builder /app/frontend ./frontend
COPY templates ./templates
COPY static ./static
EXPOSE 8080
CMD ["./frontend"]
