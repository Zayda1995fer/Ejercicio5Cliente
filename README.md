# Ejercicio5Cliente · Administrador de proyectos (frontend web)

Interfaz web del administrador de proyectos en **Spring Boot 4, Thymeleaf y JavaScript**. Consume la
API REST del repositorio [Ejercicio5](https://github.com/Zayda1995fer/Ejercicio5).

La **infraestructura del sistema completo** (Terraform, Ansible, monitoreo, Postman, k6), el diagrama
de arquitectura, el informe técnico y la guía de configuración están en el repositorio del backend:
[Ejercicio5/docs](https://github.com/Zayda1995fer/Ejercicio5/tree/main/docs).

## Pipeline del proyecto integrador (`Jenkinsfile.devops`)

Lo ejecuta el job `ejercicio5cliente-ci` del Jenkins de Docker (puerto 8085):

1. Compilación y pruebas Java (JUnit + JaCoCo, 100 % de líneas y ramas).
2. Pruebas JavaScript de `login.js` e `inicio.js` (Jest, 100 % de cobertura).
3. SonarCloud con Quality Gate bloqueante.
4. Semgrep (SAST) y Trivy (dependencias, secretos y configuración).
5. Si todo pasa, dispara el job `ejercicio5-devops` del backend, que despliega este commit en Render.

El `Jenkinsfile` de la Práctica 3 se conserva para el Jenkins de Windows (puerto 8080).

## Ejecutar en local

```bash
set GESTOR_API_URL=http://localhost:8081
mvnw spring-boot:run
```

- Interfaz: http://localhost:9080
- Salud: http://localhost:9080/actuator/health

### Pruebas

```bash
mvnw verify
cd pruebas-js && npm ci && npm run test:cobertura
```

## Configuración

| Variable | Uso | Por defecto |
|---|---|---|
| `GESTOR_API_URL` | URL de la API (en Render la inyecta Terraform) | `http://localhost:8081` |
| `PORT` | Puerto HTTP (Render lo asigna) | `9080` |

Los correos de las plantillas y de las pruebas son ficticios (`@ejemplo.test`).
