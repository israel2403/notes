# Troubleshooting: `GrpcServiceDiscoverer` ClassNotFoundException

## Error

```
BeanCreationException: Error creating bean with name 'managementSecurityFilterChain'
  → NoClassDefFoundError: org/springframework/grpc/server/service/GrpcServiceDiscoverer
```

## Root Cause

In Spring Boot 4.1.0-SNAPSHOT (modularized), `spring-boot-grpc-server` registers a custom security configurer `GrpcDisableCsrfHttpConfigurer` in `META-INF/spring.factories` under the key `org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer`.

Spring Security's `HttpSecurityConfiguration` loads all such configurers via `SpringFactoriesLoader.loadFactories()`. The configurer's `init()` method references `GrpcServiceDiscoverer.class` — a class that was removed/renamed during modularization and no longer exists on the classpath.

When `http.build()` is called (from `managementSecurityFilterChain`), the JVM tries to resolve the class literal and throws `NoClassDefFoundError`.

## Fix

Exclude `spring-boot-grpc-server` from `spring-boot-starter-classic` in `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-classic</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-grpc-server</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

## Why This Works

- `GrpcDisableCsrfHttpConfigurer` is only present in `spring-boot-grpc-server`
- Without the jar, the `spring.factories` entry is absent
- Spring Security's `HttpSecurity` no longer loads the broken configurer
- The gRPC server is unnecessary for web MVC apps; actuator works over HTTP fine without it

## Dependency Path

```
spring-boot-starter-classic
  → spring-boot-autoconfigure-classic
    → spring-boot-autoconfigure-classic-modules
      → spring-boot-grpc-server (excluded)
```
