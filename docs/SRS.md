# 📄 Especificación de Requerimientos de Software (SRS)

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | Salvando las Costas de Veracruz |
| **Versión** | `1.0` |
| **Fecha** | Noviembre 2026 |
| **Autores** | Mario Adrian Magallon Barajas, Justo Raul Almeida Ruiz |

---

## 1. Introducción

### 1.1 Propósito
Definir los requerimientos técnicos y funcionales para el desarrollo de **Salvando las Costas de Veracruz**, un videojuego educativo enfocado en generar conciencia ambiental sobre el impacto de la contaminación marina y la importancia de proteger los ecosistemas costeros.

### 1.2 Contexto y Alcance
Las costas de Veracruz albergan ecosistemas vitales como el Sistema Arrecifal Veracruzano y extensas zonas de manglares, los cuales enfrentan amenazas constantes por residuos plásticos, aguas residuales y derrames contaminantes que ponen en riesgo la biodiversidad marina y la economía pesquera local.

* **Incluido (v1.0):**
  * Mecánica principal de recolección y clasificación de residuos en escenarios costeros.
  * Sistema de puntuación, vidas/salud del ecosistema y progresión de niveles.
  * Cápsulas informativas educativas sobre el impacto ambiental en Veracruz.
  * Tabla local de puntuaciones máximas.
* **Fuera de alcance (v1.0):**
  * Modo multijugador en línea.
  * Publicación en tiendas móviles (Google Play / App Store).

### 1.3 Glosario de Términos
* **SRS:** Especificación de Requerimientos de Software.
* **RF / RNF:** Requerimiento Funcional / Requerimiento No Funcional.
* **Sistema Arrecifal Veracruzano:** Área natural protegida frente a las costas de Veracruz compuesta por arrecifes de coral y biodiversidad marina crítica.
* **HUD:** Interfaz en pantalla durante el juego que muestra puntaje, tiempo y salud del ecosistema.

---

## 2. Descripción General

### 2.1 Tipos de Usuarios
* **Jugador (Usuario principal):** Interactúa con los niveles del juego, recolecta residuos, lee los datos educativos y registra su puntuación.

### 2.2 Restricciones
* El juego debe ejecutarse en navegadores web modernos (Chrome, Firefox, Edge) sin requerir instalación adicional.
* Desarrollado con tecnologías web estándar (`HTML5`, `CSS3`, `JavaScript`).

### 2.3 Supuestos y Dependencias
* El jugador cuenta con un dispositivo con teclado/ratón o pantalla táctil y conexión a internet para cargar el juego.

---

## 3. Requerimientos Específicos

### 3.1 Requerimientos Funcionales

#### 🔹 RF-01: Pantalla de inicio y selección de nivel
* **Descripción:** El sistema debe mostrar un menú principal con opciones para iniciar partida, ver instrucciones y seleccionar el nivel disponible.
* **Prioridad:** Alta
* **Criterio de aceptación:** Al hacer clic en "Jugar", el sistema carga el escenario del nivel seleccionado en menos de 2 segundos.

#### 🔹 RF-02: Control y movimiento del personaje
* **Descripción:** El jugador debe poder desplazar al personaje por el escenario costero/marino mediante las teclas de dirección (o WASD) para interactuar con los objetos en pantalla.
* **Prioridad:** Alta
* **Criterio de aceptación:** Al presionar las teclas de movimiento, el personaje responde de forma fluida sin salirse de los límites visibles de la pantalla.

#### 🔹 RF-03: Recolección y clasificación de residuos
* **Descripción:** El sistema debe generar distintos tipos de contaminantes (plásticos, latas, redes, desechos tóxicos) que el jugador debe recolectar y depositar en el contenedor correcto para sumar puntos.
* **Prioridad:** Alta
* **Criterio de aceptación:** Cuando el jugador deposita un residuo en el contenedor correspondiente, el puntaje aumenta; si lo deposita en el incorrecto o deja pasar demasiados residuos, disminuye la barra de salud del ecosistema.

#### 🔹 RF-04: Cápsulas de concientización ambiental
* **Descripción:** Al finalizar un nivel o alcanzar ciertos hitos, el sistema debe mostrar un dato real sobre la contaminación marina en Veracruz y cómo prevenirla.
* **Prioridad:** Media
* **Criterio de aceptación:** Al completar un nivel, se despliega una ventana emergente con un dato educativo legible y un botón para continuar al siguiente nivel.

#### 🔹 RF-05: Sistema de victoria, derrota y registro de puntaje
* **Descripción:** El sistema debe finalizar la partida si la salud del ecosistema llega a cero (Derrota) o si se limpia el área antes de que acabe el tiempo (Victoria), guardando el puntaje más alto localmente.
* **Prioridad:** Media
* **Criterio de aceptación:** Al terminar la partida, el sistema muestra el puntaje final y actualiza el récord en pantalla si supera el almacenado en `localStorage`.

---

### 3.2 Requerimientos No Funcionales

#### 🛡️ RNF-01: Rendimiento y fluidez (FPS)
* **Descripción:** El motor gráfico del juego debe mantener una tasa estable de al menos 30 cuadros por segundo (FPS) durante la ejecución de animaciones y colisiones.
* **Prioridad:** Alta
* **Criterio de aceptación:** Durante una partida activa con múltiples objetos en pantalla, el juego no presenta congelamientos ni retrasos perceptibles en los controles.

#### ⚡ RNF-02: Tiempo de carga inicial
* **Descripción:** Todos los recursos gráficos y de audio del juego deben cargarse en un tiempo máximo de 3 segundos en una conexión estándar.
* **Prioridad:** Media
* **Criterio de aceptación:** Al abrir la URL del juego por primera vez, el menú principal está listo para interactuar en menos de 3000 ms.

#### 🎨 RNF-03: Claridad visual e interfaz (Usabilidad)
* **Descripción:** Los elementos interactivos (residuos, contenedores, obstáculos) deben diferenciarse claramente del fondo marino y el HUD debe ser legible en todo momento.
* **Prioridad:** Media
* **Criterio de aceptación:** Cualquier usuario puede identificar su puntaje, nivel de salud del ecosistema y tipo de residuo sin necesidad de consultar un manual externo.
