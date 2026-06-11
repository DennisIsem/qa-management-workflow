# 📋 Plan de Testing — Cypress E2E Suite

## 1. Objetivo

Validar las funcionalidades críticas de [automationexercise.com](https://automationexercise.com) mediante automatización E2E y pruebas de API, integradas en un pipeline CI/CD con controles de seguridad (DevSecOps).

## 2. Alcance

### Dentro del alcance

- Registro de usuarios
- Autenticación (login válido e inválido)
- Endpoints públicos de la API (productos, login)

### Fuera del alcance (futuro)

- Flujo de checkout/compra
- Carrito de compras
- Pruebas de carga/performance

## 3. Estrategia de Testing

| Nivel  | Herramienta            | Tipo                     |
| ------ | ---------------------- | ------------------------ |
| E2E    | Cypress + Electron     | Funcional                |
| API    | Cypress (`cy.request`) | Contractual/Funcional    |
| SCA    | npm audit              | Seguridad - dependencias |
| Imagen | Trivy                  | Seguridad - contenedores |
| DAST   | OWASP ZAP              | Seguridad - dinámico     |

## 4. Ambiente

- **Aplicación bajo prueba:** automationexercise.com (ambiente público)
- **CI/CD:** Jenkins (local, vía Docker)
- **Navegador:** Electron (headless)

## 5. Criterios de salida (Security Gate)

| Hallazgo                     | Acción            |
| ---------------------------- | ----------------- |
| CRITICAL (npm audit / Trivy) | Pipeline FAILS    |
| HIGH (npm audit / ZAP)       | Pipeline UNSTABLE |
| Sin hallazgos relevantes     | Pipeline PASSED   |

## 6. Repositorios relacionados

- [cypress-e2e-suite](https://github.com/DennisIsem/cypress-e2e-suite) — automatización
- [jenkins-devsecops-pipeline](https://github.com/DennisIsem/jenkins-devsecops-pipeline) — pipeline CI/CD
