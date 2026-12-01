# KRO-LOG-2026-11-19 · Revisión del servidor tras el incidente del proveedor

| Campo | Valor |
| :--- | :--- |
| Fecha | Jueves 19-11-2026 |
| Quién | Nicolás |
| Motivo | Contabo informó un acceso no autorizado a parte de su infraestructura interna, entre el 13-11 y el 14-11 (hora de Europa central). Reinició las contraseñas VNC de todos sus clientes. El profesor guía reenvió el aviso al equipo el 19-11 |
| Tipo de revisión | Sólo lectura: no se cambió nada en el servidor |

## Resultado

| Revisión | Resultado |
| :--- | :--- |
| Reinicios del servidor | Ninguno desde el 20-10 |
| Accesos por SSH | Todos con llave y desde equipos conocidos de NetBird. Ninguno durante la ventana del incidente |
| Intentos fallidos | Ninguno: el SSH no está expuesto a internet |
| Archivos nuevos en cron, systemd o SSH | Sólo el archivo de configuración que NetBird reescribe al reconectarse |
| Contenedores | Los 9 en marcha |
| Cadena de la bitácora | Íntegra |

Ese mismo día hubo un corte del SSH por unos minutos: NetBird del servidor estaba reconectando. No tuvo relación con
el incidente.

## Qué ayudó

- La consola VNC del proveedor estaba desactivada desde el 02-11.
- El SSH entra sólo por NetBird y con llave (D-16 y endurecimiento de la parte 01 de la guía).

## Qué queda

- Revisar el panel del proveedor: verificación en dos pasos (D-14 la había descartado), contraseña nueva y VNC desactivada.
- El caso entra como hallazgo en el informe final y como riesgo RP-22 en el documento 1.9.
