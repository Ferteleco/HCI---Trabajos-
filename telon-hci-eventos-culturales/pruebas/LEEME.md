# Pruebas del prototipo

Dos páginas de prueba que abren el prototipo en un marco de tamaño controlado y comprueban su comportamiento. Los resultados de la última ejecución están en los archivos `.json`.

| Archivo | Qué comprueba |
|---|---|
| `auditoria-responsiva.html` | 6 anchos × 4 pantallas: desplazamiento horizontal, objetivos táctiles de 44 px, tamaño mínimo del texto, imágenes rotas y un único `h1`. |
| `casos-de-uso.html` | 8 casos de uso (buscar, guardar, reservar con Metro, billete QR, cancelar con confirmación, buscar sin tilde, estructura accesible y validación de fechas). |

## Cómo ejecutarlas
1. Abre una terminal en la carpeta raíz del repositorio y lanza un servidor local: `python -m http.server 8000`.
2. Abre `http://localhost:8000/pruebas/auditoria-responsiva.html` o `http://localhost:8000/pruebas/casos-de-uso.html`.
3. Espera unos segundos: el resultado aparece como texto JSON al final de la página (entre `AUDITORIA` y `FIN`, o `CASOS` y `FIN`).

No miden la experiencia real de las personas: no sustituyen a una prueba de usabilidad (véase la sección 6.4 de la memoria).
