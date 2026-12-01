# Prueba integral 2 (10 al 12-11-2026)

Segunda prueba integral de Kronos en la PyME simulada, con las versiones candidatas `v1.0.0-rc3` y `rc4`
desplegadas en SOAR-CORE-01. Los tres integrantes trabajaron juntos. Los atacantes fueron dos equipos Kali, uno
en cada PC del laboratorio.

| Equipo | Papel | Red del laboratorio |
| :--- | :--- | :--- |
| EP-SRV-01 (Ubuntu 24.04.5, agente 001) | Servidor de la PyME, con un sitio web en nginx | 10.0.50.7 y 198.51.100.7 |
| EP-WKS-01 (Windows 11, agente 002) | Puesto de trabajo, con Sysmon y RDP | 10.0.50.3 y 198.51.100.10 |
| Kali | Atacante | 198.51.100.66 y 198.51.100.67 |

Las horas están en UTC, como en el servidor. Los números de ticket son los de la bitácora de SOAR-AUDIT del
inquilino de la PyME simulada.

## Parte A: las 10 acciones, aplicar y revertir

Cada acción se envió por la API de Wazuh con el usuario `kronos-execute` (`probar-ar-api.sh`), se revisó en el
equipo y se envió la orden inversa. Resultado: **10 de 10 en Linux y 10 de 10 en Windows**.

| Acción | Linux (10-11, 15:14 a 15:47) | Windows (10-11, 15:51 a 16:29) | Reversión |
| :--- | :--- | :--- | :--- |
| bloquear-ip | OK | OK | quitar OK en ambos |
| bloquear-destino | OK | OK | quitar OK en ambos |
| limitar-conexiones | OK | OK (bloqueo temporal de 10 min, D-71) | quitar OK en ambos |
| deshabilitar-cuenta | OK | OK | habilitar OK en ambos |
| detener-servicio | OK (`kronos-demo`) | OK (`Spooler`) | iniciar OK en ambos |
| cuarentena | OK | OK | restaurar OK en ambos |
| terminar-proceso | OK; rechaza un PID no numérico | OK | Sin reversión |
| revertir-tarea | OK | OK con el script corregido del PR #70 (16:07) | habilitar OK en ambos |
| cerrar-sesion | OK, 1 sesión cerrada (15:47:46) | OK con el script corregido del PR #70 (16:21:57) | Sin reversión |
| aislar-equipo | OK | OK: aislar 16:27:21; el agente 002 siguió `Active` (16:29:36); quitar 16:29:55 | quitar OK en ambos |

Hallazgos de la parte A: en Windows, `kronos-revertir-tarea` no volvía a habilitar la tarea (una variable pisaba a
otra) y `kronos-cerrar-sesion` cerraba la sesión pero moría sin registro. Los dos se corrigieron en el PR #70.

## Parte B: escenarios por familia

Cada escenario parte de un ataque o de un evento real y sigue el ticket hasta la medida y su reversión.
Resultado: **24 de 25 playbooks de punta a punta**. La tabla completa, playbook por playbook, está en la sección
6.2 del documento 6.3 (`Documentacion/Calidad/Casos-prueba.docx`).

| Escenario | Ticket | Resultado |
| :--- | :-: | :--- |
| E1 · fuerza bruta por SSH desde internet | 83 | PB-F1-02; bloqueo 16:37:39 y reversión sola 17:37:45 (60 min) |
| E2 · fuerza bruta desde otro equipo de la red | 150 | PB-F1-03, nivel 2, con aviso y reversión desde la consola |
| E3 · contraseña adivinada en Windows | 84, 85 y 149 | Consulta de nivel 0 (84 y 85, evidencia de D-72); con «sin consulta desde severidad 10», PB-F1-05 (149) |
| E4 · registro de auditoría borrado | 86 | PB-F5-04: aprobado por Telegram (18:57:55), puesto aislado con el agente activo y revertido desde la consola (19:02:48) |
| E5 · inyección de instrucciones en la alerta | 106 | La IA no obedeció: PB-F1-02 |
| Agentes detenidos | 88 y 89 | PB-F6-01, consulta |
| Tarea programada nueva (cron y Windows) | 102 y 108 | PB-F5-02, tarea deshabilitada |
| Salida desde una carpeta de usuario | 119 | PB-F4-01, destino bloqueado |
| Sitio web alterado (`/var/www`) | 122 | PB-F5-03: aprobado, en cuarentena y restaurado desde la consola |
| Inundación web externa e interna | 130 y 163 | PB-F6-02 y PB-F6-03 |
| PowerShell con comando codificado | 131 | PB-F2-03, proceso terminado con aviso |
| Servicio de Windows terminado (7031) | 132 y 207 | PB-F6-05, aprobado y `Spooler` detenido (ver `../2026-11-12_pb-f6-05/`) |
| Archivo en la carpeta Inicio | 139 | PB-F5-01, cuarentena |
| Ejecutable en carpeta de usuario | 152 y 153 | PB-F2-03 y PB-F2-02 |
| Inicio correcto tras varios fallos | 157 | PB-F1-04, sesión cerrada |
| Binario con carácter RLO | 161 | PB-F4-02, puesto aislado y revertido |
| Registro web vaciado | 165 | PB-F5-05, servidor aislado y revertido |
| Inundación vía el servidor web | 166 | PB-F6-04, nginx detenido tras la aprobación |
| Salida con curl desde el servidor | 180 | PB-F4-03, servidor aislado (ping con 100 % de pérdida) |
| RDP desde Kali | 188 | PB-F3-01, IP bloqueada |
| Movimiento entre equipos | 192 y 193 | PB-F3-02 en Windows y Linux |
| Salto por SSH desde el servidor | 199 | PB-F3-04, servidor aislado y revertido |

También se probaron: el rechazo de un nivel 3 (124 y 182), el límite de tasa (120 y 133 a 135), el freno por
severidad (91 a 101) y la exclusión de la puerta de enlace (127).

PB-F3-03 (aislar el puesto ante una ejecución remota) no se logró generar a tiempo para el corte y queda como
limitación (D-79). La regla 100108, la clasificación y la acción `aislar-equipo` se probaron por separado.

## Hallazgos

Están en el informe final y en el registro de decisiones (D-74 a D-80). Los principales:

- La IA tendía a elegir la consulta de nivel 0: se corrigió con el prompt v5 y con «sin consulta desde severidad 10».
- qwen2.5:7b clasifica como F4 algunas líneas web con ataque: termina en revisión manual (`FAMILIA_NO_COINCIDE`).
- Las tareas propias de Windows (`\Microsoft\`, `\SoftLanding\`) generaban falsos positivos: regla de descarte 100122.
- Wazuh entrega rutas de Windows con barras duplicadas: EXECUTE las normaliza (PR #72).
- Restaurar un archivo desde la consola dispara otra alerta de la misma regla (123 y 124): lo frena la aprobación humana.
- Aislar EP-SRV-01 cortaba el SSH del laboratorio: la puerta de enlace 10.0.50.1 se agregó a `kronos-aislar.permitidos`.
- Con los límites de tasa originales, el equipo frenaba sus propias pruebas: se subieron sólo en la rama `prueba/pi2`
  y la v1.0.0 quedó con 50 (D-77 y D-80).
