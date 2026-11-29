# Spring Boot Application Practice

A learning project for Java backend application development and containerized execution.

## Stack

Java 11, Spring Boot 2.7.9, Spring Web, Maven, Lombok and Docker.

The application lives in `demo/`, alongside a Maven wrapper, Dockerfile and Docker Compose configuration.

## Local development

With a Java 11 JDK installed:

```sh
cd demo
./mvnw test
./mvnw spring-boot:run
```

On Windows use `mvnw.cmd`. Review the Docker configuration before containerized execution.

This is a practice repository using historical dependency versions; the commands have not been independently tested against the current checkout.

## 日本語

Java・Spring Bootによるバックエンド開発およびDocker環境の学習用プロジェクトです。
