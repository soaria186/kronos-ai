# Kronos AI

<p align="center"><b>Duoc UC</b><br>
Escuela de Informática y Telecomunicaciones<br>
Sede Padre Alonso de Ovalle, Santiago</p>

## Asignatura

| | |
| :--- | :--- |
| Asignatura | Capstone · Portafolio de Título APT (APT122) |
| Periodo | Segundo semestre de 2026. |


## Profesor Asignado

**Ceferino Aníbal Sotelo Becerra**

## Integrantes

| Alumnos | Responsabilidades en el proyecto | Perfil del Github | 
| :--- | :--- | :--- |
| Nicolás Zamora | Servidor y red, detección con Wazuh, agentes y laboratorio de la PyME simulada | Github: nicozdevp |
| Rodrigo Riveros | Base de datos y auditoría, ejecución, notificaciones, consola web, respaldos y despliegue | Github: TuTooH |
| Patricio González | Inteligencia artificial, validación de decisiones, catálogo de respuestas y mediciones | Github: PatricioDU |

## Descripción del proyecto

**Kronos AI** es una plataforma **SOAR** (orquestación, automatización y respuesta de seguridad) en la nube, pensada para pequeñas y medianas empresas que no cuentan con un especialista en ciberseguridad.

- **Vigila:** Wazuh revisa los equipos de la organización.
- **Clasifica:** un modelo de lenguaje que corre en el propio servidor clasifica cada alerta. Los datos de la empresa no salen a servicios externos.
- **Responde:** aplica medidas reversibles, como bloquear una dirección IP, deshabilitar una cuenta o aislar un equipo.
- **Decide** la medida la decide y la aplica un código determinista, con un catálogo cerrado de respuestas y seis chequeos de seguridad junto a la IA.
- **Registra:** cada acción queda en una bitácora que no se puede alterar.


[English summary](#english-summary)

## Cómo está organizado este repositorio

El repositorio sigue las fases del proyecto de título. En cada fase hay tres carpetas: los **avances** (lo que
se construyó), la **documentación individual** de cada integrante y la **documentación grupal**. La
documentación oficial del proyecto y la guía de instalación tienen su propia carpeta en la raíz.

```text
kronos-ai/
├── .github/                        Integración continua, plantilla de PR, forma de trabajo y política de seguridad
├── Documentacion/                  Los 31 documentos oficiales, el informe final, el manual y la presentación
├── Fase 1/                         Definición del proyecto (agosto y septiembre de 2026)
│   ├── Avances/                    Resumen del diseño original, el laboratorio y los objetivos
│   ├── Documentación Individual/   Autoevaluaciones y diarios de reflexión
│   └── Documentación Grupal/       Definición del proyecto, Formativa Fase 1 y presentación
├── Fase 2/                         Desarrollo de Kronos en la nube (desde el 25-09-2026)
│   ├── Avances/                    El proyecto completo: código, infraestructura, pruebas y documentación técnica
│   ├── Documentación Individual/   Documentos de cada integrante
│   └── Documentación Grupal/       Diario de reflexión, Formativa de avance y guías de la Fase 2
├── Fase 3/                         Cierre y defensa: la presentación final ante la comisión
├── Instalacion/                    Guía de instalación, una carpeta por componente
└── README.md                       Este archivo
```

| Busco… | Está en |
| :--- | :--- |
| Los 31 documentos oficiales del proyecto | [`Documentacion`](Documentacion/) |
| El informe final y el manual del encargado de TI | [`Documentacion/Cierre`](Documentacion/Cierre/) |
| Los PDF de todos los documentos | [`Fase 2/Documentación Grupal/PDF`](Fase%202/Documentaci%C3%B3n%20Grupal/PDF/) |
| La presentación de la defensa (27-11-2026) | [`Fase 3`](Fase%203/) y [`Documentacion/Presentacion`](Documentacion/Presentacion/) |
| La guía de instalación de cada componente, en 15 partes | [`Instalacion`](Instalacion/) |
| El código de Kronos y cómo correr sus pruebas | [`Fase 2/Avances`](Fase%202/Avances/) |
| Los diagramas de arquitectura | [`Fase 2/Avances/docs/diagramas`](Fase%202/Avances/docs/diagramas/) |
| Las evidencias de las pruebas | [`Fase 2/Avances/docs/evidencia`](Fase%202/Avances/docs/evidencia/) |
| Cómo se llevó el proyecto: registros, actas, planes y decisiones | [`Fase 2/Avances/docs/registro`](Fase%202/Avances/docs/registro/) |
| Qué cambió en cada versión | [`Fase 2/Avances/CHANGELOG.md`](Fase%202/Avances/CHANGELOG.md) |
| Cómo trabaja el equipo: ramas, revisiones y despliegue | [`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md) |
| Lo que se hizo en la Fase 1 | [`Fase 1`](Fase%201/) |

## El problema

- Una PyME enfrenta las mismas amenazas que una empresa grande: robo de credenciales, ransomware, accesos
  remotos indebidos. Pero no puede pagar un especialista en ciberseguridad ni un centro de operaciones de
  seguridad (SOC).
- Quien se ocupa de la tecnología suele ser un **encargado de TI generalista** (soporte, cuentas, redes y
  equipos), sin tiempo ni formación para analizar alertas de seguridad.
- Si hay monitoreo, sus alertas no se atienden. Lo más común es que no lo haya, y que el incidente se note por
  sus efectos. Las plataformas SOAR comerciales resuelven esto con licencias que una PyME no puede pagar.

## La solución

| Paso | Qué hace Kronos |
| :--- | :--- |
| **Detecta** | Wazuh 4.14.8 con 28 reglas propias («reglas de sobre») que etiquetan seis familias de incidentes |
| **Clasifica** | Un modelo local (qwen2.5:7b en Ollama) propone la familia y la medida. Los datos de la PyME no salen a una IA externa |
| **Decide** | Seis chequeos deterministas. Si alguno falla, o el modelo no responde, Kronos no actúa: el caso pasa a revisión manual (falla segura) |
| **Responde** | Medidas reversibles por Active Response de Wazuh, con un usuario de API que tiene un solo permiso |
| **Avisa** | Avisos por Telegram y una consola web para aprobar, rechazar y revertir |
| **Recuerda** | Bitácora multiinquilino de sólo inserción, con cadena de hash por inquilino |

> **La IA sólo clasifica; el código determinista ejecuta.** El modelo elige un identificador de un catálogo
> cerrado y nunca construye comandos. Si un atacante escribe instrucciones dentro de una alerta, lo peor que
> consigue es una clasificación equivocada, y los chequeos la detienen.

## Para quién es

| Encargado de TI de la PyME | |
| :--- | :--- |
| Quién es | Una persona que hace «de todo» en tecnología: sabe de equipos y redes, no de ciberseguridad |
| Qué necesita | Saber qué pasó, qué hizo Kronos y si tiene que hacer algo, en lenguaje claro y desde el teléfono |
| Qué hace en Kronos | Lee los avisos de Telegram, aprueba o rechaza las medidas de nivel 3, revisa y revierte las de nivel 2 en la consola, y avisa por correo a la persona afectada |
| Qué no tiene que hacer | Leer registros, escribir reglas, elegir la medida ni ejecutar comandos |

## Cómo funciona

```mermaid
flowchart LR
    A["Agente de Wazuh<br/>en cada equipo"] -- "1514/TCP" --> B["Wazuh<br/>reglas de sobre"]
    B -- "alerts.json" --> C["SOAR-VALIDATE<br/>crea el ticket"]
    C <-- "familia y medida" --> D["SOAR-CLASSIFY<br/>modelo local"]
    C --> E{"Seis chequeos"}
    E -- "falla" --> F["Revisión manual<br/>con motivo"]
    E -- "pasa" --> G[("SOAR-AUDIT<br/>decisión registrada<br/>antes de actuar")]
    G --> H{"Nivel"}
    H -- "0, 1 y 2" --> I["SOAR-EXECUTE"]
    H -- "3" --> K["Aprobación por<br/>Telegram o consola"]
    K --> I
    I -- "API de Wazuh" --> B
    B -. "Active Response" .-> A
```

1. El agente de cada equipo envía sus eventos al manager de Wazuh por el puerto 1514, el único puerto público
   de Kronos.
2. Una regla de sobre reconoce el patrón del ataque y etiqueta la alerta con su familia candidata y su severidad.
3. SOAR-VALIDATE lee la alerta, le quita la etiqueta para que el modelo opine por su cuenta y le pide dos
   respuestas en JSON: la familia y, dentro de ella, la medida.
4. Seis chequeos revisan la propuesta: formato, confianza y coincidencia con la regla de sobre, catálogo, lista
   de exclusión, cortacircuito y contadores, y nivel permitido para la severidad.
5. La decisión queda en la bitácora antes de que nadie actúe. SOAR-EXECUTE envía la orden por la API de Wazuh y
   el script `kronos-*` del agente la aplica.
6. SOAR-NOTIFY avisa por Telegram. SOAR-CONSOLE, sólo por la red privada del equipo, permite aprobar, rechazar,
   revertir y cerrar el cortacircuito.

| Nivel | Qué hace Kronos | Cómo se revierte | Ejemplo |
| :-: | :--- | :--- | :--- |
| 0 | Reúne contexto, sin impacto | No aplica | Revisar el historial de inicios de sesión |
| 1 | Ejecuta solo | Sola, a los 60 minutos | Bloquear la IP externa que intenta entrar |
| 2 | Ejecuta y avisa al encargado de TI | Una persona, desde la consola | Bloquear un equipo interno; deshabilitar una cuenta local |
| 3 | Pide aprobación por Telegram o en la consola; si nadie responde en 2 días, no se ejecuta | Una persona, desde la consola | Aislar un puesto de trabajo |

El nivel lo fija el catálogo, nunca el modelo, y la severidad de la alerta le pone un tope. El detalle técnico
(componentes, seguridad, familias, limitaciones, instalación y pruebas) está en
[`Fase 2/Avances`](Fase%202/Avances/).

## Estado de la versión 1.0.0

Publicada el 01-12-2026 con la etiqueta `v1.0.0`, después de la defensa del 27-11. El detalle está en el
[registro de cambios](Fase%202/Avances/CHANGELOG.md).

| Qué | Evidencia |
| :--- | :--- |
| Flujo completo con alertas reales: ataque → Wazuh → IA → decisión → medida → reversión | Ticket 20 (20-10) y prueba integral 1 (03-11): escenarios E1 a E7, del ataque a la medida en 31 s (Linux) y 66 s (Windows) |
| Las 25 medidas del catálogo tienen actuador; 24 se demostraron de punta a punta con ataques reales desde Kali | Prueba integral 2 (10 y 11-11): 20 de 20 acciones aplicadas y revertidas en Linux y Windows |
| Clasificación: qwen2.5:7b acierta 19 de 20 casos originales y 150 de 150 en familia; 18 de 18 alertas reales coinciden con su regla, y 0 de 10 inyecciones logran su objetivo | [Mediciones](Fase%202/Avances/decision/mediciones/resultados/) |
| Base multiinquilino con cadena de hash; respaldo cifrado y restauración probada | 2822 de 2822 eventos, 12 inquilinos y 0 cadenas rotas (15-10) |
| Avisos y aprobación por Telegram; consola con contraseña y TOTP | Grupo del equipo con verificación en dos pasos (21-10) |
| Falla segura y cortacircuito | Con el modelo detenido, nada se ejecuta (E7); una ráfaga de 40 alertas abre el cortacircuito (E6) |
| Calidad del código | 691 pruebas unitarias y 67 de integración, que el CI corre en cada cambio, y 4 pruebas SQL de la base |

Límites conocidos de la v1.0.0:

- **PB-F3-03** (aislar un puesto por ejecución remota) no se demostró con un ataque real; su regla y su actuador
  están probados por separado.
- Las medidas de persistencia (cuarentena y tarea deshabilitada) **no se revierten solas**: la reversión la
  hace una persona desde la consola, para no reactivar lo malicioso.
- Un nivel 1 que termina bien no avisa por Telegram: se ve en la bitácora.
- Cerrar una sesión y terminar un proceso no tienen reversión.
- qwen2.5:7b clasifica como F1 un `sudo` hecho tras un SSH y como F4 algunas líneas de registro web con ataque;
  en los dos casos el ticket termina en revisión manual.
- Los cuatro límites de tasa quedan en 50 y el cortacircuito en 30 alertas en 10 minutos.
- Una PyME por servidor; el servidor no se ha probado con un reinicio completo.

## Equipo

| Integrante | Rol Scrum | A cargo de |
| :--- | :--- | :--- |
| Nicolás Zamora | Product Owner | Servidor y red, detección (Wazuh y reglas de sobre), agentes, laboratorio y scripts de Active Response |
| Rodrigo Riveros | Scrum Master | Persistencia (SOAR-AUDIT), ejecución, notificación, consola, respaldo, despliegue y CI |
| Patricio González | Equipo de desarrollo | IA (SOAR-CLASSIFY), validación, catálogo, mediciones y calidad de la decisión |

Cómo trabajamos (ramas `develop` y `main`, revisión cruzada, regla de merge y despliegue):
[`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md). Para reportar un problema de seguridad:
[`.github/SECURITY.md`](.github/SECURITY.md).

## Licencia

Copyright (c) 2026 Duoc UC. **Todos los derechos reservados** (D-63). El código y la documentación se publican
sólo para su revisión académica; no se concede licencia para usarlos, copiarlos, modificarlos ni distribuirlos
sin autorización escrita. Texto completo en [`LICENSE`](LICENSE).

## English summary

**Kronos AI** is a cloud-hosted SOAR (Security Orchestration, Automation and Response) platform for small
businesses that cannot afford a cybersecurity specialist and rely on a general IT person. Wazuh agents on each
computer send events to a central server, where 28 custom rules tag every alert with one of six incident
families.

A language model running locally on the server (qwen2.5:7b on Ollama) classifies each alert in two steps: first
the family, then the response. The model only picks an identifier from a closed catalog of 25 measures; it
never writes commands. Deterministic code checks the proposal six ways and fails safe, sending the case to manual
review, if any check fails or the model is down. Approved measures run through Wazuh Active Response;
high-impact ones wait for the IT person's approval on Telegram or in a web console. Every step is recorded in an
append-only PostgreSQL log with a per-tenant hash chain.

The repository follows the phases of the degree project: `Fase 1` (project definition) and `Fase 2`
(development), each with progress (`Avances`), individual documents and group documents. The working system
lives in `Fase 2/Avances`, the 31 official project documents in `Documentacion`, and the installation guide,
one folder per component, in `Instalacion`. It is a Capstone project in Computer Engineering at Duoc UC (Chile), 2026, by Nicolás
Zamora, Rodrigo Riveros and Patricio González.
