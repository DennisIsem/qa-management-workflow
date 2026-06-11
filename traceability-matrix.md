# 🔗 Matriz de Trazabilidad — Requisitos → Test Cases → Issues

| ID Requisito | Descripción                                                                                         | Test Case    | Issue                                                          | Archivo Automatizado     | Estado      |
| ------------ | --------------------------------------------------------------------------------------------------- | ------------ | -------------------------------------------------------------- | ------------------------ | ----------- |
| REQ-001      | El sistema debe permitir el registro de nuevos usuarios con datos válidos                           | TC-001       | [#1](https://github.com/DennisIsem/cypress-e2e-suite/issues/1) | `cypress/e2e/auth.cy.js` | ✅ Pasa     |
| REQ-002      | El sistema debe permitir login con credenciales correctas                                           | TC-002       | [#2](https://github.com/DennisIsem/cypress-e2e-suite/issues/2) | `cypress/e2e/auth.cy.js` | ✅ Pasa     |
| REQ-003      | El sistema debe rechazar login con credenciales incorrectas y mostrar error                         | TC-003       | [#3](https://github.com/DennisIsem/cypress-e2e-suite/issues/3) | `cypress/e2e/auth.cy.js` | ✅ Pasa     |
| REQ-004      | La API debe exponer el listado de productos                                                         | TC-004       | [#4](https://github.com/DennisIsem/cypress-e2e-suite/issues/4) | `cypress/e2e/api.cy.js`  | ✅ Pasa     |
| REQ-005      | La API debe validar credenciales de usuario                                                         | TC-005       | [#5](https://github.com/DennisIsem/cypress-e2e-suite/issues/5) | `cypress/e2e/api.cy.js`  | ✅ Pasa     |
| REQ-006      | El pipeline CI/CD debe ejecutar únicamente los specs del proyecto (sin tests de ejemplo residuales) | TC-006 (Bug) | [#6](https://github.com/DennisIsem/cypress-e2e-suite/issues/6) | N/A                      | ✅ Resuelto |
| REQ-007      | El sistema debe permitir agregar productos al carrito y completar checkout                          | TC-007       | [#7](https://github.com/DennisIsem/cypress-e2e-suite/issues/7) | Pendiente                | 🔲 Backlog  |
| REQ-008      | El sistema debe permitir gestionar el carrito de compras (agregar/eliminar)                         | TC-008       | [#8](https://github.com/DennisIsem/cypress-e2e-suite/issues/8) | Pendiente                | 🔲 To Do    |

## Cobertura actual

- **Requisitos cubiertos:** 6/8 (75%)
- **Tests automatizados:** 5
- **Bugs detectados y resueltos:** 1
- **Pendientes (backlog):** 2
