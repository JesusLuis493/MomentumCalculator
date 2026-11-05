# Estado actual - MomentumCalculator

## 1. Resumen general
**Versión:** 1.2.0
**Ultima actualizacion:** 2026-11-04

Este proyecto se encuentra en preparacion para dar el siguiente paso a produccion, anteriormente se establecio de manera solida el apartado de **Logica**, **Tests**, y **Documentacion** en la version `1.0.0`, desde entonses se agregaron mas apartados para subir a produccion, hasta el momento ya tiene completo el apartado de `Docker` y  se esta trabajando en `Terraform` devdio a un cambio de planes con los proveedores de cloud, Miestras se esta en proseso de actualizacion de documentacion para que coinsida con el estado actual del proyecto.

--- 
## 2. Estado por componente
| Componente        | Estado      | Notas                                  |
|-------------------|-------------|-----------------------------------------|
| Core (lógica)     | ✅ Completo | 6 formulas fisicas + validacion de resultados|
| CLI               | ✅ Completo | Simple pero funcional                   |
| API (ASP.NET Core)| ✅ Completo | Swagger configurado                     |
| Tests             | ✅ Completo | Cobertura 100% (dentro de la logica)    |
| Docker            | ✅ Completo  | Imagen funcional y validada con Render   |
| Terraform / IaC   | 🟡 Parcial  | main.tf creado para otro proveedor (GCP)  |
| CI/CD (deploy)    | 🔴 Pendiente| Solo build+test automatizado            |
| Documentación     | 🟡 En progreso | Este mismo archivo                   |

--- 
## 3. Desiciones tomadas
| Decisión                  | Fecha | Motivo |
|----------------------------|-------|--------|
| Cambio de proveedor de nube: [Google -> Microsoft]|27-10-2026|Free Tier (sin targeta)|
| Validacion de imagen Docker: [Render]|27-10-2026|Validar portabilidad fuera del entorno local |
| Correcion de Program.cs: [Mantenimiento]|28-10-2026|Conflictos con Swagger|
| Presupuesto Azure aceptado | 28-10-2026 | ~13 USD/mes si queda encendido; crédito vence 27-01-2027 |
| Preparacion para cambio de proveedro [Microsoft Azure]|03-11-2026|Plan de accion trazado para deploy en azure|

--- 

## 4. Problemas conocidos / deuda técnica
- [ ] Plan original desactualizado
- [ ] `main.tf` creado para GCP
- [ ] `README.md` desactualizado
- [ ] Errores de sintaxys dentro la de documentacion (Nombres y faltas de ortografia)

---

## 5. Próximos pasos
1. Analizar nuevas implicasiones de azure
2. Trazar nuevo plan de deploy
3. Actualizar la documentacion referente al deploy
4. Cambiar la infrastructura de GCP a Azure

## 6. Métricas rápidas
- Commits: 90
- Cobertura de tests: 100%
- Issues abiertos: 1
- Última build en CI: ✅
