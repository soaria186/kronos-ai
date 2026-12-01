# KRO-LOG-2026-11-10 · Prueba integral 2 y escenarios por familia

| Campo | Valor |
| :--- | :--- |
| Fechas | Martes 10 al jueves 12-11-2026 |
| Quiénes | Los tres, juntos, desde el PC de escritorio y el notebook de Nicolás |
| Versiones | `v1.0.0-rc3` (10-11), ramas de prueba desplegadas durante la jornada y `v1.0.0-rc4` (12-11) |
| Evidencia | [`docs/evidencia/2026-11-10_prueba-integral-2/`](../evidencia/2026-11-10_prueba-integral-2/README.md) y [`docs/evidencia/2026-11-12_pb-f6-05/`](../evidencia/2026-11-12_pb-f6-05/README.md) |

## Qué se hizo

1. **Parte A:** las 10 acciones de Active Response, aplicar y revertir por la API, en EP-SRV-01 y EP-WKS-01:
   10 de 10 en Linux y 10 de 10 en Windows. Dos scripts de Windows se corrigieron en el PR #70.
2. **Parte B:** E1 a E5 repetidos con la `rc3` y, después, los escenarios de cada familia hasta cubrir los
   playbooks del catálogo con ataques reales, muchos desde Kali: **24 de 25 de punta a punta** (11-11).
3. Cada falla encontrada se corrigió en una rama y se volvió a desplegar para seguir probando: reglas de sobre 100116
   a 100128, arquetipos de equipo, medidas posibles según los datos de la alerta, normalización de rutas de Windows
   y prompt v5. Todo entró a `develop` por los PR #70 a #84 (11 y 12-11).

## Decisiones del período

| Código | Decisión |
| :-: | :--- |
| D-74 | E4 con la opción B: el paso 2 sólo ofrece medidas aplicables (#68) |
| D-75 | Los 4 documentos DUOC de la Fase 2 quedan como registro de lo entregado |
| D-76 | Las 25 medidas deben funcionar; los límites del modelo se documentan |
| D-77 | Los límites de tasa altos sólo en la rama `prueba/pi2`, que no se mezcla |
| D-78 | Reparto de F3 (100107 → PB-F3-02, 100108 → PB-F3-03) y persistencia sin reversión automática |
| D-79 | Cierre con 24 de 25: PB-F3-03 queda como limitación |
| D-80 | Los cuatro límites de tasa de la v1.0.0 en 50 |

El detalle de cada decisión está en [`decisiones.md`](decisiones.md).
