# KRO-LOG-2026-11-24 · Grabación de los 4 videos de la defensa

| Campo | Valor |
| :--- | :--- |
| Fecha | Lunes 23 al martes 24-11-2026 (noche) |
| Equipos | Notebook (EP-SRV-01 y EP-WKS-01), PC de escritorio (Kali) y SOAR-CORE-01 con la `v1.0.0-rc4` |
| Resultado | Los 4 videos grabados; están en [`Documentacion/Presentacion/assets/videos/`](../../../../Documentacion/Presentacion/assets/videos/) |

## Los videos

| Video | Escenario | Regla | Medida | Nivel |
| :-: | :--- | :-: | :-: | :-: |
| 01 | Fuerza bruta por SSH | 100101 | PB-F1-02 | 1 |
| 02 | Contraseña adivinada en Windows | 100103 | PB-F1-05 | 2 |
| 03 | Sitio web alterado | 100121 | PB-F5-03 | 3 |
| 04 | Salto entre equipos | 100128 | PB-F3-04 | 3 |

Se grabaron en el orden 02, 03, 04 y 01: el 01 bloquea a Kali en el servidor por 60 minutos, y los videos 03 y 04
necesitan que Kali llegue al servidor.

## Problemas del laboratorio y cómo se resolvieron

- **Las VM habían perdido sus IP de documentación:** el adaptador puente tomó una IP de la wifi por DHCP. Se volvió a
  fijar la IP estática (198.51.100.10 en EP-WKS-01 y 198.51.100.7 en EP-SRV-01) y se quitó la ruta por defecto de la wifi.
- **Faltaba la página alterada** del video 03: se generó de nuevo. Su código QR dice que es una simulación de laboratorio.
- **La portada del sitio estaba alterada** desde una prueba anterior: se restauró desde el respaldo.
- **La cuarentena se rechazaba** por un registro antiguo de la misma ruta en la carpeta de cuarentena de EP-SRV-01. Se
  borró sólo ese registro y la cuarentena funcionó.

## Hallazgos para el informe

- **Deshabilitar una cuenta no cierra la sesión ya abierta** en Windows: impide entrar de nuevo, pero quien ya está
  dentro sigue. Mejora futura: combinarlo con cerrar la sesión.
- **El nivel 1 no se ve en Telegram ni en la consola:** en el video 01 la evidencia es la regla en el firewall del
  servidor y el registro de Active Response.
- **Repetir un video exige esperar 10 minutos:** la misma regla, origen y equipo se agrupan en un ticket; la regla
  100128 además no se reactiva antes de 5 minutos.
- **Hay tickets antiguos en «medidas vigentes»** cuya reversión ya no puede completarse (VM restauradas o archivos
  borrados). No se tocó la base; en los videos se encuadró sólo el ticket nuevo.
