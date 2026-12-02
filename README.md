# Lámina de Análisis — Interfaces de un Electrodoméstico
**Asignatura:** Taller de Interfaces (2026) | Universidad Adolfo Ibáñez  
**Estudiante:** Martín Donoso  
**Profesor:** Jorge Forero  
**Portafolio Web:** [Ver Proyecto Desplegado](https://martindonoso2005-cell.github.io/Interfaz-electrodomestico/)

---

## Objetivos
- Analizar un producto cotidiano (un hervidor eléctrico) como un sistema de **entradas y salidas** de información.
- Clasificar sus interfaces en físicas, visuales y acústicas, poniendo atención en el rol del **sonido** como retroalimentación.
- Modelar la secuencia de uso en un **diagrama de flujo** de interacción.

## Público y contexto de uso
Cualquier persona que prepara agua caliente en su cocina, muchas veces apurada o haciendo otra cosa al mismo tiempo. Por eso importan los avisos que no exigen mirar el aparato: el *bip* de inicio y de fin, y el sonido del agua al hervir.

---

## Descripción
Lámina de análisis de las interfaces de entrada y salida de un hervidor eléctrico digital: qué hace el usuario, cómo responde el aparato y qué papel cumple el sonido en esa conversación. El problema que aborda es entender cómo un objeto cotidiano comunica su estado sin que haya que mirarlo todo el tiempo.

## 1. Producto Seleccionado y Contexto de Uso
* **Objeto:** Hervidor Eléctrico Digital (Modelo Genérico con Control Térmico).
* **Función Principal:** Ebullición y control térmico programable de agua para consumo doméstico mediante resistencia eléctrica.
* **Contexto de Uso:** Superficie de trabajo en cocina/encimera. Interacción orientada a ciclos rápidos, segura ante altas temperaturas y con retroalimentación clara en tiempo real.

---

## 2. Clasificación de Interfaces

A continuación se detalla la matriz de entradas (*inputs*) y salidas (*outputs*) modeladas en el análisis, clasificadas según su tipología:

| Tipo de Interfaz | Entradas (Inputs del Usuario / Sistema) | Salidas (Outputs del Producto) |
| :--- | :--- | :--- |
| **Física** | • Botón de encendido / apagado.<br>• Selector de temperatura (ajuste térmico).<br>• Botón / pulsador indicador de nivel de agua.<br>• Tapa de apertura fácil (accionamiento mecánico). | • Calor transferido al agua (resistencia térmica).<br>• Evaporación y disipación de calor.<br>• Flujo / vertido de agua caliente hacia el exterior. |
| **Visual / Gráfica** | • Referencias gráficas y marcas serigrafiadas en el panel de control. | • Pantalla LCD con lectura de temperatura actual.<br>• Pantalla LCD con visualización de temperatura seleccionada / final.<br>• Luz indicadora LED de encendido/operación.<br>• Agua hirviendo y burbujeo visible a través del cuerpo/visor. |
| **Acústica / Audio** | • *(No aplica input acústico directo en modelos manuales)*. | • Señal acústica (*bip*) de inicio de ciclo.<br>• Sonido natural de ebullición del agua.<br>• Señal acústica (*bip*) al alcanzar la temperatura programada / ebullición. |

---

## 3. Diagrama de Flujo de Interacción

El siguiente diagrama modela la secuencia operativa entre las acciones del usuario y las respuestas automáticas del sistema:

```text
[ INICIO ]
    │
    ▼
[ 1. Conectar a la red eléctrica (Input Físico) ]
    │
    ▼
[ 2. Abrir tapa y cargar agua (Input Físico) ]
    │
    ▼
[ 3. Seleccionar temperatura deseada y pulsar Encendido (Input Físico) ]
    │
    ├─► Feedback Inmediato: Bip sonoro inicial (Output Acústico)
    ├─► Feedback Visual: Luz LED activa + Pantalla LCD muestra temp. objetivo
    │
    ▼
[ 4. Fase de calentamiento en curso ]
    │
    ├─► Output Físico: Transferencia de calor por resistencia
    ├─► Output Visual: LCD actualiza temperatura en tiempo real + Burbujeo
    ├─► Output Acústico: Sonido progresivo de ebullición
    │
    ▼
[ 5. El agua alcanza la temperatura programada ]
    │
    ├─► Output Acústico: Bip sonoro de finalización / corte
    ├─► Output Visual: LCD confirma temperatura final; Luz LED cambia o se apaga
    ├─► Output Físico: Corte térmico automático (paro de resistencia)
    │
    ▼
[ 6. Servir agua caliente a través de la boquilla (Output Físico) ]
    │
    ▼
[ FIN ]
```

---

## Lámina de análisis
![Lámina de análisis del hervidor eléctrico](Gemini_Generated_Image_6x55oi6x55oi6x55.png)

## Proceso
1. **Observación del objeto en uso:** registro de cada acción del usuario y de cada respuesta del hervidor, desde que se conecta hasta que se sirve el agua.
2. **Clasificación:** las observaciones se ordenaron en la matriz de entradas y salidas por tipo de interfaz (sección 2).
3. **Diagrama de flujo:** la secuencia se pasó a un diagrama (sección 3) que muestra en qué momento aparece cada retroalimentación.
4. **Lámina y página web:** el análisis se diagramó en una lámina y se publicó en GitHub Pages con el mismo estilo retro del portafolio. La página se ajustó después de la primera publicación (historial de commits de septiembre).

## Tecnologías
- **HTML y CSS** con la tipografía *Press Start 2P* (Google Fonts).
- Lámina generada como imagen PNG.
- Publicado con **GitHub Pages**.

## Cómo verlo
- **En línea:** abre la [página publicada](https://martindonoso2005-cell.github.io/Interfaz-electrodomestico/).
- **En local:** descarga el repositorio y abre `index.html` con doble clic. No necesita servidor ni instalación.

## Estructura del repositorio
```text
├── index.html                                   # Página con el análisis
├── Gemini_Generated_Image_6x55oi6x55oi6x55.png  # Lámina de análisis
└── README.md                                    # Esta documentación
```
