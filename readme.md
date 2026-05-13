# 🚀 LogicLabs.io — Advanced Canvas Engine

![Status](https://img.shields.io/badge/Status-Live_Demo-00ffaa?style=for-the-badge)
![Tech](https://img.shields.io/badge/Tech-Vanilla_JS-00bcff?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-f0abfc?style=for-the-badge)

**LogicLabs.io** es un entorno experimental de informática gráfica desarrollado para explorar los límites de la **Canvas API** de HTML5. El proyecto implementa algoritmos de visualización, estructuras de datos y simulaciones físicas mediante renderizado procedural en tiempo real.

---

## 💎 Key Features

*   **DPR Awareness**: Motor optimizado para pantallas de alta densidad de píxeles (High-DPI/Retina), eliminando el aliasing y el desenfoque.
*   **Procedural Rendering**: Generación de gráficos basada en funciones matemáticas (Trigonometría, Recursión) sin dependencias externas.
*   **Performance First**: Ejecución de micro-instancias de canvas independientes para maximizar el rendimiento del hilo principal.
*   **Cyber-Interface**: Diseño basado en el paradigma *Dark Mode* con tipografía técnica y feedback visual mediante CSS Transitions.

---

## 🛠️ Los 6 Módulos Core

El dashboard integra seis demostraciones técnicas que cubren los pilares de la programación gráfica:

### 1. Visualización de Ordenamiento (Sorting)
Representación de arreglos numéricos mediante barras de altura variable. Permite observar la distribución de datos previa a la ejecución de algoritmos como **Bubble Sort**.

### 2. Estructuras Recursivas (Fractal Tree)
Implementación de un algoritmo de ramificación recursiva. Cada iteración reduce la escala y ajusta el ángulo de rotación, simulando crecimiento orgánico mediante la pila de llamadas de JavaScript.

### 3. Dinámica de Partículas (Physics)
Simulación de un sistema de partículas simple. Gestiona la renderización de coordenadas aleatorias y el trazado de mallas de conexión para representar grafos espaciales.

### 4. Arquitectura Neural (Neural Net)
Visualización esquemática de una red neuronal *feed-forward*. Calcula el espaciado dinámico de nodos y sinapsis entre capas de entrada, ocultas y de salida.

### 5. Ruido Procedural (Perlin Wave)
Generación de ondas sinusoidales compuestas. Se utiliza para demostrar cómo la suma de funciones trigonométricas puede crear perfiles de terreno o señales analógicas.

### 6. Buffer de Texto (Matrix Rain)
Manipulación de caracteres mediante ciclos de actualización y persistencia visual, simulando el flujo de datos de una terminal mediante el control de la propiedad `globalAlpha`.

---

## 📂 Arquitectura del Proyecto

```bash
├── index.html        # Estructura del DOM y Estilos (CSS Grid/Variables)
├── logic.js          # Core Engine y Lógica de los 6 modelos
└── README.md         # Documentación técnica
🚀 Instalación y Uso
Al ser una aplicación Zero-Build, no requiere preprocesadores ni servidores de desarrollo:

Clona el repositorio:

Bash
git clone [https://github.com/tu-usuario/logiclabs-canvas.git](https://github.com/tu-usuario/logiclabs-canvas.git)

2.  Abre `index.html` en tu navegador favorito.
3.  *Recomendación*: Utiliza la consola de desarrollador (F12) para observar la precisión de los rectángulos del canvas y el manejo del contexto 2D.

---

## 🧪 Especificaciones Técnicas

*   **Pila Tecnológica:** HTML5, CSS3 (Modern Grid), JavaScript ES6+.
*   **Métodos de Canvas:** `requestAnimationFrame`, `ctx.beginPath`, `ctx.stroke`, `ctx.save/restore`.
*   **Matemáticas:** Cálculo de radianes, números pseudo-aleatorios y álgebra lineal básica para nodos.

---

## 👨‍💻 Autor

Desarrollado con ❤️ por **Diego** — Estudiante de Desarrollo de Aplicaciones Multiplataforma (DAM).
*Proyecto para la asignatura de Informática Gráfica / 3ª Evaluación - 2026.*

---