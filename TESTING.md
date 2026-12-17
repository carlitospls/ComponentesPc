# Reporte de testing · RA4

Práctica RA4 · ComponentesPC · Carlos Francisco Jaén Palacios (2º DAW)

He servido la web en local (`src/index.html`, puerto 5500, como Live Server) y la he probado en **3 tamaños de pantalla** y **2 navegadores**. En cada prueba he comprobado qué archivo elige el navegador (`currentSrc`), que el vídeo y el audio cargan sin error (`readyState` 4 = cargado del todo, `error` = ninguno) y que la consola no muestra errores.

## 1. Dispositivos (cross-device)

Emulación de dispositivo de Chrome (la misma que el *Device Mode* de las DevTools), con el tamaño, la densidad de píxeles (DPR) y el modo táctil de cada móvil.

| Dispositivo | Pantalla | Imágenes que carga | Vídeo | Audio | Errores |
|---|---|---|---|---|---|
| Escritorio | 1366 × 768, DPR 1 | `gpu-400.webp`, `cpu-400.webp`, `disipador-400.webp` | `hero.webm` ✓ | `cesta.ogg` ✓ | 0 |
| iPhone 14 Pro | 393 × 852, DPR 3 | `gpu.webp`, `cpu.webp`, `disipador.webp` | `hero.webm` ✓ | `cesta.ogg` ✓ | 0 |
| Pixel 7 (Android) | 412 × 915, DPR 2,625 | `gpu.webp`, `cpu.webp`, `disipador.webp` | `hero.webm` ✓ | `cesta.ogg` ✓ | 0 |

Aquí se ve cómo funciona `srcset`. En escritorio la tarjeta mide 400 px y la pantalla tiene DPR 1, así que el navegador baja la versión de 400 px. En los móviles la tarjeta ocupa todo el ancho (unos 400 px), pero con DPR 3 o 2,6 necesita más píxeles reales, así que baja la de 800 px.

| Escritorio | iPhone 14 Pro | Pixel 7 |
|---|---|---|
| ![Escritorio](testing/chrome-escritorio.jpg) | ![iPhone 14 Pro](testing/iphone-14-pro.jpg) | ![Pixel 7](testing/pixel-7.jpg) |

Panel de la cesta después de añadir un producto. Al pulsar "Añadir a la cesta" suena el aviso, y aquí está su reproductor con los controles:

![Panel de la cesta con el reproductor](testing/chrome-cesta.jpg)

## 2. Navegadores (cross-browser)

| Navegador | Imágenes | Vídeo | Audio | Errores en consola |
|---|---|---|---|---|
| Google Chrome | WebP ✓ | `hero.webm` (VP9) ✓ | `cesta.ogg` (Vorbis) ✓ | 0 |
| Mozilla Firefox | WebP ✓ | `hero.webm` (VP9) ✓ | `cesta.ogg` (Vorbis) ✓ | 0 |

Firefox con las DevTools abiertas en modo responsive:

![Firefox con DevTools](testing/firefox-devtools.png)

## 3. Prueba de los formatos de respaldo

Para comprobar los respaldos he simulado un navegador que no entiende WebP, WebM ni OGG, quitando esos `<source>`. El navegador pasa solo a los formatos clásicos y todo sigue cargando sin errores:

| Recurso | Formato principal | Respaldo que carga | Resultado |
|---|---|---|---|
| Fotos | WebP | `gpu-400.jpg`, `cpu-400.jpg`, `disipador-400.jpg` | ✓ |
| Vídeo | WebM (VP9) | `hero.mp4` (H.264) | ✓ readyState 4 |
| Audio | OGG (Vorbis) | `cesta.mp3` | ✓ readyState 4 |

## 4. Otras comprobaciones

- **Validador W3C:** `index.html`, `registro.html` y `style.css` sin errores ni avisos.
- **Vídeo de la portada:** arranca solo porque lleva `autoplay` con `muted`, que es la única forma de autoplay que permiten los navegadores. Con `controls` se puede pausar y poner a pantalla completa.
- **Sonido de la cesta:** al pulsar "Añadir a la cesta" suena el `<audio>` del panel de la cesta (comprobado: se reproduce tras el clic). Como es el mismo elemento, si el usuario le baja el volumen o lo silencia con sus controles, el aviso suena así.
