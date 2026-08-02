# ⚡ Vyzex Core (HCF & KitMap Monolithic Engine) ⚡

[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen.svg)](https://github.com/gallikidog/hcf-core)
[![Version](https://img.shields.io/badge/Version-1.0--SNAPSHOT-blue.svg)](https://github.com/gallikidog/hcf-core)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.8.8-orange.svg)](https://spigotmc.org)
[![Author](https://img.shields.io/badge/Author-Valen-purple.svg)](https://github.com/gallikidog)

**Vyzex Core** es una solución monolítica de alto rendimiento para servidores de **Minecraft HCF (Hardcore Factions)** y **KitMap** en versión **1.8.8**. Diseñada desde cero con arquitectura modular, persitencia híbrida NoSQL (MongoDB/FlatFile), optimizaciones NMS de baja latencia, sistema propio de Nametags por relaciones con soporte Apollo/Lunar/Vanilla, personalización 100% de Scoreboard, Tablist y Mensajes, y un sistema completo de eventos, habilidades y gestión de facciones.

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
  - [👥 Comandos para Jugadores](#-comandos-para-jugadores)
  - [🛡️ Comandos para Staff / Admin](#️-comandos-para-staff--admin)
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

### ⚙️ Configuración en `config.yml`
```yaml
nametags:
  enabled: true # Activa o desactiva el sistema nativo de nametags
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
```

> Para obtener nametags multilínea como servidores HCF modernos, instala Apollo en el servidor. Sin Apollo, vanilla 1.8 queda limitado al formato estable de una sola línea por Scoreboard Teams.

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
```yaml
tablist:
  header:
    - "&b&lVYZEX NETWORK"
    - "&7Servidor HCF / KitMap 1.8.8"
  footer:
    - "&7Conectado como &b{player} &7| Ping: &b{ping}ms"
    - "&emc.vyzex.cc &7| &estore.vyzex.cc"
```
**Placeholders disponibles en Tablist**: `{player}`, `{ping}`, `{online}`, `{max_online}`, `{faction}`, `{dtr}`, `{balance}`, `{kills}`, `{deaths}`, `{lives}`.

---

### 📌 Scoreboard Editable Línea por Línea
```yaml
scoreboard:
  title: "&b&lVyzex &7[1.8.8]"
  lines:
    - "&7&m----------------------"
    - "&eUbicación: &f{claim}"
    - "{sotw}"
    - "{eotw}"
    - "{pvp-timer}"
    - "{combat-tag}"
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
    spawn-tag: "&eSpawn: &c{spawn_time}s"
    koth: "&9&lKOTH &7({koth_name}): &f{koth_time}"
```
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

Vyzex Core incluye un sistema avanzado e interactivo de **Administración y Creación de Kits** con almacenamiento híbrido en **MongoDB** y respaldo en `config.yml`:

- **Flujo de Selección Interactivo**:
  1. Ejecuta `/kitsadmin` para abrir el menú GUI interactivo con los kits del servidor (*Diamond*, *Bard*, *Archer*, *Rogue*, *Miner*).
  2. Haz clic en el kit que deseas editar. La interfaz se cerrará y recibirás las instrucciones en el chat:
     `Equipa tu inventario con las cosas que quieres guardar para este kit y escribe /kitsadmin save`
  3. Equipas tu personaje con la armadura deseada (Casco, Pechera, Pantalones y Botas) y organizas tus ítems/armas/pociones en la barra e inventario.
  4. Ejecutas `/kitsadmin save` para confirmar y guardar el kit.
- **Serialización Total de ítems**: Guarda materiales, cantidades, durabilidad, nombres personalizados, lore y todos los niveles de encantamientos.
- **Persistencia NoSQL (MongoDB)**: Los kits se guardan en la colección `kits` de la base de datos MongoDB. Si MongoDB no está habilitado, usa `config.yml` automáticamente como fallback.
- **Entrega de Kits (`/kits <nombre>`)**: Carga los kits personalizados desde MongoDB/YAML equipando directamente la armadura en las ranuras correspondientes y poblando el inventario.

---

## 🔮 Mecánicas Avanzadas de Ender Pearls (Fence Gates & Hilos)

1. **Puertas de Valla ABIERTAS (Fence Gate Pass-through)**:
   - Si una puerta de valla (*Fence Gate* de cualquier madera) está **ABIERTA**, las Ender Pearls traspasan la valla en mid-air y **continúan volando naturalmente por el aire en su parábola original** hacia su objetivo lejano.
   - A corta distancia (incluso al lanzar agachado / *shifteando* pegado a la valla), el teletransporte se realiza de forma limpia y directa 1.5 bloques del otro lado de la valla sin trabarse ni generar bucles de animación.
   - Si la puerta de valla está **CERRADA**, la Ender Pearl colisiona de forma normal sin atravesarla.
2. **Colisión en Hilos de Trampa (`TRIPWIRE` / `STRING`)**:
   - Las Ender Pearls **colisionan inmediatamente al hacer contacto** con un hilo de trampa o gancho de trampa (`Material.TRIPWIRE` / `TRIPWIRE_HOOK`).
   - Teletransporta al jugador al bloque exacto del hilo con sonido de Enderman (`ENDERMAN_TELEPORT`), partículas y daño normal sin atravesarlo.
3. **Restricción en Safezones & Cooldown**:
   - Bloqueo total del lanzamiento de Ender Pearls dentro de reclamaciones Safezone. Cooldown configurable desde `config.yml` (`timers.enderpearl-cooldown-seconds`).

---

## 💥 Habilidades Únicas & Efectos de Armadura

1. **Switcher Ball**: Lanza una bola de nieve a un enemigo para cambiar posiciones.
2. **Pocket Bard**: Pepita de oro que otorga Fuerza II y Resistencia I a tu facción.
3. **Anti-Ability Ball**: Huevo que inhibe las habilidades del enemigo durante 10 segundos.
4. **Armor Effects (`/armoreffect <efecto> [nivel]`)**:
   - Aplica efectos de poción permanentes con **duración infinita (`Integer.MAX_VALUE`)** al equipar piezas de armadura.
   - **Sin Parpadeos**: Al no re-enviar paquetes cada segundo, se eliminó el bug de refresco de milisegundos donde el efecto desaparecía en el cliente.
   - Nivel asignable: **Speed II** y **Strength II** asignados por defecto en HCF.
   - Remoción automática e instantánea al desequipar la pieza de armadura.

---

## 🛡️ Clases PvP (Bard, Archer, Rogue)

Vyzex Core implementa un sistema avanzado de clases PvP basadas en armaduras con mecánicas dinámicas:

1. **Bard (Armadura de Oro)**:
   - **Pasiva**: Regenera energía pasivamente a lo largo del tiempo.
   - **Activa**: Permite usar ítems específicos (Azúcar para Velocidad, Hierro para Resistencia, Pluma para Salto) consumiendo energía para brindar beneficios de área (20 bloques) a los miembros de la facción.
2. **Archer (Armadura de Cuero)**:
   - **Marca de Arquero**: Impactar a un enemigo con una flecha lo marca durante 5 segundos, aumentando todo el daño que recibe en un 25%.
3. **Rogue (Armadura de Malla)**:
   - **Backstab**: Apuñalar a un jugador por la espalda con una Espada de Oro inflige un daño crítico masivo (daño verdadero), consumiendo el arma con un tiempo de reutilización de 15 segundos.

---

## 🛠️ Mecánicas de Supervivencia (Combat Logger & Auto-Stairs)

1. **Combat Logger NPC**:
   - Al desconectarse en medio de un combate (*Combat Tag* activo), aparecerá un Aldeano estático (sin IA) portando el nombre del jugador en color rojo.
   - Si el NPC es asesinado, soltará todo el inventario y armadura del jugador original, el cual aparecerá muerto al reconectarse.
   - El NPC desaparecerá y el jugador se salvará si sobrevive los 30 segundos en el mundo.
2. **Auto-Stairs (Limpiador de Cobblestone)**:
   - Para evitar la creación intencional o accidental de "monstruos de piedra", cuando la lava y el agua entran en contacto en este servidor, se generan automáticamente **Escaleras de Cobblestone** en su lugar.
   - Esto permite construir defensas en las facciones que son transitables y mucho menos molestas.

---

## 🛣️ Generador Asíncrono de Carreteras (RoadGen 3D)

`/roadgen <N|S|E|W> <largo> <ancho> <bloque_base> <bloque_borde>` genera carreteras 3D de forma asíncrona (1,000 bloques por tick) sin caídas de TPS.

---

## 📜 Guía Completa de Comandos & Permisos

### 👥 Comandos para Jugadores

| Comando | Alias | Descripción | Permiso |
| :--- | :--- | :--- | :--- |
| `/f focus <facción\|jugador>`| - | Enfoca a una facción o jugador (Nametag rojo claro) | *Ninguno (Todos)* |
| `/f unfocus` | - | Remueve el focus actual de la facción | *Ninguno (Todos)* |
| `/f create <nombre>` | `/t`, `/team` | Crea una nueva facción | *Ninguno (Todos)* |
| `/f disband` | - | Disuelve la facción (Solo Líder) | *Ninguno (Todos)* |
| `/f show [nombre]` | `/f info` | Muestra la información de una facción | *Ninguno (Todos)* |
| `/f join <facción>` | - | Se une a una facción con invitación | *Ninguno (Todos)* |
| `/f invite <jugador>` | - | Invita a un jugador a la facción (Capitán+) | *Ninguno (Todos)* |
| `/f kick <jugador>` | - | Expulsa a un miembro de la facción (Capitán+) | *Ninguno (Todos)* |
| `/f leave` | - | Abandona tu facción actual | *Ninguno (Todos)* |
| `/f sethq` | `/f sethome` | Establece el HQ de la facción en tu posición (Capitán+) | *Ninguno (Todos)* |
| `/f hq` | `/f home` | Teletransporta al HQ de la facción | *Ninguno (Todos)* |
| `/f deposit <cantidad>` | - | Deposita dinero en el banco de la facción | *Ninguno (Todos)* |
| `/f withdraw <cantidad>`| - | Retira dinero del banco de la facción (Co-Líder+) | *Ninguno (Todos)* |
| `/f claim` | - | Entrega la Claiming Wand para reclamar terreno (Capitán+) | *Ninguno (Todos)* |
| `/f unclaim` | - | Elimina el terreno reclamado de la facción (Co-Líder+) | *Ninguno (Todos)* |
| `/f ally <facción>` | - | Envía/Acepta solicitud de alianza (Co-Líder+) | *Ninguno (Todos)* |
| `/f unally <facción>` | - | Rompe una alianza existente (Co-Líder+) | *Ninguno (Todos)* |
| `/f map` | - | Muestra el mapa de reclamos en el chat | *Ninguno (Todos)* |
| `/f chat [p\|f\|a\|public]`| `/f c` | Cambia el canal de chat de la facción | *Ninguno (Todos)* |
| `/f promote <jugador>` | - | Promueve a un miembro de rango (Solo Líder) | *Ninguno (Todos)* |
| `/f demote <jugador>` | - | Degrada a un miembro de rango (Solo Líder) | *Ninguno (Todos)* |
| `/f leader <jugador>` | - | Transfiere el liderazgo de la facción (Solo Líder) | *Ninguno (Todos)* |
| `/sotw enable` | - | Desactiva tu inmunidad personal del evento SOTW | *Ninguno (Todos)* |
| `/pvp enable` | - | Desactiva tu protección personal de PvP Timer | *Ninguno (Todos)* |
| `/pvp time` | - | Muestra el tiempo restante de tu PvP Timer | *Ninguno (Todos)* |
| `/lives` | - | Muestra tus vidas disponibles y comandos de envío | *Ninguno (Todos)* |
| `/lives send <jugador> <cantidad>` | - | Envía vidas a otro jugador | *Ninguno (Todos)* |
| `/revive <jugador>` | - | Revive a un jugador usando 1 vida de tu saldo | *Ninguno (Todos)* |
| `/kits` | `/kit` | Muestra y equipa kits disponibles | *Ninguno (Todos)* |
| `/shop` | `/tienda` | Abre el menú de la Tienda Virtual en GUI | *Ninguno (Todos)* |
| `/crates list` | `/cajas` | Muestra la lista de cajas disponibles | *Ninguno (Todos)* |
| `/balance [jugador]` | `/bal`, `/eco` | Consulta tu saldo o el de otro jugador | *Ninguno (Todos)* |
| `/spawn` | - | Inicia el teletransporte al Spawn (10s de espera) | *Ninguno (Todos)* |

---

### 🛡️ Comandos para Staff / Admin

| Comando | Alias | Descripción | Permiso Requerido |
| :--- | :--- | :--- | :--- |
| `/hcf reload` | - | Recarga los archivos de configuración (`config.yml`) | `hcf.admin` |
| `/f admin` | `/f adminfactions` | Abre el menú GUI de gestión de facciones del sistema | `hcf.admin` |
| `/f setdtr <facción> <valor>` | - | Modifica el DTR de cualquier facción | `hcf.admin` |
| `/f setbalance <facción> <valor>` | - | Modifica el dinero de la facción | `hcf.admin` |
| `/f forcejoin <facción>` | - | Fuerza tu ingreso a cualquier facción | `hcf.admin` |
| `/f forceleader <facción>` | - | Te convierte forzadamente en Líder de una facción | `hcf.admin` |
| `/f forcedisband <facción>`| - | Fuerza la disolución de cualquier facción | `hcf.admin` |
| `/sotw start <tiempo>` | - | Inicia el evento SOTW con la duración especificada | `hcf.admin` |
| `/sotw end` | - | Finaliza el evento SOTW inmediatamente | `hcf.admin` |
| `/eotw start` | - | Inicia el evento EOTW | `hcf.admin` |
| `/eotw end` | - | Finaliza el evento EOTW | `hcf.admin` |
| `/keyall <caja> <cantidad>` | - | Entrega llaves de caja a todos los jugadores online | `hcf.admin` |
| `/lives add <jugador> <cantidad>` | - | Otorga vidas a un jugador | `hcf.admin` |
| `/lives set <jugador> <cantidad>` | - | Establece el saldo de vidas de un jugador | `hcf.admin` |
| `/revive <jugador>` | - | Revive a un jugador sin consumir vidas propias | `hcf.admin` |
| `/kitsadmin` | - | Abre el editor GUI interactivo de Kits | `hcf.admin` |
| `/crate create <nombre>` | `/crates` | Crea una nueva caja | `hcf.admin` |
| `/crate edit <nombre>` | - | Edita los premios y probabilidades de la caja en GUI | `hcf.admin` |
| `/crate setplace <nombre>` | - | Coloca la caja física y su holograma NMS | `hcf.admin` |
| `/crate giveto <jugador> <caja> <cant>` | - | Otorga llaves a un jugador específico | `hcf.admin` |
| `/crate keyall <caja> <cant>` | - | Realiza un evento keyall de la caja | `hcf.admin` |
| `/crate delete <nombre>` | - | Elimina una caja y remueve su holograma | `hcf.admin` |
| `/ability give <jugador> <tipo> <cant>` | `/abilities` | Entrega un ítem de habilidad a un jugador | `hcf.admin` |
| `/ability list` | - | Muestra la lista de habilidades registradas | `hcf.admin` |
| `/armoreffect add <efecto> <amplificador>`| - | Aplica una etiqueta de efecto a la armadura en mano | `hcf.admin` |
| `/armoreffect list` | - | Lista los efectos de armadura disponibles | `hcf.admin` |
| `/koth create <nombre>` | - | Inicia el asistente de creación de KOTH (2 fases) | `hcf.admin.koth` |
| `/koth loot <nombre>` | - | Abre el menú GUI para ver/editar premios del KOTH | `hcf.admin.koth` |
| `/koth setcapzone <nombre>` | - | Define la zona de captura (WorldEdit o Wand) | `hcf.admin.koth` |
| `/koth start <nombre> [tiempo]`| - | Inicia un evento KOTH | `hcf.admin.koth` |
| `/koth stop <nombre>` | - | Detiene un evento KOTH activo | `hcf.admin.koth` |
| `/koth delete <nombre>` | - | Elimina un evento KOTH de la configuración | `hcf.admin.koth` |
| `/economy set <jugador> <monto>`| - | Establece el saldo económico de un jugador | `hcf.admin` |
| `/economy give <jugador> <monto>`| - | Otorga dinero al saldo de un jugador | `hcf.admin` |
| `/economy take <jugador> <monto>`| - | Descuenta dinero del saldo de un jugador | `hcf.admin` |
| `/setborder <distancia>` | - | Establece el límite del borde del mundo | `hcf.admin` |
| `/setendexit` | - | Define el punto de salida del End (`End Exit`) | `hcf.admin` |
| `/roadgen <dir> <largo> <ancho> <b1> <b2>` | - | Genera carreteras 3D de forma asíncrona | `hcf.admin` |
| `/enchant <encantamiento> <lvl\|max>` | `/ench`, `/tim` | Encanta el ítem en mano a nivel custom/max | `hcf.command.enchant` |
| `/enchant all [nivel]` | - | Aplica TODOS los encantamientos al ítem | `hcf.command.enchant` |
| `/enchant natural [nivel]` | - | Aplica encantamientos naturales al ítem | `hcf.command.enchant` |

---

## 🔑 Matriz Completa de Permisos

| Nodo de Permiso | Descripción |
| :--- | :--- |
| `hcf.admin` | Permiso de administración general (Reload, Staff Bypass, Facciones Admin, Economía, Crates, Abilities, RoadGen, Borders, Lives Admin). |
| `hcf.admin.koth` | Permiso exclusivo para la administración y creación de eventos KOTH. |
| `hcf.admin.bypass` / `hcf.admin.build` | Permite construir y destruir en zonas protegidas (Spawn, Safezones, Facciones enemigas). |
| `hcf.command.enchant` / `enchanter.enchant` | Permite utilizar el sistema de encantamientos avanzados Tim The Enchanter (`/enchant`). |
| `hcf.deathban.bypass` | Exime al jugador de ser sancionado con Deathban al morir en modo HCF. |
| `hcf.deathban.media` | Reduce el tiempo de Deathban a 15 minutos (Rango Media). |
| `hcf.deathban.mvp` | Reduce el tiempo de Deathban a 30 minutos (Rango MVP). |
| `hcf.deathban.vip` | Reduce el tiempo de Deathban a 45 minutos (Rango VIP). |

---

## ⚙️ Estructura del `config.yml`

```yaml
core-mode: "HCF"
server-name: "Vyzex"

database:
  mongodb:
    enabled: false
    uri: "mongodb://localhost:27017"
    database: "hcf_core"

spawn:
  teleport-delay-seconds: 10
  cooldown-seconds: 30

timers:
  pvp-timer-seconds: 1800 # Duración del PvP Timer en segundos (30 min)
  combat-tag-seconds: 30  # Duración del Combat Tag en segundos
  stuck-teleport-seconds: 30
  logout-teleport-seconds: 30
  apple-cooldown-seconds: 10
  gapple-cooldown-seconds: 3600
  enderpearl-cooldown-seconds: 15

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

tablist:
  header:
    - "&b&lVYZEX NETWORK"
    - "&7Servidor HCF / KitMap 1.8.8"
  footer:
    - "&7Conectado como &b{player} &7| Ping: &b{ping}ms"
    - "&emc.vyzex.cc &7| &estore.vyzex.cc"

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

messages:
  prefix: "&b&lVyzex &8» &7"
  border-reached: "&cHas alcanzado el límite del mundo ({max} bloques)."
  # Todos los mensajes del núcleo son 100% editables aquí...
```

---

## 🛠️ Compilación e Instalación

```bash
git clone https://github.com/gallikidog/hcf-core.git
cd hcf-core
mvn clean package
```
El archivo JAR compilado se generará en `target/hcf-core-1.0-SNAPSHOT.jar`.

---

<p center="align">
  Desarrollado con ❤️ para <b>Vyzex Network</b> por <b>Valen</b>.
</p>
