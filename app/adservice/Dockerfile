FROM eclipse-temurin:24-jdk AS builder
WORKDIR /app
COPY build.gradle settings.gradle gradlew ./
COPY gradle ./gradle
RUN chmod +x gradlew
RUN ./gradlew downloadRepos
COPY . .
RUN ./gradlew installDist

FROM eclipse-temurin:24-jre-alpine
WORKDIR /app
COPY --from=builder /app/build/install/hipstershop ./build/install/hipstershop
EXPOSE 9555
ENTRYPOINT ["./build/install/hipstershop/bin/AdService"]

