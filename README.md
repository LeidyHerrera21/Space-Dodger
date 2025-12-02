# 🚀 Space Dodger

**Space Dodger** es un juego sencillo de esquivar obstáculos implementado completamente en **HTML, CSS y JavaScript** puro, sin dependencias de librerías externas.

El objetivo es mover tu nave espacial de lado a lado para evitar los asteroides que caen y sobrevivir el mayor tiempo posible. La dificultad aumenta progresivamente.


---

## 🕹️ Cómo Jugar

1.  **Mueve la Nave:** Controla tu nave espacial para moverte horizontalmente.
    * **Teclado:** Usa las teclas de **Flecha Izquierda** ($\leftarrow$) y **Flecha Derecha** ($\rightarrow$) o las teclas **A** y **D**.
    * **Móvil/Táctil:** Toca los botones de control (◀ y ▶) que aparecen en la parte inferior de la interfaz.
2.  **Esquiva:** Evita chocar con los asteroides. Cada colisión te hace perder una vida.
3.  **Puntuación:** Ganas puntos por el tiempo que sobrevives y por cada asteroide que logras esquivar.
4.  **Pausar:** Presiona la tecla **Espacio** o el botón **Pausar** para detener el juego.
5.  **Vidas:** Tienes **3 vidas** para empezar. ¡Cuando se acaban, se acaba el juego!

---

## ✨ Características

* **HTML Canvas:** Renderizado del juego mediante la API de Canvas 2D de HTML.
* **Diseño Responsivo:** Se adapta a diferentes tamaños de pantalla, incluyendo controles táctiles para dispositivos móviles.
* **Sistema de Puntuación:** Lleva la cuenta de tu puntuación actual y tu mejor puntuación (guardada localmente usando `localStorage`).
* **Dificultad Progresiva:** La velocidad de los asteroides y la frecuencia de aparición se incrementan con el tiempo.
* **Efectos de Sonido Simples:** Utiliza la API de Web Audio (`AudioContext`) para generar sonidos de "beep" para eventos importantes (esquivar, colisión, inicio/fin de juego).
* **Mecánica Sencilla:** Un bucle de juego básico (`requestAnimationFrame`) que maneja la actualización (`update`) y el dibujo (`draw`) del estado del juego.

---

## 🛠️ Estructura del Código

El juego está contenido en un único archivo `index.html`, que incluye:

* **Estilos (`<style>`):** CSS moderno para el diseño de la interfaz (temática espacial, 'glassmorphism' suave).
* **Estructura (`<body>`):** HTML para el contenedor del juego (`<canvas>`), la barra lateral de estadísticas y los paneles de superposición (inicio, Game Over).
* **Lógica del Juego (`<script>`):** JavaScript puro que implementa:
    * **`state` y `player`:** Objetos para gestionar el estado del juego y la nave del jugador.
    * **`asteroids`:** Arreglo para manejar las entidades de los obstáculos.
    * **`loop(now)`:** La función principal del bucle del juego.
    * **`update(dt)`:** Lógica de movimiento, colisiones, puntuación y generación de asteroides.
    * **`draw()`:** Funciones de dibujo para la nave, los asteroides (con formas irregulares y rotación), y el campo de estrellas.
    * **`beep()`:** Función de utilidad para generar tonos simples.

---

## 📝 Ejecución Local

Para ejecutar este juego, simplemente:

1.  Guarda el código fuente proporcionado en un archivo llamado `index.html`.
2.  Abre `index.html` en tu navegador web moderno (Chrome, Firefox, Edge, Safari).

No se requiere ningún servidor web.