# Online Boutique - Architecture

## Overview

Online Boutique is a cloud-native microservices-based e-commerce application.

The application consists of multiple independent services that communicate primarily using gRPC.

## Entry Point

### Frontend

- Language: Go
- Protocol: HTTP
- Default Port: 8080
- Exposed to users: Yes

The frontend is the only service that users access directly. It receives HTTP requests from browsers and communicates with the backend microservices.

## Initial Architecture

```
                Browser
                    │
             HTTP/HTTPS
                    │
             Frontend (8080)
                    │
          Internal gRPC Services
```
