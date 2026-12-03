# Chess Arena

Chess Arena es una aplicación web de ajedrez que funciona directamente en Chrome, sin instalar programas ni activar Linux.

## Abrir el juego

Cuando GitHub Pages esté activado, la web estará disponible en:

https://gamba512.github.io/How-to-make-an-ultraviolet-proxy/

## Qué incluye

- Partidas contra la IA con ocho niveles de dificultad.
- Stockfish 19 Lite single-threaded en WebAssembly para jugar y analizar.
- Tablero táctil y compatible con móvil/Chromebook.
- Multijugador online mediante PeerJS y WebRTC.
- Análisis de jugadas con etiquetas orientativas. No equivale al sistema CAPS2 ni a un Elo oficial.

## Publicación en GitHub Pages

En el repositorio, abre **Settings → Pages**. En **Build and deployment**, elige **Deploy from a branch**, selecciona **main** y la carpeta **/(root)**, y pulsa **Save**. GitHub publicará `index.html` desde la raíz.

## Motor Stockfish

El flujo de GitHub Actions de este repositorio descarga Stockfish.js 19.0.1 desde su release oficial, verifica los SHA-256 publicados por el proyecto y añade los ficheros a `engine/`. La compilación lite single-threaded no necesita cabeceras de aislamiento entre orígenes, por lo que funciona en un alojamiento estático normal.

- Proyecto: https://github.com/nmrugg/stockfish.js
- Release fijada: https://github.com/nmrugg/stockfish.js/releases/tag/v19.0.1
- Código fuente correspondiente: https://github.com/nmrugg/stockfish.js/tree/v19.0.1
- Licencia del motor: GPL-3.0, incluida en `engine/COPYING.txt`

## Dependencia online

El multijugador carga PeerJS 1.5.5 desde un CDN y utiliza el servicio de señalización de PeerJS. Requiere conexión a internet y que ambos jugadores mantengan la página abierta.
