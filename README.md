# Cupo, sistema de gestión de parqueadero

Sistema completo para un parqueadero pequeño de 7 cupos (6 carros y 1 moto). Cada usuario tiene un cupo fijo y una placa, paga la mensualidad con un comprobante que revisa el administrador, y entra o sale por una puerta que se abre cuando la cámara lee su placa. También incluye analítica de ocupación, ingresos y mora, con pronóstico de vacancia.

La puerta y la cámara son simuladas: no hay hardware conectado.

![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

## Partes del sistema

| Carpeta | Qué es | Para quién |
|---|---|---|
| [`backend/`](backend/) | API REST en Spring Boot con PostgreSQL, más los servicios de OCR y pronóstico (FastAPI) y el simulador de datos | Todos los clientes |
| [`web/`](web/) | Panel de administración en Next.js y React | Administrador |
| [`mobile/`](mobile/) | App Android en Kotlin con Jetpack Compose | Usuarios del parqueadero |

Cada carpeta tiene su propio README con la arquitectura, los diagramas y las instrucciones detalladas.

## Arquitectura general

El diagrama de despliegue muestra dónde corre cada parte. Los dos clientes, la app en el teléfono y el panel en un servidor Node.js, hablan con la API por HTTP con JWT. Todo lo demás vive en Docker Compose. Solo la API publica un puerto. PostgreSQL, el OCR y el pronóstico quedan en la red interna, y el pronóstico lee la base directamente para calcular sus modelos.

![Diagrama de despliegue del sistema](docs/diagramas/01-arquitectura-general.svg)

- La **app móvil** la usan los usuarios para activar su cuenta, abrir la puerta, pagar la mensualidad y ver su actividad.
- El **panel web** lo usa el administrador para gestionar usuarios, revisar pagos, controlar la puerta y ver la analítica. El navegador nunca habla directo con la API: las llamadas salen del servidor de Next.js.
- El **backend** concentra la lógica, la seguridad (roles, JWT, PIN con bloqueo, límite por IP) y los datos. Solo la API publica un puerto; la base, el OCR y el pronóstico quedan en la red interna.

## Videos

- App móvil, [versión 1.0](https://youtu.be/dBP5H_squB4)
- App móvil, [versión 1.1](https://youtu.be/QO1wIvvKo7I)

## Cómo correrlo

1. **Backend**: en `backend/`, copia `.env.example` a `.env`, completa los valores y ejecuta `docker compose up -d`. La API queda en `http://127.0.0.1:8080`. Detalles en [backend/README.md](backend/README.md#levantar-con-docker-compose).
2. **Panel web**: en `web/panel/`, con Node.js 20 o superior, instala las dependencias y arráncalo. Detalles en [web/README.md](web/README.md#cómo-correrlo).
3. **App móvil**: abre la carpeta `mobile/` en Android Studio y ejecútala en el emulador. Detalles en [mobile/README.md](mobile/README.md#requisitos-y-ejecución).

Para entrar a la app hace falta un usuario creado desde el panel y su código de activación.

## Documentación

| Tema | Dónde |
|---|---|
| Decisiones de arquitectura (ADR) | [`backend/docs/adr/`](backend/docs/adr/) |
| Requisitos y modelo de datos | [`backend/docs/requisitos/`](backend/docs/requisitos/), [`backend/docs/arquitectura/`](backend/docs/arquitectura/) |
| Contrato de la API para la app | [`backend/docs/contrato-movil.md`](backend/docs/contrato-movil.md) |
| Contrato de analítica y pronóstico | [`backend/docs/contrato-analitica.md`](backend/docs/contrato-analitica.md) |
| Diagramas del backend | [`backend/docs/diagramas/`](backend/docs/diagramas/) |
| Diagramas y capturas del panel | [`web/docs/`](web/docs/) |
| Diagramas y diseño de la app | [`mobile/docs/`](mobile/docs/) |

## Pruebas

El workflow [`CI backend`](.github/workflows/backend.yml) corre en cada cambio dentro de `backend/`: `./mvnw -B verify` con Java 17 (incluye pruebas de integración con PostgreSQL real vía Testcontainers) y `pytest` de los servicios de pronóstico y simulador.

## Historial

Este repositorio junta tres repositorios que antes estaban separados (`Back_End_Parqueadero_App`, `Front_Web_App_Parqueadero` y `Mobile_App_Parqueadero`). Se conservó el historial completo de commits de cada uno dentro de su carpeta.
