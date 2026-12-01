# Evidencia de las pruebas

Salidas, extractos y capturas que respaldan lo que dicen el README del repositorio y los documentos de pruebas
(6.2 a 6.5). Lo que se muestra en la defensa tiene su respaldo aquí.

## Lo que hay

| Archivo | Prueba | Fecha |
| :--- | :--- | :--- |
| [`esquema-audit-pruebas-2026-10-08.txt`](esquema-audit-pruebas-2026-10-08.txt) | Esquema de SOAR-AUDIT en la base de pruebas: a) dos inquilinos en paralelo, b) un inquilino con 8 conexiones, c) `UPDATE`, `DELETE` y `TRUNCATE` rechazados en la bitácora y d) manipulación detectada por la cadena de hash | 08-10-2026 |
| [`esquema-audit-servidor-2026-10-08.txt`](esquema-audit-servidor-2026-10-08.txt) | Las mismas pruebas en SOAR-CORE-01 | 08-10-2026 |
| [`2026-11-02_ar-windows/`](2026-11-02_ar-windows/README.md) | Scripts de Active Response de Windows en EP-WKS-01 (bloquear la IP, deshabilitar la cuenta y aislar el equipo), a mano y por la API | 02-11-2026 |
| [`2026-11-03_prueba-integral/`](2026-11-03_prueba-integral/README.md) | Prueba integral 1, escenarios E1 a E7, con la `v1.0.0-rc2`: tickets, tiempos y capturas de E3 (Telegram y consola) | 03-11-2026 |
| [`2026-11-10_prueba-integral-2/`](2026-11-10_prueba-integral-2/README.md) | Prueba integral 2: las 10 acciones en Linux y Windows (parte A) y los escenarios por familia, 24 de 25 playbooks (parte B) | 10 al 12-11-2026 |
| [`2026-11-12_pb-f6-05/`](2026-11-12_pb-f6-05/README.md) | PB-F6-05 de punta a punta en EP-WKS-01: alerta 100120, aprobación por Telegram, el servicio detenido y la reversión desde la consola | 11 y 12-11-2026 |

## Otras evidencias

- El primer recorrido completo con alertas reales (tickets 19 y 20, 20-10) y la reversión automática a los 60 minutos y
  3 segundos (21-10) están en los registros de trabajo de esas fechas (`../registro/`).
- Las mediciones de la IA están en [`../../decision/mediciones/resultados/`](../../decision/mediciones/resultados/).
- Los 4 videos de la demostración están en [`Documentacion/Presentacion/assets/videos/`](../../../../Documentacion/Presentacion/assets/videos/).
- El documento 6.3 tiene el ticket de cada caso de prueba y de cada playbook.

## Cómo se guarda

- **Nombre:** `AAAA-MM-DD_<prueba>_<detalle>.<ext>`, por ejemplo `2026-10-29_E1_bitacora.txt` o
  `2026-10-29_E4_aprobacion-telegram.png`.
- **Texto antes que imagen:** los registros y las consultas a la bitácora van como `.txt`; las capturas, en PNG,
  recortadas a lo que muestran.
- **Sólo el extracto necesario:** una alerta completa de Wazuh puede traer datos personales.
- **Nada que no deba publicarse:** ni identificadores de Telegram (en las capturas se recortan o se tapan), ni el
  usuario del bot, ni usuarios del servidor, ni IP reales del servidor o de NetBird. Las IP de los ataques
  simulados son de documentación (`203.0.113.0/24`, `198.51.100.0/24`) o de la red del laboratorio.
- Por PR a `develop`, revisado por otro integrante (D-54).
