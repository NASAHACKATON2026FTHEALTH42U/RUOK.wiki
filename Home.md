> 📄 Generado desde [`docs/README.md`](https://github.com/NASAHACKATON2026FTHEALTH42U/RUOK/blob/main/docs/README.md). No edites esta página: cambia el fichero del repo y regenera la wiki (`scripts/github/build_wiki.py`).

# RUOK — Documentación

> **R U OK? (Are You OK?)** es una herramienta de autoevaluación de salud para astronautas que se adapta al entorno: ISS, Luna, Marte… y también hospitales y residencias geriátricas en la Tierra. Funciona **100 % en local** (es el ordenador de a bordo), simula el enlace con la Tierra con su retardo real y **nunca da por bueno un estado sin datos recientes**.

Reto: NASA Space Apps Challenge 2026, *Create Health Monitoring Software for Astronauts on Space Missions*.
Presentación: **domingo 16:00**.

## Índice

| Documento | Para quién | Qué contiene |
|---|---|---|
| [status.md](Estado-del-proyecto) | Todos | **Estado actual**: qué está hecho, endpoints reales y stubs, P0 pendientes e inconsistencias detectadas |
| [vision-and-scope.md](Vision-y-alcance) | Todos | Reto, idea central, diferenciadores, alcance del MVP y roadmap |
| [architecture.md](Arquitectura) | Dev | Stack, estructura de carpetas, principio local-first y despliegue |
| [backend.md](Backend) | Back | **Guía del backend**: cómo arrancar, estructura actual, SQLite en WAL, reloj inyectable y cómo añadir endpoints |
| [api-contract.md](Contrato-de-la-API) | Front + Back | **Fuente de verdad** de la API v0: convenciones, endpoints y esquemas |
| [data-model.md](Modelo-de-datos) | Back, Front B | **UML de SQLite e IndexedDB**: tablas, índices, stores y flujo de sincronización |
| [auth-and-roles.md](Login-y-roles) | Todos los dev | **Login local y roles**: matriz de acceso por vistas, JWT, PIN, SOS sin sesión |
| [design/hud-style.md](Estilo-HUD) | Front | **Estilo HUD** (ISS, Luna, Marte): tokens, clases `hud-*`, regla móvil sin scroll y cambios por pantalla. Maquetas en `design/mockups/` |
| [control-center-and-devices.md](Centro-de-control-y-dispositivos) | Todos los dev | **Centro de control**, tiempo real (SSE), multi-dispositivo (móviles) y montaje de la red local |
| [environments.md](Entornos) | Back A, Front A | Perfiles de entorno (ISS, Luna, Marte, Tierra, Hospital, Geriatría) |
| [alerts-and-escalation.md](Alertas-y-escalado) | Back B, Front B | Alertas automáticas y manuales, escalera de escalado y enlace simulado |
| [offline-and-liveness.md](Offline-y-liveness) | Todos los dev | Sin pérdida de datos, heartbeat, check-in "R U OK?" y consola as-of |
| [behavioral-health.md](Salud-conductual) | Front B, Back B, Supervisor | Módulo de aislamiento y confinamiento |
| [team-and-schedule.md](Equipo-y-cronograma) | Todos | Roles, cronograma, hitos y reglas de trabajo |
| [backlog.md](Backlog) | Todos | Backlog priorizado por dependencias, con enlace a las GitHub Issues |
| [demo-script.md](Guion-de-demo) | Supervisor + todos | Guion de la demo y plan B |
| [sources.md](Fuentes) | Supervisor | Referencias NASA HRP / ESA y otras fuentes |

## Wiki de GitHub

La wiki es una **copia** de esta carpeta para leerla en GitHub; la fuente de verdad sigue siendo `docs/`. Se regenera con:

```bash
python3 scripts/github/build_wiki.py --publish     # clona la wiki, regenera las páginas y hace push
python3 scripts/github/build_wiki.py --out ./wiki  # solo genera los ficheros, para revisarlos
```

⚠️ GitHub solo ofrece wiki en repos **privados** con un plan de pago. Con la organización en el plan Free hace falta que el repo sea público. Además, la primera página hay que crearla una vez desde la web (pestaña *Wiki* → *Create the first page*) para que exista el repositorio de la wiki.

## Reglas de oro
0. **Nunca hagas push directo a `main`.** Todo entra por PR con la CI en verde. Lee [`LEEME.txt`](https://github.com/NASAHACKATON2026FTHEALTH42U/RUOK/blob/main/LEEME.txt).

1. **El contrato manda.** Cualquier cambio en la API se hace primero en [api-contract.md](Contrato-de-la-API) y se avisa en el canal del equipo.
2. **Sin datos = desconocido.** Nada se pinta en verde si no hay datos recientes.
3. **Local-first.** Nada depende de internet ni de la nube. Los dispositivos (móviles, tablets) se conectan al servidor de a bordo por **red local sin internet**.
4. **Congelación de funcionalidades el domingo a las 11:00.** A partir de ahí solo se arreglan bugs y se pule.

> ⚠️ RUOK es un prototipo de hackathon y **no es un dispositivo médico**.
