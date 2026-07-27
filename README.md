# ⚡ Vyzex Core (HCF & KitMap Monolithic Engine) ⚡

[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen.svg)](https://github.com/gallikidog/hcf-core)
[![Version](https://img.shields.io/badge/Version-1.0--SNAPSHOT-blue.svg)](https://github.com/gallikidog/hcf-core)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.8.8-orange.svg)](https://spigotmc.org)
[![Author](https://img.shields.io/badge/Author-Valen-purple.svg)](https://github.com/gallikidog)

**Vyzex Core** es una solución monolítica de alto rendimiento para servidores de **Minecraft HCF (Hardcore Factions)** y **KitMap** en versión **1.8.8**. Diseñada desde cero con arquitectura modular, persitencia híbrida NoSQL (MongoDB/FlatFile), optimizaciones NMS de baja latencia y un sistema completo de eventos, habilidades y gestión de facciones.

---

## 📋 Tabla de Contenidos
- [✨ Características Principales](#-características-principales)
- [🎮 Modos de Juego (HCF vs KITMAP)](#-modos-de-juego-hcf-vs-kitmap)
- [⚔️ Sistema de Facciones](#️-sistema-de-facciones)
- [👑 Sistema de KOTH (King Of The Hill)](#-sistema-de-koth-king-of-the-hill)
- [📦 Sistema de Cajas (Crates) & Hologramas NMS](#-sistema-de-cajas-crates--hologramas-nms)
- [🌌 Sistema de Mundo End & WARZONE END](#-sistema-de-mundo-end--warzone-end)
- [🪄 Sistema de Encantamientos Avanzados (Tim The Enchanter)](#-sistema-de-encantamientos-avanzados-tim-the-enchanter)
- [💥 Habilidades Únicas & Efectos de Armadura](#-habilidades-únicas--efectos-de-armadura)
- [🛣️ Generador Asíncrono de Carreteras (RoadGen 3D)](#️-generador-asíncrono-de-carreteras-roadgen-3d)
- [📜 Guía Completa de Comandos & Permisos](#-guía-completa-de-comandos--permisos)
  - [👥 Comandos para Jugadores](#-comandos-para-jugadores)
  - [🛡️ Comandos para Staff / Admin](#️-comandos-para-staff--admin)
- [🔑 Matriz Completa de Permisos](#-matriz-completa-de-permisos)
- [⚙️ Explicación de la Configuración (`config.yml`)](#️-explicación-de-la-configuración-configyml)
- [🛠️ Compilación e Instalación](#️-compilación-e-instalación)

---

## ✨ Características Principales

- **Arquitectura Monolítica**: Todo en un solo JAR (Facciones, DTR, Scoreboard, Tablist, Crates, KOTH, Econ, Habilidades, Deathban, LunarClient Hook).
- **Hologramas 1.8 NMS mediante Paquetes**: Hologramas flotantes sobre las crates generados por paquetes del cliente (`PacketPlayOutSpawnEntityLiving` / `PacketPlayOutEntityDestroy`). Sincronización continua en carga de chunks y teletransportes sin desparición visual.
- **Persistencia Híbrida**: Soporta tanto **MongoDB** para escalabilidad de red como almacenamiento local **YAML** automático.
- **WorldEdit & FAWE Integration**: Selección nativa por WorldEdit / FastAsyncWorldEdit o Claiming Wand interactiva para definir zonas de KOTH y reclamos de facción.
- **Scoreboard & Tablist Dinámicos**: Display de estadísticas en tiempo real sin parpadeo (Flickerless Scoreboard) indicando DTR, bando, balance, kills e IP (`mc.vyzex.cc`).

---

## 🎮 Modos de Juego (HCF vs KITMAP)

Vyzex Core permite alternar todo el comportamiento del servidor mediante una sola opción en `config.yml`:

```yaml
core-mode: "HCF" # Opciones: "HCF" o "KITMAP"
```

- **Modo HCF**: Sistema de **Deathban** activo. Al morir, los jugadores son expulsados por un tiempo configurable basado en su rango (`VIP`, `MVP`, `Media`, etc.) o pueden ser revividos usando vidas (`/revive`).
- **Modo KITMAP**: El sistema de **Deathban** se **desactiva automáticamente**. Las muertes no expulsan a los jugadores ni consumen vidas. Los avisos de muerte cambian a broadcasts limpios de PvP (`[Kill] ...` o `[Death] ...`).

---

## ⚔️ Sistema de Facciones

Un motor completo de facciones diseñado para la competitividad HCF:

- **Reclamo de Terrenos (Claiming)**: Selección con **Claiming Wand** o **WorldEdit/FAWE**. Pilares holográficos de cristal y partículas al seleccionar esquinas.
- **Raidable & DTR**: Calculo dinámico de DTR (Deaths Until Raidable). Al caer a `<= 0.0 DTR`, la facción queda en estado **Raidable** permitiendo abrir sus cofres y destruir bloques.
- **Canales de Chat**:
  - `/f c f` (Chat de Facción)
  - `/f c a` (Chat de Alianza)
  - `/f c p` (Chat de Capitanes/Oficiales)
  - `/f c public` (Chat Público)
- **Facciones del Sistema**: `Spawn` (Safezone), `WARZONE END` (Warzone automática del End) y facciones personalizadas del sistema administrables vía GUI interactiva (`/f adminfactions`).

---

## 👑 Sistema de KOTH (King Of The Hill)

- **Asistente de Creación en 2 Fases**:
  1. Configuración de recompensa económica por chat.
  2. Apertura del menú GUI interactivo para colocar los ítems de premio del evento.
- **Captura & Premios**: Al capturar el KOTH, el dinero se deposita **directamente en el banco de la facción ganadora** y los ítems físicos se entregan al jugador victorioso (o caen al suelo si el inventario está lleno).
- **Subcomando de Eliminación**: `/koth delete <nombre>` borra limpiamente los eventos KOTH activos de la configuración.

---

## 📦 Sistema de Cajas (Crates) & Hologramas NMS

- **Cajas Personalizadas**: Recompensas configurables con probabilidad porcentual de caída.
- **Hologramas Inalterables por Chunks**: Implementación NMS de bajo nivel. Proximidad de 64 bloques con actualización constante al cargar chunks, teletransportarse o cambiar de mundo.
- **Evento Keyall**: Comando `/keyall <caja> <cantidad>` para repartir llaves a todos los jugadores conectados.

---

## 🌌 Sistema de Mundo End & WARZONE END

- **Warzone Automática**: El mapa del End se convierte automáticamente en la facción del sistema `WARZONE END`.
- **Protección & PvP**: Construir o destruir bloques en el End está bloqueado para los usuarios, pero el **PvP permanece 100% activo**.
- **Salida por Agua (`End Exit`)**: Entrar en contacto con agua (o portales de salida) en el End teletransporta limpia y suavemente al jugador a la ubicación fijada con `/setendexit` (evitando congelamientos del chat o pantalla de créditos).
- **Muerte en el Vacío**: Caer al vacío en el End ocasiona la muerte normal del jugador (activando el Deathban en HCF o muerte limpia en KitMap).

---

## 🪄 Sistema de Encantamientos Avanzados (Tim The Enchanter)

Integración total del clásico plugin **Tim The Enchanter**:

- **Niveles Custom e Inseguros**: Permite aplicar encantamientos sin respetar las restricciones vainilla de Minecraft (ej: Sharpness 10, Protection 10, Knockback 1000).
- **Encantamiento Masivo**: Comando `/enchant all [nivel]` aplica todos los encantamientos existentes de Minecraft al ítem en mano.
- **Encantamientos Naturales**: Comando `/enchant natural [nivel]` aplica solo los encantamientos aplicables al tipo de ítem.
- **Diccionario Completo de Alias**: Soporta nombres cortos como `sharp`, `prot`, `eff`, `unb`, `kb`, `fa`, `loot`, `fort`, `power`, `thorns`, etc.

---

## 💥 Habilidades Únicas & Efectos de Armadura

### Habilidades (Items de Cooldown)
1. **Switcher Ball**: Lanza una bola de nieve a un enemigo para intercambiar posiciones al impactar.
2. **Pocket Bard**: Pepita de oro que otorga **Fuerza II** y **Resistencia I** a los miembros cercanos de tu facción.
3. **Anti-Ability Ball**: Huevo que deshabilita el uso de habilidades de un enemigo durante 10 segundos.

### Efectos de Armadura (`/armoreffect`)
Asigna etiquetas NBT a piezas de armadura para otorgar efectos de poción permanentes mientras se lleven equipadas.

---

## 🛣️ Generador Asíncrono de Carreteras (RoadGen 3D)

Comando para administradores `/roadgen <N|S|E|W> <largo> <ancho> <bloque_base> <bloque_borde>` que crea carreteras 3D en la dirección especificada de forma asíncrona (1,000 bloques por tick), evitando cualquier caída de TPS en el servidor.

---

## 📜 Guía Completa de Comandos & Permisos

### 👥 Comandos para Jugadores

| Comando | Alias | Descripción | Permiso |
| :--- | :--- | :--- | :--- |
| `/hcf` | - | Muestra la información del perfil del jugador | *Ninguno (Todos)* |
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

## ⚙️ Explicación de la Configuración (`config.yml`)

El archivo `src/main/resources/config.yml` controla todo el comportamiento global del núcleo:

```yaml
# Modalidad del servidor: HCF o KITMAP
core-mode: "HCF"
server-name: "Vyzex"

# ---------------------------------------------------------
# Base de Datos (MongoDB y Redis)
# ---------------------------------------------------------
database:
  mongodb:
    enabled: false # Cambiar a true si se utiliza servidor MongoDB
    uri: "mongodb://localhost:27017"
    database: "hcf_core"
  redis:
    enabled: false

# ---------------------------------------------------------
# Configuración del Spawn y Teletransporte
# ---------------------------------------------------------
spawn:
  teleport-delay-seconds: 10 # Tiempo de espera para /spawn (se cancela al moverse)
  cooldown-seconds: 30       # Cooldown entre usos de /spawn

# ---------------------------------------------------------
# Configuración del Sistema de Facciones & DTR
# ---------------------------------------------------------
faction:
  max-members: 10              # Máximo de jugadores por facción
  max-allies: 1               # Máximo de alianzas permitidas
  dtr:
    base-per-player: 1.0      # DTR otorgado por cada jugador
    max-dtr: 5.5              # DTR máximo que puede alcanzar una facción
    solo-dtr: 1.10             # DTR máximo para facciones de 1 solo jugador
    death-penalty: 1.0        # DTR descontado por cada muerte de un miembro
    regen-per-minute: 0.1     # Velocidad de regeneración de DTR por minuto
    freeze-minutes-on-death: 30 # Minutos que se congela la regen de DTR al morir
  claiming:
    price-per-block: 5.0      # Precio en dinero por bloque al reclamar terreno
    buffer-from-other-claims: 5 # Distancia mínima de separación entre facciones
    min-claim-size: 5         # Tamaño mínimo del reclamo (5x5 bloques)

# ---------------------------------------------------------
# Habilidades (Custom Ability Items)
# ---------------------------------------------------------
abilities:
  switcher:
    cooldown-seconds: 15
  pocket-bard:
    cooldown-seconds: 30
  anti-ability-ball:
    cooldown-seconds: 45

# ---------------------------------------------------------
# Scoreboard y Mensajes del Sistema
# ---------------------------------------------------------
scoreboard:
  title: "&b&lVyzex &7[1.8.8]"

messages:
  prefix: "&b&lVyzex &8» &7"
  # Mensajes personalizables para facciones, SOTW y Deathban...
```

---

## 🛠️ Compilación e Instalación

### Requisitos
- **Java JDK 8** o superior.
- **Apache Maven 3.6+**.

### Pasos de Compilación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/gallikidog/hcf-core.git
   cd hcf-core
   ```
2. Compila el proyecto con Maven:
   ```bash
   mvn clean package
   ```
3. El archivo JAR compilado se generará en la carpeta `target/`:
   ```
   target/hcf-core-1.0-SNAPSHOT.jar
   ```
4. Coloca el archivo `.jar` en la carpeta `plugins/` de tu servidor Spigot/Paper 1.8.8 e inícialo.

---

<p center="align">
  Desarrollado con ❤️ para <b>Vyzex Network</b> por <b>Valen</b>.
</p>
