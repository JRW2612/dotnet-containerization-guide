# Docker Guide for .NET Core

## Overview
This guide explains how to containerize .NET 8 applications using Docker, multi-stage builds, and Compose.

## Steps
1. Create a Dockerfile using multi-stage builds.
2. Build locally using:
   ```
   docker build -t product-service .
   ```
3. Run using:
   ```
   docker run -p 5000:8080 product-service
   ```
4. Use Docker Compose for microservices with Redis, PostgreSQL, RabbitMQ.

