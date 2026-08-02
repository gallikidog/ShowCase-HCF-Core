# ⚡ Vyzex Core (HCF & KitMap Monolithic Engine) ⚡

[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen.svg)](https://github.com/gallikidog/hcf-core)
[![Version](https://img.shields.io/badge/Version-1.0--SNAPSHOT-blue.svg)](https://github.com/gallikidog/hcf-core)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.8.8-orange.svg)](https://spigotmc.org)
[![Author](https://img.shields.io/badge/Author-Valen-purple.svg)](https://github.com/gallikidog)

**Vyzex Core** es una solución monolítica de alto rendimiento para servidores de **Minecraft HCF (Hardcore Factions)** y **KitMap** en versión **1.8.8**. Diseñada desde cero con arquitectura modular, persistencia híbrida NoSQL (MongoDB/FlatFile), optimizaciones NMS de baja latencia, sistema propio de Nametags por relaciones, personalización 100% de Scoreboard, Tablist y Mensajes, y un sistema completo de eventos, habilidades y gestión de facciones.

---

## 📋 Tabla de Contenidos
- [✨ Características Principales](#-características-principales)
- [🏷️ Sistema Nativo de Nametags por Relaciones & Focus](#️-sistema-nativo-de-nametags-por-relaciones--focus)
- [🎮 Modos de Juego (HCF vs KITMAP)](#-modos-de-juego-hcf-vs-kitmap)
- [📊 Personalización 100% en `config.yml` (Scoreboard, Tablist & Mensajes)](#-personalización-100-en-configyml-scoreboard-tablist--mensajes)
- [⚔️ Sistema de Facciones & `/f focus`](#️-sistema-de-facciones--f-focus)
- [👑 Sistema de KOTH (King Of The Hill)](#-sistema-de-koth-king-of-the-hill)
- [📦 Sistema de Cajas (Crates) & Hologramas NMS](#-sistema-de-cajas-crates--hologramas-nms)
- [🌌 Sistema de Mundo End & WARZONE END](#-sistema-de-mundo-end--warzone-end)
- [🪄 Sistema de Encantamientos Avanzados (Tim The Enchanter)](#-sistema-de-encantamientos-avanzados-tim-the-enchanter)
- [🎒 Administración de Kits & Persistencia en MongoDB (`/kitsadmin`)](#-administración-de-kits--persistencia-en-mongodb-kitsadmin)
- [🔮 Mecánicas Avanzadas de Ender Pearls (Fence Gates & Hilos)](#-mecánicas-avanzadas-de-ender-pearls-fence-gates--hilos)
- [💥 Habilidades Únicas & Efectos de Armadura](#-habilidades-únicas--efectos-de-armadura)
- [🛡️ Clases PvP (Bard, Archer, Rogue)](#️-clases-pvp-bard-archer-rogue)
- [🛠️ Mecánicas de Supervivencia (Combat Logger & Auto-Stairs)](#️-mecánicas-de-supervivencia-combat-logger--auto-stairs)
- [🛣️ Generador Asíncrono de Carreteras (RoadGen 3D)](#️-generador-asíncrono-de-carreteras-roadgen-3d)
- [📜 Guía Completa de Comandos & Permisos](#-guía-completa-de-comandos--permisos)
- [🔑 Matriz Completa de Permisos](#-matriz-completa-de-permisos)
- [⚙️ Estructura del `config.yml`](#-estructura-del-configyml)
- [🛠️ Compilación e Instalación](#️-compilación-e-instalación)

---

## ✨ Características Principales

- **Arquitectura Monolítica**: Todo en un solo JAR (Facciones, DTR, Scoreboard, Tablist, Nametags, Crates, KOTH, Economía, Habilidades, Deathban, LunarClient Hook).
- **Sistema Nativo de Nametags**: Manejo de Nametags por relación con Apollo Nametag Module para Lunar moderno, LunarClient-API legacy como fallback y Scoreboard Teams estables para vanilla 1.8.
- **Personalización al 100%**: Scoreboard dinámico sin parpadeos, Tablist multilínea y **todos los mensajes** del plugin son totalmente editables desde `config.yml`.
- **Hologramas 1.8 NMS mediante Paquetes**: Hologramas flotantes sobre las cajas generados por paquetes del cliente (`PacketPlayOutSpawnEntityLiving` / `PacketPlayOutEntityDestroy`). Sincronización continua en carga de chunks y teletransportes sin desaparición visual.
- **Persistencia Híbrida**: Soporta tanto **MongoDB** para escalabilidad de red como almacenamiento local **YAML** automático.
- **WorldEdit & FAWE Integration**: Selección nativa por WorldEdit / FastAsyncWorldEdit o Claiming Wand interactiva para definir zonas de KOTH y reclamos de facción.

---

## 🏷️ Sistema Nativo de Nametags por Relaciones & Focus

Vyzex Core integra su propio motor de **Nametags por relación** con tres rutas de renderizado:

- **Apollo / Lunar moderno**: usa `Apollo Nametag Module` para multilínea real, incluyendo vista propia en F5 cuando Apollo está instalado.
- **LunarClient-API legacy**: usa `overrideNametag` y `LCPacketNametagsUpdate` como compatibilidad secundaria.
- **Vanilla 1.8**: usa Scoreboard Teams por viewer con `prefix + nick + suffix`, respetando el límite de 16 caracteres del protocolo.

### 🎨 Reglas de Color por Relaciones
- **Miembros de Facción (`Teammate`)**: Nombre en **Verde (`&a`)**.
- **Aliados (`Ally`)**: Nombre en **Rosa (`&d`)**.
- **Enemigos / Sin Facción (`Enemy`)**: Nombre en **Amarillo (`&e`)**.
- **Enfocados (`Focus`)**: Nombre en **Rojo Claro (`&c`)** al usar `/f focus <facción|jugador>`.

### 📈 Reglas de Color para DTR
- **DTR Positivo (`>= 0.0`)**: DTR formateado en **Verde (`&a`)**.
- **DTR Negativo (`< 0.0` / Raidable)**: DTR formateado en **Rojo (`&c`)**.

### 👻 Invisibilidad & Vanish
- Si un jugador consume una **Poción de Invisibilidad**, entra en **Vanish** (`vanished`/`invisible`) o es un Staff oculto mediante AquaCore/Vanish, **su Nametag se oculta al 100% automáticamente**.

---

## 🎮 Modos de Juego (HCF vs KITMAP)

Vyzex Core permite alternar todo el comportamiento del servidor mediante una sola opción en `config.yml`:

```yaml
core-mode: "HCF" # Opciones: "HCF" o "KITMAP"
```

- **Modo HCF**: Sistema de **Deathban** activo. Al morir, los jugadores son expulsados por un tiempo configurable basado en su rango (`VIP`, `MVP`, `Media`, etc.) o pueden ser revividos usando vidas (`/revive`).
- **Modo KITMAP**: El sistema de **Deathban** se **desactiva automáticamente**. Las muertes no expulsan a los jugadores ni consumen vidas.

---

## 📊 Personalización 100% en `config.yml` (Scoreboard, Tablist & Mensajes)

Tanto el **Tablist**, el **Scoreboard** como **cada mensaje transmitido en el servidor** se pueden personalizar en `config.yml`:

### 📌 Tablist Multilínea & Placeholders
**Placeholders disponibles en Tablist**: `{player}`, `{ping}`, `{online}`, `{max_online}`, `{faction}`, `{dtr}`, `{balance}`, `{kills}`, `{deaths}`, `{lives}`.

### 📌 Scoreboard Editable Línea por Línea
**Placeholders disponibles en Scoreboard**:
- `{claim}` / `{location}`: Nombre del terreno donde está parado el jugador.
- `{faction}`: Nombre de la facción del jugador.
- `{dtr}`: DTR actual de la facción.
- `{balance}`: Dinero en el saldo del jugador.
- `{kills}`, `{deaths}`, `{lives}`: Estadísticas del jugador.
- `{footer}`, `{domain}`: IP / Dominio del servidor.
- Timers dinámicos: `{sotw}`, `{eotw}`, `{pvp-timer}`, `{combat-tag}`, `{spawn-tag}`, `{koth}` (solo se muestran si están activos).

---

## ⚔️ Sistema de Facciones & `/f focus`

- **Reclamo de Terrenos (Claiming)**: Selección con **Claiming Wand** o **WorldEdit/FAWE**. Pilares holográficos de cristal y partículas al seleccionar esquinas.
- **Raidable & DTR**: Calculo dinámico de DTR. Al caer a `<= 0.0 DTR`, la facción queda en estado **Raidable**.
- **Comando Focus**: `/f focus <facción|jugador>` cambia automáticamente los Nametags de los enemigos objetivo a **Rojo Claro (`&c`)**. Usar `/f unfocus` para limpiar el objetivo.
- **Canales de Chat**: `/f c f` (Facción), `/f c a` (Alianza), `/f c p` (Capitanes), `/f c public` (Público).
- **Facciones del Sistema**: `Spawn` (Safezone), `WARZONE END` (Warzone automática del End) y facciones personalizadas administrables vía GUI interactiva (`/f adminfactions`).

---

## 👑 Sistema de KOTH (King Of The Hill)

- **Asistente de Creación en 2 Fases**: Recompensa económica en chat e ítems de premio vía GUI.
- **Premios Automáticos**: Dinero al banco de la facción victoriosa e ítems entregados al jugador.
- **Eliminación limpia**: Comando `/koth delete <nombre>`.

---

## 📦 Sistema de Cajas (Crates) & Hologramas NMS

- **Cajas Personalizadas**: Recompensas configurables con porcentajes de caída.
- **Hologramas Inalterables por Chunks**: Proximidad de 64 bloques con actualización constante mediante paquetes NMS al cargar chunks o cambiar de mundo.
- **Evento Keyall**: Comando `/keyall <caja> <cantidad>` para repartir llaves globales.

---

## 🌌 Sistema de Mundo End & WARZONE END

- **Warzone Automática**: Reclamado automático como `WARZONE END`.
- **Protección & PvP**: Construir/destruir bloqueado; PvP 100% activo.
- **Salida por Agua (`End Exit`)**: Contacto con agua o portales en el End teletransportan limpia y suavemente a la ubicación fijada con `/setendexit`.
- **Muerte en el Vacío**: Caer al vacío en el End ocasiona la muerte normal del jugador.

---

## 🪄 Sistema de Encantamientos Avanzados (Tim The Enchanter)

- **Niveles Custom e Inseguros**: Encantamientos sin límites vainilla (ej: Sharpness 10, Protection 10, Knockback 1000).
- **Subcomandos**: `/enchant <encantamiento> <nivel|max>`, `/enchant all [nivel]`, `/enchant natural [nivel]`.
- **Alias**: Nombres cortos (`sharp`, `prot`, `eff`, `unb`, `kb`, `fa`, `loot`, `fort`, `power`, `thorns`).

---

## 🎒 Administración de Kits & Persistencia en MongoDB (`/kitsadmin`)

Vyzex Core incluye un sistema avanzado e interactivo de **Administración y Creación de Kits** con almacenamiento híbrido en **MongoDB** y respaldo en YAML:

- **Flujo de Selección Interactivo**: Abre el menú GUI (`/kitsadmin`), selecciona un kit, equipa tu personaje con la armadura e ítems, y guárdalo usando `/kitsadmin save`.
- **Serialización Total de ítems**: Guarda materiales, cantidades, durabilidad, nombres personalizados, lore y todos los niveles de encantamientos.
- **Persistencia NoSQL (MongoDB)**: Los kits se guardan en la base de datos MongoDB. Si MongoDB no está habilitado, usa archivos locales automáticamente como fallback.

---

## 🔮 Mecánicas Avanzadas de Ender Pearls (Fence Gates & Hilos)

1. **Puertas de Valla ABIERTAS (Fence Gate Pass-through)**:
   - Si una puerta de valla está **ABIERTA**, las Ender Pearls traspasan la valla en mid-air y continúan volando hacia su objetivo.
   - Si la puerta de valla está **CERRADA**, la Ender Pearl colisiona de forma normal.
2. **Colisión en Hilos de Trampa (`TRIPWIRE` / `STRING`)**:
   - Las Ender Pearls **colisionan inmediatamente al hacer contacto** con un hilo de trampa. Teletransporta al jugador al bloque exacto del hilo con sonido y daño normal sin atravesarlo.
3. **Restricción en Safezones & Cooldown**: Bloqueo total del lanzamiento dentro de reclamaciones Safezone.

---

## 💥 Habilidades Únicas & Efectos de Armadura

1. **Switcher Ball**: Lanza una bola de nieve a un enemigo para cambiar posiciones.
2. **Pocket Bard**: Pepita de oro que otorga Fuerza II y Resistencia I a tu facción.
3. **Anti-Ability Ball**: Huevo que inhibe las habilidades del enemigo durante 10 segundos.
4. **Armor Effects (`/armoreffect <efecto> [nivel]`)**: Aplica efectos de poción permanentes con duración infinita al equipar piezas de armadura, sin parpadeos visuales al remover los reenvíos de paquetes por segundo.

---

## 🛡️ Clases PvP (Bard, Archer, Rogue)

Vyzex Core implementa un sistema avanzado de clases PvP basadas en armaduras con mecánicas dinámicas:

1. **Bard (Armadura de Oro)**: Regenera energía pasivamente a lo largo del tiempo. Permite usar ítems específicos consumiendo energía para brindar beneficios de área (20 bloques) a los miembros de la facción.
2. **Archer (Armadura de Cuero)**: Impactar a un enemigo con una flecha lo marca durante 5 segundos, aumentando todo el daño que recibe en un 25%.
3. **Rogue (Armadura de Malla)**: Apuñalar a un jugador por la espalda con una Espada de Oro inflige un daño crítico masivo (daño verdadero), consumiendo el arma con un tiempo de reutilización de 15 segundos.

---

## 🛠️ Mecánicas de Supervivencia (Combat Logger & Auto-Stairs)

1. **Combat Logger NPC**: Al desconectarse en medio de un combate (*Combat Tag* activo), aparecerá un Aldeano estático (sin IA) portando el nombre del jugador en color rojo.
2. **Auto-Stairs (Limpiador de Cobblestone)**: Cuando el agua y la lava colisionan, en lugar de generar un bloque de piedra rojiza (Cobblestone), genera automáticamente una **Escalera de Cobblestone**, facilitando la movilidad.

---

## 🛣️ Generador Asíncrono de Carreteras (RoadGen 3D)

`/roadgen <N|S|E|W> <largo> <ancho> <bloque_base> <bloque_borde>` genera carreteras 3D de forma asíncrona (1,000 bloques por tick) sin caídas de TPS.

---

## 📜 Guía Completa de Comandos & Permisos

### 👥 Comandos para Jugadores
| Comando | Alias | Descripción |
| :--- | :--- | :--- |
| `/f focus <fac\|jugador>`| - | Enfoca a una facción o jugador (Nametag rojo) |
| `/f create <nombre>` | `/t`, `/team` | Crea una nueva facción |
| `/f disband` | - | Disuelve la facción (Solo Líder) |
| `/f show [nombre]` | `/f info` | Muestra la información de una facción |
| `/f join <facción>` | - | Se une a una facción con invitación |
| `/f sethq` | `/f sethome` | Establece el HQ de la facción (Capitán+) |
| `/f hq` | `/f home` | Teletransporta al HQ de la facción |
| `/f deposit <cantidad>` | - | Deposita dinero en el banco de la facción |
| `/f claim` / `/f unclaim` | - | Entrega la Claiming Wand para reclamar terreno (Capitán+) |
| `/f map` | - | Muestra el mapa de reclamos (Pillars visuales) |
| `/f chat [p\|f\|a\|public]`| `/f c` | Cambia el canal de chat de la facción |
| `/sotw enable` | - | Desactiva tu inmunidad personal de SOTW |
| `/pvp enable` | - | Desactiva tu protección de PvP Timer |
| `/lives send <jugador> <cant>`| - | Envía vidas a otro jugador |
| `/kits` | `/kit` | Muestra y equipa kits disponibles |
| `/shop` | `/tienda` | Abre el menú de la Tienda Virtual |
| `/spawn` | - | Inicia el teletransporte al Spawn |

### 🛡️ Comandos para Staff / Admin
| Comando | Descripción | Permiso Requerido |
| :--- | :--- | :--- |
| `/hcf reload` | Recarga configuraciones. | `hcf.admin` |
| `/f admin` | GUI para gestionar facciones del sistema. | `hcf.admin` |
| `/f setdtr <fac> <valor>` | Modifica el DTR de una facción. | `hcf.admin` |
| `/sotw start <tiempo>` | Inicia evento SOTW. | `hcf.admin` |
| `/eotw start` | Inicia el evento EOTW. | `hcf.admin` |
| `/timer <add\|remove>` | Modifica timers a jugadores. | `hcf.admin` |
| `/keyall <caja> <cant>` | Evento de llaves global. | `hcf.admin` |
| `/kitsadmin` | GUI para crear/editar Kits. | `hcf.admin` |
| `/crates` | Creación/Edición/Setplace de Cajas. | `hcf.admin` |
| `/ability give` | Entrega ítems de habilidad. | `hcf.admin` |
| `/armoreffect add` | Aplica efecto permanente a armadura. | `hcf.admin` |
| `/koth create <nombre>` | Crea un KOTH. | `hcf.admin.koth` |
| `/koth start <nombre>` | Inicia un evento KOTH. | `hcf.admin.koth` |
| `/setborder <distancia>` | Establece el límite del mundo. | `hcf.admin` |
| `/setendexit` | Define salida del End (`End Exit`). | `hcf.admin` |
| `/roadgen <dir> <l><a...>`| Genera carreteras asíncronamente. | `hcf.admin` |
| `/enchant <ench> <lvl>` | Encantamientos sin límites. | `hcf.command.enchant` |

---

## 🔑 Matriz Completa de Permisos

| Nodo de Permiso | Descripción |
| :--- | :--- |
| `hcf.admin` | Permiso de administración general. |
| `hcf.admin.koth` | Permiso exclusivo para la administración de eventos KOTH. |
| `hcf.admin.bypass` / `hcf.admin.build` | Permite construir y destruir en zonas protegidas. |
| `hcf.command.enchant` | Permite utilizar `/enchant`. |
| `hcf.deathban.bypass` | Exime al jugador de ser sancionado con Deathban. |
| `hcf.deathban.media` | Reduce el tiempo de Deathban a 15 minutos. |
| `hcf.deathban.mvp` | Reduce el tiempo de Deathban a 30 minutos. |
| `hcf.deathban.vip` | Reduce el tiempo de Deathban a 45 minutos. |

---

## ⚙️ Estructura del `config.yml`

El núcleo es altamente configurable y se ha diseñado pensando en escalabilidad. 
A continuación se muestra un extracto del archivo `config.yml` con sus principales secciones debidamente comentadas:

```yaml
# =========================================================
#       VYZEX CORE - MONOLITHIC ARCHITECTURE CONFIG
# =========================================================

# Modalidad del servidor: HCF o KITMAP
core-mode: "HCF"
server-name: "Vyzex"

# ---------------------------------------------------------
# Database Infrastructure Settings (NoSQL Hybrid)
# ---------------------------------------------------------
database:
  mongodb:
    enabled: false
    uri: "mongodb://localhost:27017"
    host: "127.0.0.1"
    port: 27017
    database: "hcf_core"

# ---------------------------------------------------------
# Spawn & Teleportation Settings
# ---------------------------------------------------------
spawn:
  teleport-delay-seconds: 10
  cooldown-seconds: 30

# ---------------------------------------------------------
# Timers & Cooldown Settings
# ---------------------------------------------------------
timers:
  pvp-timer-seconds: 1800 # Duración del PvP Timer en segundos (30 min)
  combat-tag-seconds: 30  # Duración del Combat Tag en segundos
  stuck-teleport-seconds: 30
  logout-teleport-seconds: 30
  apple-cooldown-seconds: 10
  gapple-cooldown-seconds: 3600
  enderpearl-cooldown-seconds: 15

# ---------------------------------------------------------
# Faction System Settings
# ---------------------------------------------------------
faction:
  max-members: 10
  max-allies: 1
  dtr:
    base-per-player: 1.0
    max-dtr: 5.5
    solo-dtr: 1.10
    death-penalty: 1.0
    regen-per-minute: 0.1
    freeze-minutes-on-death: 30
  claiming:
    price-per-block: 5.0
    buffer-from-other-claims: 5
    min-claim-size: 5
    wand:
      name: "&b&lClaiming Wand &7(Right/Left Click)"

# ---------------------------------------------------------
# Nametag Settings (Relation Colors)
# ---------------------------------------------------------
nametags:
  enabled: true
  format-with-faction: "&6[&2{faction} &a{dtr}&6] {relation_color}"
  format-without-faction: "{relation_color}"
  lunar:
    enabled: true
    debug: false
  colors:
    teammate: "&a"
    ally: "&d"
    enemy: "&e"
    focused: "&c"

# ---------------------------------------------------------
# Tablist & Scoreboard Settings
# ---------------------------------------------------------
tablist:
  header:
    - "&b&lVYZEX NETWORK"
  footer:
    - "&7Conectado como &b{player} &7| Ping: &b{ping}ms"

scoreboard:
  title: "&b&lVyzex &7[1.8.8]"
  lines:
    - "&7&m----------------------"
    - "&eUbicación: &f{claim}"
    - "{sotw}"
    - "{combat-tag}"
    - "&eFac: &b{faction}"
    - "&eDTR: {dtr}"
    - "&7&m----------------------"
```
*(Nota: Todos los mensajes y textos in-game se configuran en el archivo `lang.yml` que se genera automáticamente la primera vez que se inicia el plugin).*

---

## 🛠️ Compilación e Instalación

Para compilar el código fuente y obtener el `.jar` ejecutable:

```bash
git clone https://github.com/gallikidog/hcf-core.git
cd hcf-core
mvn clean package
```
El archivo JAR listo para usar se generará en la carpeta `target/hcf-core-1.0-SNAPSHOT.jar`. Lo puedes colocar en la carpeta `plugins/` de tu servidor Spigot/Paper 1.8.8.

---

<p align="center">
  Desarrollado con ❤️ para la comunidad de <b>Vyzex Network</b> por <b>Valen</b>.
</p>
