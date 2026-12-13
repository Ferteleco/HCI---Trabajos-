# Pruebas del prototipo

Dos páginas de prueba que abren el prototipo en un marco de tamaño controlado y comprueban su comportamiento. Los resultados de la última ejecución están en los archivos `.json`.

| Archivo | Qué comprueba |
|---|---|
| `auditoria-responsiva.html` | 6 anchos × 4 pantallas: desplazamiento horizontal, objetivos táctiles de 44 px, tamaño mínimo del texto, imágenes rotas y un único `h1`. |
| `contraste-fotos.html` | Contraste (WCAG) de cada texto y marcador que se apoya en una fotografía, recomponiendo la foto, el recorte y el velo. Resultado en `resultados-contraste-fotos.json`. |
| `casos-de-uso.html` | 8 casos de uso (buscar, guardar, reservar con Metro, activar el billete QR deslizando, cancelar con confirmación, buscar sin tilde, estructura accesible y validación de fechas). |

## Cómo ejecutarlas
1. Abre una terminal en la carpeta raíz del repositorio y lanza un servidor local: `python -m http.server 8000`.
2. Abre `http://localhost:8000/pruebas/auditoria-responsiva.html` o `http://localhost:8000/pruebas/casos-de-uso.html`.
3. Espera unos segundos: el resultado aparece como texto JSON al final de la página (entre `AUDITORIA` y `FIN`, o `CASOS` y `FIN`).

No miden la experiencia real de las personas: no sustituyen a una prueba de usabilidad (véase la sección 6.4 de la memoria).

## Herramientas externas (resultados guardados)

| Archivo | Origen |
|---|---|
| `resultados-lighthouse.json` | Lighthouse 13.7 en móvil y escritorio, sobre una copia local (`npx lighthouse`). |
| `resultados-axe.json` | axe-core 4.14 (paquete `axe-core` de npm) ejecutado dentro de la página en 11 situaciones: cuatro pantallas, dos anchos y cuatro diálogos (reserva, billete sin activar, billete activado y cancelación). |

Para repetir axe-core: instala el paquete `axe-core`, copia `axe.min.js` junto a `index.html`, inyéctalo en la página con un `<script>` y llama a `axe.run(document)`.
