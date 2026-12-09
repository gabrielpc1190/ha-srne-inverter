---
type: project
title: ha-srne-inverter
description: "Integración custom de Home Assistant (`srne_inverter`) para inversores SRNE/BlueSun leídos por logger Solarman (V5, TCP 8899): monitoreo y control local sin nube para Client A main house (2) y Yoga (6)."
production: true
status: active
stack: [python, home-assistant, pysolarmanv5, modbus, pytest]
deploy: "Desplegado el 2026-09-14 en el HA de GADI (172.16.10.12), primero a mano (tar sobre SSH) y desde ese mismo día gestionado por HACS (repositorio custom, installed_version sigue el commit de `main`). 2 config entries (Client Inv 1/2), 174 entidades vivas. Vista Lovelace 'Inversores Cliente' creada el mismo día."
repo: "git@github.com:gabrielpc1190/ha-srne-inverter.git"
tags: [gadi, clientes, solar, home-assistant]
related: ["Client A site (Main House)", "HomeAssistant", "inverter-bridge"]
---

# ha-srne-inverter — integración HA para inversores SRNE/BlueSun vía logger Solarman

> 🔴 **Nota 2026-11-16 (D4):** este repo es público (HACS). Los datos del cliente (host, seriales, nombres, evidencias) se retiraron del presente y del historial (reescrito): aquí quedan nombres neutros (`Client A`, `client_inv_N`) y direcciones/seriales ficticios (`192.0.2.x`, `1234567001/2`). En el HA de GADI las entidades vivas conservan el nombre original de la config entry (el nombre sale de la config entry, no del código). Los originales están en `la carpeta del cliente en Redes-Clientes (subcarpeta `inversores-srne/`)`.

## Qué es y por qué

Gabriel tiene inversores BlueSun 10 kW (base **SRNE**, fw `V8.18.006`, mapa Modbus SRNE V1.96) con logger WiFi
**Solarman LSW-5** en **Client A main house (2, paralelo split-phase)** y **Yoga (6)**, más unidades guardadas.
Quiere monitorearlos y ajustarlos **desde el HA de GADI sin la nube de Solarman**, con valores reales por registro
y sin suponer que todas las unidades son iguales. Decisión del 2026-09-13 (~10:45 CST): **integración propia**
`srne_inverter`, en vez de la integración HACS Solarman (davidrapan) — esa depende de descubrimiento UDP que no
cruza subredes y sus perfiles no sondean capacidades por unidad. GADI (2 SunGoldPower por RS485 con
`inverter-bridge`) queda fuera: el logger no daría más datos.

## Estado (2026-09-14, tras la prueba en vivo)

- ✅ **Diseño aprobado en alcance**: [`docs/superpowers/specs/2026-09-13-srne-inverter-integration-design.md`](docs/superpowers/specs/2026-09-13-srne-inverter-integration-design.md)
  (hechos verificados de los equipos, arquitectura, entidades v1, pruebas, despliegue). Tiene notas de corrección
  🔴 2026-09-14 que reflejan lo que la prueba en vivo refutó del diseño original — leerlas antes de asumir el spec
  al pie de la letra.
- ✅ **Plan ejecutado completo**: [`docs/superpowers/plans/2026-09-13-srne-inverter-integration.md`](docs/superpowers/plans/2026-09-13-srne-inverter-integration.md)
  — las 16 tareas de software (1–16, núcleo sin HA + runtime HA) están **cerradas**, cada una con revisión Opus y
  al menos una ronda de fix. Ledger completo, decisión por decisión, en
  [`.superpowers/sdd/2026-09-13-srne-inverter-integration/progress.md`](.superpowers/sdd/2026-09-13-srne-inverter-integration/progress.md)
  (no editar — es registro histórico).
- ✅ **Código terminado**: ~43 commits en la rama `feat/srne-inverter-integration` (`git log --oneline master..HEAD`),
  **252 pruebas pasando, 0 fallos**. Incluye: núcleo sin dependencia de `homeassistant` (`registers.py` con mapa
  SRNE V1.96, `transport/` Solarman V5 async con lock single-client y taxonomía de errores, `probe.py` de sondeo
  de capacidades por unidad, `tools/probe.py` CLI standalone), `coordinator.py` con sondeo escalonado HOT/WARM/COLD
  y reintentos con backoff, **61 sensores + 1 binary_sensor + 18 number + 5 select** generados dinámicamente desde
  el mapa de registros, `switch.py` (pausa de conexión, para liberar el logger a otra herramienta), `button.py`
  (re-sondeo), `config_flow.py` (formulario en/es con scrape del serial de `status.html`), `diagnostics.py`
  (con scrubbing de host/serial) y `services.py` (`read_register`, `write_register`, `reprobe`).
- ✅ **Primera corrida contra hardware real, 2026-09-14** — Client A main house, los dos inversores
  (`192.0.2.240` esclavo 1, `192.0.2.242` esclavo 2). Detalle completo en las notas de la
  prueba en vivo (retiradas de este repo público; viven en la carpeta local del cliente, `Redes-Clientes/<cliente>/inversores-srne/evidence/`).
  - Sondeo: **10/10 bloques soportados en ambos**, sondeo completo en 3,7 s (inv1) / 3,5 s (inv2) — contra un
    plazo de 60 s y un intervalo HOT de 10 s, margen amplio.
  - Escritura: **4 ensayos autorizados** (SOC bajo `0xE01E` 15→16→15; ecualización `0xE007`→142 con BMS activo,
    rechazada limpiamente por el firmware; tipo de batería `0xE004` 6→USER(0)→6, con restauración de otros 9
    registros verificada; ecualización con BMS suspendido, primera captura con equalize/boost/float distintos).
    Los cuatro con foto previa de los 48 registros `E000-E02F`, relectura y comparación final: **cero deriva**.
  - **Cuatro hechos del mapa de registros que la prueba corrigió** (ya aplicados en el commit `a9e2795`,
    "fix(registers): correct 4 register-map facts found by the first live run", 252 pruebas tras el fix):
    1. `grid_current_l2` estaba en `0x022B` — con carga real (15,5 A / 16,9 A y `machine_state=2`, bypass CA)
       leyó **0,0 A en ambos equipos**. El correcto es `0x0238` (15,6 A / 17,3 A, siguiendo la carga). `0x022B`
       quedó deliberadamente sin mapear; su significado real se desconoce. El script viejo
       `client_inverters_read.py` tenía razón; el perfil YAML (fuente elegida en el diseño) estaba mal.
    2. `0x0018-0x001B` **no es el número de serie** del inversor: lee `[0,0,1,45]` (inv1) y `[0,0,2,45]` (inv2) —
       el tercer valor es el ID de esclavo Modbus, no un serial. Campo renombrado a `device_info_tail`.
    3. `0xE03A+` **no está ausente**, al contrario de lo que decía el spec original: responde `[0,0]`, y más
       adelante en el mismo tramo `0xE100`/`0xE116`/`0xE121` devuelven datos estructurados. Todo `0xE03A-0xE12F`
       está presente en este firmware.
    4. `0x0112+` y `0xE21F+` **sí están genuinamente ausentes** — esto confirmó el spec, no lo contradijo
       (`IllegalDataAddress` en ambos rangos).
  - 🔴 **Hecho operativo que hay que dejar visible, porque si no alguien lo va a reportar como bug**: con
    comunicación BMS activa (`E215 = 1`, el estado normal deliberado en Client A site — Gabriel prefiere que la
    batería le dicte los valores al inversor), el firmware **rechaza** las escrituras a `E007`/`E008`/`E009`
    (ecualización/boost/flotación) con `IllegalDataValue` de Modbus (`InvalidRegisterValueError` en nuestro
    transporte). Las tres entidades `number` correspondientes van a fallar **siempre** en una unidad gestionada
    por BMS — es el comportamiento buscado (fallo seguro y ruidoso, no un valor que aparenta aceptarse), y el
    registro que habilita esas escrituras es **`E215`**, no el tipo de batería `E004`. Los umbrales existen para
    el caso de una batería que NO se comunica con el inversor, que Gabriel confirmó el 2026-09-14 que la
    integración debe soportar igual.
- ✅ **Desplegada en el HA de GADI, 2026-09-14 (tarea 18)**: `custom_components/srne_inverter` copiado por `tar`
  sobre SSH a `/config/custom_components/` (el shell Alpine del addon SSH de HA OS no tiene `rsync`), `ha core
  restart` confirmado limpio (log: "We found a custom integration srne_inverter which has not been tested by
  Home Assistant", sin traceback). Dos config entries creadas por API REST (`tools/add_client_entries.py`):
  "Client Inv 1" y "Client Inv 2", ambas `state: loaded`. **174 entidades verificadas vivas** con valores
  coherentes (ej. `sensor.client_inv_1_battery_soc = 99`, `select.client_inv_1_output_priority = SUB`,
  `sensor.client_inv_1_grid_current_l2 = 12.6`).
- ✅ **Vista Lovelace "Inversores Cliente", 2026-09-14 (tarea 19)**: `tools/ha_add_client_inverters_view.py`
  creó la vista (`path: client-inversores`) en el dashboard `dashboard-client`, con backup previo a JSON. 8
  badges, 2 columnas (una por inversor), 4 tarjetas cada una (Batería, Red y salida, Configuración, Estado de la
  integración) más 2 history-graphs (SOC 24h, corriente de carga desde red 6h). Verificado por lectura del
  config guardado — 0 entidades omitidas.
- ✅ **Decisiones de Gabriel, 2026-09-14**: autorizó el despliegue (tarea 18), la vista Lovelace (tarea 19) y las
  escrituras de la prueba en vivo.
- ✅ **Repo publicado en GitHub, 2026-09-14** (creado privado; ese mismo día se hizo PÚBLICO a propósito para HACS, ver «Repo en GitHub PÚBLICO» más abajo): `gabrielpc1190/ha-srne-inverter` (SSH, rama `main`), pedido
  explícito de Gabriel tras cerrar el plan. La rama `feat/srne-inverter-integration` se fusionó (fast-forward) y
  se borró — toda la historia vive en `main`. Habilita instalar por HACS como repositorio custom (pendiente
  agregarlo así en el HA de GADI si se quiere reemplazar la instalación manual).
- ✅ **Plan de 20 tareas cerrado por completo, 2026-09-14** (software, prueba en vivo, despliegue, Lovelace y esta
  documentación). La integración está en **operación normal**, no en desarrollo activo.

## Cómo retomar (línea de reentrada)

> La integración está **en operación**, no en desarrollo: las 20 tareas del plan están cerradas (código, prueba
> en vivo, despliegue a GADI, vista Lovelace, documentación). Para monitoreo normal no hay nada que retomar —
> revisar la vista Lovelace "Inversores Cliente" o las entidades `sensor.client_inv_{1,2}_*` alcanza.
>
> **9-dic-2026:** el segundo sitio (6 inversores, que contestan solo en la dirección Modbus 255) ya está dado de alta en el HA de GADI. Para eso se añadieron los sensores de las cadenas PV (`pv1_*` en el bloque `battery`; `pv2_*` en el bloque propio `pv2`, 0x010F), el total derivado `pv_power_total` y el rango de esclavo hasta 255 (commit `8b8ad67`, 255 pruebas). Los datos de ese sitio (IPs, seriales) no van en este repo público.
>
> Si en el futuro hace falta tocar código de nuevo (un hallazgo de campo, un firmware distinto en Yoga, etc.),
> arrancar por las notas de la prueba en vivo (fuera de este repo, ver arriba) y el
> ledger histórico
> [`.superpowers/sdd/2026-09-13-srne-inverter-integration/progress.md`](.superpowers/sdd/2026-09-13-srne-inverter-integration/progress.md)
> (no editarlo, es registro histórico) para no repetir terreno ya pisado. Antes de reabrir cualquier prueba
> contra hardware real, matá los monitores que tengan abierto el logger:
> `for p in $(pgrep -f "client_watc[h].py"); do kill $p; done` (cada logger Solarman acepta UN cliente TCP).
> Tests con `.venv/bin/python -m pytest -q` (252 pruebas, ~394 s corridas en foreground — no backgroundear, un
> agente ya perdió una corrida por matar el directorio de un pytest backgroundeado a medias).

## Datos de los equipos de prueba (Client A main house)

| Inversor | Logger IP (lease estático) | Serial logger | Esclavo Modbus |
|---|---|---|---|
| 1 (host del paralelo) | `192.0.2.240` | `1234567001` | 1 |
| 2 | `192.0.2.242` | `1234567002` | 2 |

Web del logger: `http://<ip>/status.html` (auth básica `admin`/`admin`) expone el serial como `cover_mid`. Los de Yoga: dados de alta el 9-dic-2026 (esclavo 255; datos en la carpeta local del cliente). Herramientas ya
existentes que hablan V5 con estos equipos: `Redes-Clientes/ClientA/tools/` (`client_inverters_read.py`,
`client_watch.py`, `client_test_register.py`, `client_set_user_voltages.py`).

## Convenciones

- Código, identifiers, commits (Conventional Commits, sin trailer de co-autoría — Gabriel es el autor, Claude escribe) en inglés; docs en español.
- **Repo en GitHub PÚBLICO desde el 2026-09-14**: `gabrielpc1190/ha-srne-inverter` (SSH, rama `main`). Se creó
  privado ese mismo día, pero el token OAuth que HACS trae de fábrica (device-flow, cliente `395a8e...`) **no
  tiene ningún scope** y no puede ver repos privados de nadie — para que HACS instalara este repo como
  repositorio custom había que darle a HACS un token con `repo` (alcance global de toda la instancia, no por
  repo) o hacer público este repo. Gabriel eligió hacerlo público (2026-09-14): el código no tiene secretos
  (revisado antes del primer push), a costa de exponer la topología de Client A site (IPs `192.0.2.x`,
  seriales de los loggers Solarman) a quien vea el repo. Nunca push sin OK explícito de Gabriel, aunque el
  remoto ya exista.
- **Gestionado por HACS desde el 2026-09-14**: repositorio custom, categoría "Integración". Las actualizaciones
  de código llegan actualizando el repositorio en HACS (Ajustes → HACS → esta integración → Redownload), no por
  `tools/deploy_to_gadi.sh` — ese script queda como método de respaldo si HACS no está disponible.
- `registers.py` y `transport/` **no importan `homeassistant`** (los usa también `tools/probe.py`).
- Toda escritura a un inversor relee el registro y falla si no coincide. Nada de valores asumidos.

## Copia duplicada del mapa de registros (anotado 16-nov-2026)

`docs/reference/inverter-bridge_srne_map.py` es una **copia** de `casa-gadi/inverter-bridge/inverter_bridge/srne_map.py`, que es la fuente (idénticas por `diff` el 16-nov-2026). No se edita aquí: se cambia en `inverter-bridge` y se vuelve a copiar. Los dos repos son públicos en GitHub.
