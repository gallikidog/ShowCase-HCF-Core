# ⚡ Vyzex Core (HCF & KitMap Monolithic Engine) ⚡

[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen.svg)](https://github.com/gallikidog/hcf-core)
[![Version](https://img.shields.io/badge/Version-1.3--SNAPSHOT-blue.svg)](https://github.com/gallikidog/hcf-core)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.8.8-orange.svg)](https://spigotmc.org)
[![Author](https://img.shields.io/badge/Author-Valen-purple.svg)](https://github.com/gallikidog)

**Vyzex Core** es una solución monolítica de alto rendimiento diseñada específicamente para servidores de **Minecraft HCF (Hardcore Factions)** y **KitMap** en la versión **1.8.8**. Construido desde cero con una arquitectura modular y optimizada, agrupa todas las funcionalidades necesarias para una network competitiva sin depender de decenas de plugins externos.

---

## 📋 Tabla de Contenidos
- [✨ Características Principales](#-características-principales)
- [🏰 Sistema de Facciones & Economía](#-sistema-de-facciones--economía)
- [🛡️ Clases PvP & Mecánicas de Combate](#️-clases-pvp--mecánicas-de-combate)
- [⏳ Timers, Deathban & Vidas](#-timers-deathban--vidas)
- [🏷️ Sistema Nativo de Nametags, Tablist & Scoreboard](#️-sistema-nativo-de-nametags-tablist--scoreboard)
- [👑 Eventos: KOTH & SOTW/EOTW](#-eventos-koth--sotweotw)
- [📦 Crates, Kits & Habilidades (Abilities)](#-crates-kits--habilidades-abilities)
- [🛠️ Mecánicas de Supervivencia (Combat Logger & Auto-Stairs)](#️-mecánicas-de-supervivencia-combat-logger--auto-stairs)
- [🌍 Gestión de Mundos & RoadGen](#-gestión-de-mundos--roadgen)
- [🔌 Integraciones y APIs](#-integraciones-y-apis)
- [📜 Guía Completa de Comandos & Permisos](#-guía-completa-de-comandos--permisos)
- [⚙️ Configuración (`config.yml`)](#️-configuración-configyml)
- [🛠️ Compilación e Instalación](#️-compilación-e-instalación)

---

## ✨ Características Principales

- **Arquitectura Monolítica**: Maneja Facciones, Economía, Clases PvP, KOTHs, Crates, Kits, Scoreboard, Tablist y Nametags en un solo núcleo. Olvídate de problemas de compatibilidad entre plugins.
- **Modo Dual (HCF / KitMap)**: Alterna entre un servidor Hardcore Factions (con Deathbans) y un KitMap (sin Deathbans) con solo cambiar una opción en la configuración.
- **Persistencia Híbrida**: Soporta **MongoDB** y **Redis** para escalabilidad en red (sincronización de perfiles, kits, etc.) con un sistema de fallback automático a archivos **YAML** locales (`factions.yml`, `profiles.yml`).
- **Rendimiento Extremo**: Operaciones costosas como generación de carreteras o guardado de bases de datos se realizan de manera asíncrona para mantener los TPS a 20.0.

---

## 🏰 Sistema de Facciones & Economía

Un sistema de facciones robusto y diseñado para la competitividad:
- **Roles Avanzados**: Líder, Co-Líder, Capitán, Miembro y **Recluta** (con permisos limitados para evitar robos o "insiding").
- **DTR (Death Till Raidable)**: Cálculo dinámico de DTR. Si el DTR cae a `<= 0`, la facción se vuelve *Raidable* y sus cofres y bloques pueden ser rotos por enemigos.
- **Regeneración de DTR**: Cuando una facción no está *congelada* (freeze por muerte), su DTR se regenera asíncronamente (ej. 0.1 por minuto).
- **Claiming System**: Selección de reclamos mediante una **Claiming Wand** (con pilares visuales holográficos mediante paquetes que no alteran el mundo) o integración nativa con FAWE/WorldEdit (`/f claim`).
- **Chat de Facciones**: Canales dedicados (`/f c p` Capitanes, `/f c a` Alianza, `/f c f` Facción) o uso de prefijos rápidos (`!` para facción, `@` para aliados).
- **Focus System**: `/f focus <nombre>` cambia el nametag de la facción enemiga a rojo para facilitar la coordinación en teamfights.
- **Facciones del Sistema**: Zonas protegidas (`Spawn`, `Warzone`, `Roads`) administrables vía GUI interactiva (`/f adminfactions`).
- **Economía Integrada**: Sistema de balances (`/balance`, `/pay`, `/economy`) con soporte para tiendas virtuales en GUI (`/shop`).

---

## 🛡️ Clases PvP & Mecánicas de Combate

Vyzex Core implementa un sistema avanzado de clases PvP basadas en la armadura equipada, con mecánicas idénticas a las grandes networks:

- **Bard (Armadura de Oro)**:
  - *Pasiva*: Otorga efectos permanentes (Regeneración, Resistencia, etc.) y regenera energía gradualmente hasta 100.
  - *Activa*: Consume energía al usar ítems (Azúcar para Velocidad, Hierro para Resistencia, Pluma para Salto, Crema de Magma para Fuerza) brindando buffs en área (20 bloques) a su facción.
- **Archer (Armadura de Cuero)**:
  - *Marca de Arquero*: Impactar a un enemigo con una flecha lo "marca" por 5 segundos, aumentando el daño que recibe en un 25%.
- **Rogue (Armadura de Malla)**:
  - *Backstab*: Apuñalar a un jugador por la espalda con una Espada de Oro inflige un daño masivo (daño verdadero), consumiendo el arma y aplicando un cooldown de 15s.

**Mecánicas Avanzadas de Enderpearls**:
- **Traspaso de Fence Gates**: Atraviesan puertas de valla abiertas sin buguearse, continuando su trayectoria.
- **Tripwires**: Colisionan instantáneamente con hilos trampa (`TRIPWIRE`), teletransportando al jugador al hilo sin atravesarlo.
- **Bloqueo**: Bloqueadas durante el Combat Tag y dentro de Safezones.

---

## ⏳ Timers, Deathban & Vidas

- **Combat Tag (NPC Logger)**: Al entrar en combate, se bloquean comandos (excepto whitelist) y Enderpearls. Si un jugador se desconecta, aparece un **Combat Logger NPC (Aldeano)** con su vida e inventario durante 30 segundos (configurable). Si el NPC muere, el jugador pierde su inventario, recibe DTR penalty y Deathban. Si el NPC sobrevive, desaparece y el jugador se reconecta sin penalizaciones.
- **Limpieza de Combat Tag al Morir**: Al morir, el Combat Tag se elimina instantáneamente, permitiendo reaparecer en el Spawn sin restricciones de combate. El atacante mantiene su temporizador activo.
- **Bloqueo de Enderpearls a Safezone**: Los jugadores con Combat Tag no pueden lanzar enderpearls hacia el interior de una Safezone. La perla se cancela y se reembolsa automáticamente, reseteando el cooldown.
- **PvP Timer**: Protección inicial de 30 minutos para nuevos jugadores (`/pvp enable` para desactivar).
- **Teletransportes**: Timer para `/spawn`, `/f hq`, `/f stuck` y `/logout` que se cancela al recibir daño o moverse.
- **Cooldowns de Ítems**: Golden Apples, Crapples y Enderpearls.
- **Deathban**: Al morir en modo HCF, el jugador es baneado temporalmente. Multiplicadores por rango VIP (configurables en permisos).
- **Sistema de Vidas**: Jugadores pueden recolectar vidas, enviarlas (`/lives send`) o revivir a compañeros caídos (`/revive`).
- **Persistencia en Tiempo Real**: Kills, muertes, balance, vidas y Deathbans se guardan inmediatamente en MongoDB, Redis y archivos YAML tras cada evento, evitando pérdidas por reinicios o crasheos del servidor.

---

## 🏷️ Sistema Nativo de Nametags, Tablist & Scoreboard

Motor ultra-optimizado y sin parpadeos (Flicker-free):

- **Nametags por Relación**:
  - 🟩 **Compañeros** (`Teammate`)
  - 🟪 **Aliados** (`Ally`)
  - 🟨 **Enemigos** (`Enemy`)
  - 🟥 **Focus** (`Focused` vía `/f focus`)
- **Renderizado Adaptativo de Nametags**:
  - **Apollo**: Soporte para Lunar Client moderno (nametags multilínea).
  - **LunarClient-API**: Soporte para LC Legacy.
  - **Vanilla 1.8**: Fallback a Scoreboard Teams sin bugs.
- **Scoreboard Dinámico**: Panel lateral 100% configurable, se ocultan automáticamente las líneas de los timers que no están activos para ahorrar espacio en pantalla.
- **Tablist Personalizada**: Headers y footers totalmente configurables desde el `config.yml`.
- **Vanish / Invisibilidad**: Compatible con AquaCore y pociones de invisibilidad; oculta completamente los nametags.

---

## 👑 Eventos: KOTH & SOTW/EOTW

- **KOTH (King of the Hill)**: Captura de zonas con mecánicas de *Knockback* (los jugadores son empujados si alguien de otra facción entra al cap). Asistente de creación en 2 fases (`/koth create`), loot configurable por GUI y recompensas automáticas al banco de la facción y al inventario del ganador.
- **SOTW (Start of the World)**: Temporizador global donde el PvP está desactivado. Jugadores pueden usar `/sotw enable` para entrar al combate temprano.
- **EOTW (End of the World)**: Modo apocalíptico donde todas las facciones se vuelven *Raidable* (DTR congelado) y el Deathban es permanente.

---

## 📦 Crates, Kits & Habilidades (Abilities)

- **Sistema de Kits Avanzado (`/kitsadmin`)**: Editor de kits 100% en GUI. Guarda inventarios, armaduras (slots precisos) y encantamientos directamente en MongoDB. Los jugadores los reclaman con `/kits`.
- **Crates NMS (`/crates`)**: Cajas de recompensas con **hologramas flotantes** generados vía paquetes NMS (`PacketPlayOutSpawnEntityLiving`). Inmunes a problemas de recarga de chunks. Soporta eventos `/keyall`.
- **Habilidades Únicas (Abilities)**:
  - *Switcher Ball*: Cambia de posición con el enemigo.
  - *Pocket Bard*: Da buffs de área temporales.
  - *Anti-Ability Ball*: Inhibe el uso de habilidades del oponente.
- **Efectos de Armadura (`/armoreffect`)**: Aplica pociones permanentes (sin parpadeos) a piezas de armadura custom.
- **Tim The Enchanter (`/enchant`)**: Permite colocar niveles inseguros de encantamientos (ej: Sharpness 10) saltándose las restricciones de Vanilla.

---

## 🛠️ Mecánicas de Supervivencia (Combat Logger & Auto-Stairs)

- **Auto-Stairs (Limpiador de Cobblestone)**: Para evitar la creación de "monstruos de piedra", cuando el agua y la lava colisionan, se genera automáticamente una **Escalera de Cobblestone** en su lugar, permitiendo construir defensas transitables.
- **Prevención de Glitches**: Bloqueo de perlas a través de bloques sólidos o puertas cerradas, mitigando el uso de clientes modificados (hacks) para atravesar bases.

---

## 🌍 Gestión de Mundos & RoadGen

- **Límites de Mundo (Borders)**: Bordes de cristal configurables con rebote y mensajes (`/setborder`).
- **Sistema de End**:
  - Reclamo automático `WARZONE END`.
  - Sistema de **End Exit**: Salida al tocar agua o portal, teletransportando a `/setendexit` (ideal para atrapar jugadores en el spawn del End).
- **RoadGen 3D (`/roadgen`)**: Generador de carreteras asíncrono. Crea vías perfectas de miles de bloques a un ritmo de 1000 bloques por tick, sin bajar los TPS del servidor.

---

## 🔌 Integraciones y APIs

El core está diseñado para integrarse fluidamente con el ecosistema actual de servidores:
- **AquaCore / Rank Cores**: Soporte nativo para staff-mode, vanish y rangos.
- **Lunar Client / Apollo**: Waypoints automáticos para HQ de facción, focus de jugadores y nametags nativos del cliente.
- **PlaceholderAPI**: Decenas de variables exportadas (`%hcf_faction%`, `%hcf_dtr%`, `%hcf_lives%`, etc.) para usar en otros plugins (ej: Tablist externo).
- **MongoDB & Redis**: Preparado para sincronización en redes (BungeeCord / Velocity).

---

## 📜 Guía Completa de Comandos & Permisos

### 👥 Comandos de Jugador (Sin permisos especiales)
| Comando | Alias | Descripción |
| :--- | :--- | :--- |
| `/f help` | - | Muestra la ayuda de facciones. |
| `/f create <nombre>` | `/t`, `/team` | Crea una nueva facción. |
| `/f join <nombre>` | - | Se une a una facción con invitación. |
| `/f leave` | - | Abandona tu facción actual. |
| `/f show [jugador\|facción]`| `/f info`, `/f i` | Muestra estadísticas (DTR, Kills, Balance, Miembros). |
| `/f map` | - | Muestra visualmente los límites de claims cercanos. |
| `/f chat [p\|f\|a\|public]` | `/f c` | Cambia el canal de chat. |
| `/f focus <jugador\|facción>`| - | Enfoca a un objetivo (Nametag Rojo para todos tus aliados). |
| `/f unfocus` | - | Remueve el objetivo de focus. |
| `/f sethq` / `/f hq` | `/f sethome`, `/f home` | Establece y viaja a la base de la facción (Capitán+). |
| `/f claim` / `/f unclaim` | - | Obtén la varita de reclamo o borra tu reclamo (Capitán+). |
| `/f invite <jugador>` | - | Invita a un jugador (Capitán+). |
| `/f kick <jugador>` | - | Expulsa a un miembro (Capitán+). |
| `/f promote <jugador>` | - | Promueve a un miembro (Líder). |
| `/f demote <jugador>` | - | Degrada a un miembro (Líder). |
| `/f leader <jugador>` | - | Traspasa el liderazgo (Líder). |
| `/f deposit <cant>` | - | Deposita dinero al banco de la facción. |
| `/f withdraw <cant>` | - | Retira dinero del banco (Co-Líder+). |
| `/f ally <fac>` / `/f unally`| - | Gestiona alianzas (Co-Líder+). |
| `/pvp enable` | - | Desactiva tu PvP Timer (Pierdes protección). |
| `/pvp time` | - | Muestra tu tiempo restante. |
| `/lives` | - | Muestra tus vidas disponibles. |
| `/lives send <jugador> <cant>`| - | Regala tus vidas a otro jugador. |
| `/revive <jugador>` | - | Consume 1 de tus vidas para revivir a un amigo deathbaneado. |
| `/spawn` | - | Teletransporte al Spawn (Cooldown cancelable por daño). |
| `/f stuck` | - | Teletransporte a una zona segura cuando estás atrapado (Configurable). |
| `/logout` | - | Desconexión segura (espera el timer sin moverse ni recibir daño). |
| `/balance [jugador]` | `/bal`, `/eco` | Revisa tu dinero. |
| `/kits` | `/kit` | Abre el menú GUI de Kits. |
| `/shop` | `/tienda` | Abre la tienda virtual GUI. |

### 🛡️ Comandos de Administración (`hcf.admin`)
| Comando | Descripción | Permiso Adicional |
| :--- | :--- | :--- |
| `/hcf reload` | Recarga las configuraciones (`config.yml`, `lang.yml`). | `hcf.admin` |
| `/f adminfactions` | GUI interactiva para crear/editar facciones de Sistema. | `hcf.admin` |
| `/f setdtr <fac> <valor>` | Modifica el DTR de una facción (útil para eventos). | `hcf.admin` |
| `/f setbalance <fac> <valor>`| Modifica el balance del banco de una facción. | `hcf.admin` |
| `/f forcejoin <fac>` | Fuerza tu entrada a una facción sin invitación. | `hcf.admin` |
| `/f forceleader <fac>` | Toma el liderazgo forzado de una facción. | `hcf.admin` |
| `/f forcedisband <fac>` | Elimina una facción del servidor por la fuerza. | `hcf.admin` |
| `/sotw start <tiempo>` | Inicia el evento SOTW (Start Of The World). | `hcf.admin` |
| `/sotw end` | Finaliza el evento SOTW. | `hcf.admin` |
| `/eotw start` / `/eotw end` | Inicia/Finaliza el EOTW (Raidable y Ban permanente). | `hcf.admin` |
| `/timer <add\|remove> <j> <t>`| Añade o quita timers (Combat Tag, Enderpearl, etc). | `hcf.admin` |
| `/lives <add\|set> <j> <cant>`| Otorga o setea vidas mágicamente. | `hcf.admin` |
| `/revive <jugador>` | Revive sin consumir vidas como administrador. | `hcf.admin` |
| `/economy <set\|give\|take>` | Control total sobre el dinero de los jugadores. | `hcf.admin` |
| `/kitsadmin` | Entorno GUI de Creación y Edición de Kits (Guarda inventario). | `hcf.admin` |
| `/crates` | Gestión de cajas (Crear, Editar Loot, Setplace Hologramas). | `hcf.admin` |
| `/keyall <caja> <cant>` | Reparte llaves a todos los online. | `hcf.admin` |
| `/ability give <j> <t> <c>` | Da ítems de habilidades custom. | `hcf.admin` |
| `/armoreffect add <eff> <lvl>`| Añade efecto permanente al ítem en mano. | `hcf.admin` |
| `/koth create <nombre>` | Crea un KOTH (Setup en 2 pasos). | `hcf.admin.koth` |
| `/koth setcapzone <nombre>` | Define la zona de captura. | `hcf.admin.koth` |
| `/koth loot <nombre>` | Edita el loot del KOTH por GUI. | `hcf.admin.koth` |
| `/koth start\|stop <nombre>` | Controla un evento KOTH. | `hcf.admin.koth` |
| `/setborder <distancia>` | Ajusta el radio del mundo. | `hcf.admin` |
| `/setendexit` | Establece a dónde teletransporta el agua del End. | `hcf.admin` |
| `/roadgen <dir> <l><a...>` | Generador de carreteras 3D. | `hcf.admin` |
| `/enchant <ench> <lvl\|max>` | Encanta ignorando límites Vanilla (TimTheEnchanter). | `hcf.command.enchant` |

### 🔑 Matriz de Permisos (Bypass & VIPs)
| Nodo de Permiso | Función |
| :--- | :--- |
| `hcf.admin` | Otorga todos los comandos de administración. |
| `hcf.admin.bypass` | Permite construir/destruir en zonas protegidas (Spawn, Claims de otras facciones) y atacar en SOTW. |
| `hcf.deathban.bypass` | Evita que el jugador sea baneado al morir (Útil para Admins o YouTubers especiales). |
| `hcf.deathban.media` | Reduce el tiempo de muerte a la configuración de MEDIA. |
| `hcf.deathban.mvp` | Reduce el tiempo de muerte a la configuración de MVP. |
| `hcf.deathban.vip` | Reduce el tiempo de muerte a la configuración de VIP. |

---

## ⚙️ Configuración (`config.yml`)

El núcleo es altamente configurable y se ha diseñado pensando en escalabilidad. 
Todos los aspectos numéricos, opciones de base de datos, timers, y formatos visuales se controlan desde `config.yml`.

> **Nota importante:** Para modificar mensajes, prefijos, errores o notificaciones del chat, deberás editar el archivo `lang.yml`, el cual se genera automáticamente al iniciar el servidor por primera vez.

Aquí tienes un ejemplo de la estructura del `config.yml`:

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
    username: ""
    password: ""
    auth-source: "admin"
  redis:
    enabled: false
    host: "127.0.0.1"
    port: 6379
    password: ""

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
  stuck-teleport-seconds: 30 # Delay de /f stuck en segundos
  logout-teleport-seconds: 30 # Delay de /logout en segundos
  combat-logger-duration-seconds: 30 # Duración del NPC Combat Logger en segundos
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
      lore:
        - "&7Left Click Block: &bSet Corner 1"
        - "&7Right Click Block: &bSet Corner 2"
        - "&7Shift + Left Click Air: &bConfirm Claim"
        - "&7Shift + Right Click Air: &bCancel Selection"

# ---------------------------------------------------------
# Abilities / Custom Ability Items System
# ---------------------------------------------------------
abilities:
  switcher:
    name: "&b&lSwitcher Ball"
    material: "SNOWBALL"
    cooldown-seconds: 15
    lore:
      - "&7Lanza esta bola de nieve a un enemigo"
      - "&7para cambiar posiciones al impactar."
  pocket-bard:
    name: "&e&lPocket Bard"
    material: "GOLD_NUGGET"
    cooldown-seconds: 30
    lore:
      - "&7Otorga efectos de fuerza y resistencia"
      - "&7a los miembros cercanos de tu facción."
  anti-ability-ball:
    name: "&c&lAnti-Ability Ball"
    material: "EGG"
    cooldown-seconds: 45
    lore:
      - "&7Inhibe las habilidades de un jugador"
      - "&7durante 10 segundos al impactar."

# ---------------------------------------------------------
# Nametag Settings (Relation Colors & Placeholders)
# ---------------------------------------------------------
nametags:
  enabled: true
  format-with-faction: "&6[&2{faction} &a{dtr}&6] {relation_color}"
  format-without-faction: "{relation_color}"
  lunar:
    enabled: true
    debug: false
  lunar-lines:
    - "&6[&2{faction} {dtr}&6]"
    - "{relation_color}{player}"
  vanilla:
    prefix: "&6[&2{faction}&6] {relation_color}"
    suffix: " &6[{dtr}&6]"
  colors:
    teammate: "&a"
    ally: "&d"
    enemy: "&e"
    focused: "&c"
    dtr-positive: "&a"
    dtr-negative: "&c"

# ---------------------------------------------------------
# Tablist Settings
# ---------------------------------------------------------
tablist:
  header:
    - "&b&lVYZEX NETWORK"
    - "&7Servidor HCF / KitMap 1.8.8"
  footer:
    - "&7Conectado como &b{player} &7| Ping: &b{ping}ms"
    - "&emc.vyzex.cc &7| &estore.vyzex.cc"

# ---------------------------------------------------------
# Scoreboard & Placeholder Messaging Settings
# ---------------------------------------------------------
scoreboard:
  title: "&b&lVyzex &7[1.8.8]"
  lines:
    - "&7&m----------------------"
    - "&eUbicación: &f{claim}"
    - "{sotw}"
    - "{eotw}"
    - "{pvp-timer}"
    - "{combat-tag}"
    - "{apple}"
    - "{gapple}"
    - "{enderpearl}"
    - "{spawn-tag}"
    - "{koth}"
    - "&eFac: &b{faction}"
    - "&eDTR: {dtr}"
    - "&eBalance: &a${balance}"
    - "&eKills: &b{kills}"
    - "&7&m----------------------"
    - "&emc.vyzex.cc"
  timers:
    sotw: "&d&lSOTW: &f{sotw_time}"
    eotw: "&4&lEOTW: &cRaidable Mode"
    pvp-timer: "&a&lPvP Timer: &f{pvp_time}"
    combat-tag: "&c&lCombat Tag: &f{combat_time}"
    apple: "&e&lApple: &f{apple_time}"
    gapple: "&6&lGapple: &f{gapple_time}"
    enderpearl: "&3&lEnderpearl: &f{pearl_time}"
    spawn-tag: "&eSpawn: &c{spawn_time}s"
    koth: "&9&lKOTH &7({koth_name}): &f{koth_time}"
```

---

## 🛠️ Compilación e Instalación

Para compilar el código fuente y obtener el `.jar` ejecutable:

1. Asegúrate de tener **Git** y **Maven** instalados en tu máquina.
2. Abre una terminal y ejecuta:

```bash
git clone https://github.com/gallikidog/hcf-core.git
cd hcf-core
mvn clean package
```

3. El archivo final compilado lo encontrarás en `target/hcf-core-1.3-SNAPSHOT.jar`. 
4. Cópialo en la carpeta `plugins/` de tu servidor Spigot / Paper 1.8.8.
5. Inicia el servidor, modifica `config.yml` y `lang.yml` a tu gusto y utiliza `/hcf reload`.

---

## 📝 Changelog

### V1.3-SNAPSHOT
- **Combat Logger NPC Mejorado**: Los jugadores que se desconectan en combate ahora spawnean un Aldeano por 30 segundos (configurable). Si es asesinado, el jugador pierde su inventario, DTR y Deathban. Si sobrevive, el jugador se reconecta sin penalizaciones. Compatible con plugins anti-lag (bypass de CreatureSpawnEvent).
- **Bloqueo de Enderpearls a Safezone**: Los jugadores en combate ya no pueden lanzar enderpearls hacia adentro de una Safezone. La perla se cancela y se reembolsa automáticamente al inventario del jugador reseteando su cooldown.
- **Remoción de Combat Tag al Morir**: Al morir, el Combat Tag se elimina inmediatamente, permitiendo reaparecer en el Spawn sin restricciones.
- **Persistencia Completa en Tiempo Real**: Kills, muertes, balance, vidas, facción y Deathbans se guardan inmediatamente en MongoDB, Redis y YAML tras cada evento (muerte, transacción económica, desconexión). Flush síncrono al apagar el servidor.
- **Carga Síncrona de Perfiles**: La lectura de stats desde Redis/MongoDB se ejecuta en `AsyncPlayerPreLoginEvent` (no en `PlayerJoinEvent`), eliminando condiciones de carrera que reseteaban el balance o las estadísticas al conectarse.
- **Corrección de Config.yml**: Se eliminó la sección duplicada `timers:` y se unificaron todas las claves de configuración con compatibilidad retroactiva para alias antiguos.
- **Recarga de Configuración en Caliente**: `/hcf reload` ahora recarga correctamente `config.yml`, `lang.yml` y `classes.yml` en memoria.
- **Comandos `/f stuck` y `/logout`**: Integrados con la Scoreboard, compatibles con bloqueo en combate y timers configurables.

---

<p align="center">
  Desarrollado con ❤️ para la comunidad de <b>Vyzex Network</b> por <b>Valen</b>.
</p>


<p align="center">
  Desarrollado con ❤️ para la comunidad de <b>Vyzex Network</b> por <b>Valen</b>.
</p>
