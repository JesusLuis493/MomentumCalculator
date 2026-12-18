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
| Terraform / IaC | 🟡 En progreso | `terraform/main.tf` base creado para GCP; pendiente validar y aplicar |
| CI/CD | 🟡 Parcial | Build + test automatizados en GitHub Actions; deploy manual deliberado (KISS) |
| Documentación | 🟡 En progreso | Plan y estado actual alineados; pendiente `README.md` y `DEPLOYMENT.md` |

--- 
## 3. Desiciones tomadas
| Decisión                  | Fecha | Motivo |
|----------------------------|-------|--------|
| Validación de imagen Docker en Render | 2026-10-27 | Comprobar portabilidad del contenedor fuera del entorno local |
| Mantenimiento en `Program.cs` | 2026-10-28 | Resolver conflictos de configuración con Swagger |
| Evaluación temporal de Azure for Students | 2026-11-04 | Alternativa sin tarjeta mientras no se tenía método de pago |
| Retorno definitivo a **GCP (Cloud Run)** | 2026-12-17 | Método de pago disponible para Free Tier; reutilizar `terraform/main.tf` y evitar más pivotes |
| Deploy manual en GCP (decisión KISS) | 2026-12-17 | Mantener CI simple (build/test) y ejecutar `terraform apply` de forma controlada desde local |

--- 

## 4. Problemas conocidos / deuda técnica
- [ ] Alerta de presupuesto ($1 USD) y APIs de GCP aún pendientes de configurar.
- [ ] Validar y aplicar `terraform/main.tf` contra Google Cloud Run + Artifact Registry.
- [ ] Confirmar alcance final de endpoints (Fuerza, Momentum, Health vs. Triángulo) en `docs/API.md`.
- [ ] Unificar nombres de archivo (`docs/API.md` vs `docs/API_DESSING.md`).
- [ ] Actualizar `README.md` (badges reales, Cloud: GCP) y crear `docs/DEPLOYMENT.md`.
---

## 5. Próximos pasos
1. Configurar alerta de presupuesto ($1 USD), habilitar APIs (`run.googleapis.com`, `artifactregistry.googleapis.com`) y autenticar `gcloud CLI`.
2. Subir la imagen Docker a Artifact Registry y ejecutar `terraform init`, `plan` y `apply`.
3. Verificar `/api/physics/health` y Swagger UI en la URL de Cloud Run y guardar evidencia.
4. Actualizar `README.md` y `docs/DEPLOYMENT.md`, y crear el tag `v2.0.0`.

## 6. Métricas rápidas
- **Commits:** 90+
- **Cobertura de tests:** >80% (lógica al 100%)
- **Issues abiertos:** 1
- **Última build en CI:** ✅
