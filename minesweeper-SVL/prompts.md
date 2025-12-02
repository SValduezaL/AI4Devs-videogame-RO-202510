# PROMPTS

## 00 - Metaprompt para obtener el prompt inicial (LLM ChatGPT 5.1)

Como experto en Prompt Engineering y en el desarrollo de juegos html, genera un prompt a proporcionar a un LLM para desarrollar un juego Busca Minas en html con JavaScript, sin uso de librerías externas, siendo muy claro con las instrucciones del juego.
Usa este modelo de prompt, pero en castellano y permitiendo archivo .css de estilos por separado al de .html:

Develop a complete JavaScript Snake game that runs in a web browser. The game should be fully contained within a single HTML file, utilizing inline JavaScript and CSS for simplicity. Here are the detailed requirements and structure for the game:

1. **Game Overview:**
   - The game consists of a snake moving on a grid, controlled by keyboard arrows. The objective is to eat food that randomly appears on the grid without colliding with the walls or the snake's own body.
   - The snake grows in length each time it eats food, and the game speeds up slightly.
   - The game ends when the snake collides with itself or the grid boundaries.

2. **Technical Requirements:**
   - Use plain JavaScript without external libraries.
   - Implement the game logic and rendering within an HTML file, using `<script>` tags for JavaScript and `<style>` tags for CSS.
   - Ensure compatibility with major browsers (Chrome, Firefox, Safari).

3. **Game Components:**
   - A game area represented by a grid.
   - A snake that starts with a length of 3.
   - Food that spawns in random locations on the grid.
   - A score counter displaying the amount of food eaten.

4. **Functionality:**
   - Arrow keys control the snake's direction.
   - The game speeds up incrementally as the snake eats more food.
   - The score updates with each piece of food eaten.
   - Display a "Game Over" message when the game ends, along with the final score.

5. **Styling:**
   - Style the game area and elements minimally but distinguishably. Use contrasting colors for the snake, food, and game area.
   - Ensure the game is visually clear and plays well on a range of screen sizes.

6. **Optimization & Testing:**
   - Code should be well-organized and commented for readability.
   - Test the game for bugs across different browsers to ensure consistent gameplay.

Deliverable: A single HTML file containing all necessary HTML, CSS, and JavaScript for the Snake game. Include inline comments to explain key parts of the game's code and logic.

Please prioritize functionality, readability of code, and adherence to the game specifications outlined above. This project serves as a comprehensive exercise in JavaScript, CSS, and HTML integration, aiming to showcase proficiency in creating interactive web-based games.

## 01 - Prompt INICIAL para generar un juego Busca Minas (HTML + JS + CSS) (LLM Cursor Auto)

**Desarrolla un juego completo de *Busca Minas* (Minesweeper) que se ejecute en un navegador web. El proyecto debe componerse de dos archivos: un archivo `index.html` con la estructura del juego y el JavaScript embebido mediante `<script>`, y un archivo `styles.css` independiente para los estilos. No se deben usar librerías externas. A continuación se detallan todos los requisitos:**

### 1. Descripción general del juego
- El juego consiste en un tablero compuesto por celdas ocultas. Algunas contienen minas y otras están vacías.
- El objetivo del jugador es descubrir todas las celdas que **no** contienen una mina.
- Al descubrir una celda:
  - Si contiene una mina, el juego termina inmediatamente.
  - Si no tiene mina, se muestra un número indicando cuántas minas hay en las celdas adyacentes.
  - Si la celda tiene un **0**, deben revelarse automáticamente las celdas contiguas hasta llegar a números.
- El jugador debe poder **marcar** celdas con bandera mediante clic derecho.

### 2. Requisitos técnicos
- Usar **HTML, CSS y JavaScript puro** (sin frameworks ni librerías externas).
- El archivo `index.html` debe incluir:
  - La estructura del tablero.
  - Un marcador de minas restantes.
  - Un botón de reinicio.
  - Un `<script>` con toda la lógica JavaScript.
- El archivo `styles.css` debe contener **únicamente estilos**.
- Debe funcionar correctamente en Chrome, Firefox y Safari.

### 3. Componentes del juego
- **Tablero configurable** en una pantalla de inicio, por ejemplo:
  - Fácil: 9×9 con 10 minas.
  - Medio: 16×16 con 40 minas.
  - Difícil: 30×16 con 99 minas.
- **Celdas** con los siguientes estados:
  - Oculta.
  - Revelada.
  - Marcada con bandera.
- **Marcadores y UI**:
  - Contador de minas restantes.
  - Mensajes como "Ganaste" o "Perdiste".
  - Botón para reiniciar el juego, volviendo a la pantalla de selección de nivel.

### 4. Funcionalidad requerida
- Clic izquierdo → revelar celda.
- Clic derecho → colocar o quitar bandera.
- Mostrar números según minas adyacentes.
- Revelado automático de áreas sin minas.
- Detección de **victoria** cuando todas las celdas sin mina están reveladas.
- Detección de **derrota** al revelar una mina.
- Al perder, mostrar todas las minas.
- Bloquear interacciones cuando el juego termina.

### 5. Estilos (archivo `styles.css`)
- Apariencia clara y limpia.
- Celdas cuadradas y diferenciadas según estado.
- Colores distintos para números, minas y banderas.
- Diseño responsive.
- **Nada de estilos inline**, todo en `styles.css`.

### 6. Organización y comentarios
- Código JavaScript organizado y comentado.
- Variables con nombres claros.
- Comentarios en el HTML para señalar secciones importantes.

### 7. Entregables
- **`index.html`** con:
  - Tablero y estructura de juego.
  - Contadores.
  - Lógica JS embebida.
- **`styles.css`** con todos los estilos.
- El juego debe ser totalmente funcional y fácil de modificar.

### Prioridades
- Funcionamiento completo del juego.
- Claridad del código.
- Fidelidad a las reglas originales del Busca Minas.
- Separación estricta entre estructura/lógica (HTML+JS) y estilos (CSS).

## 02 - Prompt CORRECCIÓN número de minas en el tablero (LLM Cursor Auto)

He hecho una partida en nivel medio y me han aparecido 41 minas en vez de 40. Verifica el código para que el número de minas coincida exactamente con el nivel seleccionado, y se pongan siempre aleatoriamente.

## 03 - Prompts FEATURE SCOREBOARD

### 1er promt:

Implementa las sigueintes mejoras al juego:
Muestra el cronómetro del juego en mm:ss:ms.
Añade una tabla de los Mejores 5 Tiempos de forma que cuando alguien supere el juego en un nivel se le pregunte las iniciales de su nombre (máximo 3 letras, las cuales siempre se anotan en mayúsculas). Sólo se pueden guardar los 5 mejores tiempos por nivel de juego.
Añade un botón en la pantalla inicial para ver la pantalla de Scoreboard, la cual debe mostrar en 3 columnas disintas los primeros 5 clasificados para cada uno de los 3 niveles con Nombre - Tiempo.
Planifica cómo vas a guardar los tiempos, siguiendo las mejores prácticas, con la premisa de evitar la instalación de librerias auxiliares, y busca mi autorización antes de hacer los cambios.

### 2o prompt:

¿se guarda la información si cierro el navegador? O cada vez que abra el juego en un navegador se restaura el ScoreBoard

### 3er prompt:

¿Y si utilizamos un archivo de scoreboards que esté alojado en la misma carpeta de index.html?

### Prompt final de esta Feature:

Implementa la opción 2 con archivo JSON, el cual busque y lea desde la misma carpeta desde donde se abre el index.html, y añade un botón en la pantalla de ScoreBoard para realizar la descarga de dicho fichero json con los datos actualizados de la partida.

### Prompt de REFINAMIENTO de la Feature:

Refina esta feature de Scoreboard para que, cuando el jugador acabe dentro de los primeras 5 posiciones en el nivel jugado, no sólo se le felicite sino que también se le indique en qué posición ha quedado. Y si supera el nivel pero no se clasifica dentro de los 5 primeros, se lance un mensaje de superación personal para seguir intentándolo y hasta quedar dentro de los Top-5, súper positivo.

### Prompt de CORRECCIÓN en la Carga de Scores:

Al cargar un archivo json con los scores no sustituyo al existente. Comprueba el código para que se pueda cargar y sobreescribir la infromación, verificando primero que tenga el formato adecuado