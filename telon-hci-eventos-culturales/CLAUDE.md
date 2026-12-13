# Telón · trabajo académico de HCI

Trabajo académico de Fernando Robledo Villanueva para la asignatura **HCI: Desarrollo web y móvil** (código INF26E07). Consiste en el diseño de una interfaz para una aplicación de gestión de eventos culturales y tiene dos partes: un prototipo web y móvil y su memoria.

Responde siempre en español y explica los pasos de GitHub con detalle: Fernando no está cómodo con Git.

## Dónde está cada cosa

- **Ubicación:** desde el 12-12-2026, OneDrive mueve el Escritorio, así que la carpeta está en `C:\Users\Fernando\OneDrive\Desktop\Ingeneria\HCI - Desarrollo Web - Movil\Trabajo academico HCI\telon-hci-eventos-culturales`. La ruta antigua bajo `C:\Users\Fernando\Desktop` quedó vacía.
- **Esta carpeta (`telon-hci-eventos-culturales`) es la versión definitiva.** Las carpetas hermanas `../Prototipo 2` y `../prototipo`, y los archivos sueltos de `Trabajo academico HCI`, son versiones anteriores. No las edites salvo que se pida.
- **Prototipo:** `index.html`, `estilos.css` y `app.js`. Es HTML, CSS y JavaScript sin dependencias ni compilación, y se abre con doble clic.
- **Memoria:** `memoria.html` es la fuente editable. `Telon_Trabajo_Academico.pdf` se genera desde ella abriéndola en el navegador e imprimiendo a PDF. La última versión tiene 33 páginas y se genera con Chrome sin encabezados ni pies (`--print-to-pdf --no-pdf-header-footer`) desde `http://127.0.0.1:8000/memoria.html`.
- **Otras carpetas:** `fuentes/` contiene la tipografía Anton (SIL OFL) y `libs/qrcode.js` el generador de QR (MIT). `img/` tiene 12 fotos de eventos de terceros, `capturas/` las capturas de la memoria y `pruebas/` las pruebas, explicadas en `pruebas/LEEME.md`.

## Publicación

- **Repositorio:** https://github.com/Ferteleco/HCI---Trabajos-, carpeta `telon-hci-eventos-culturales`.
- **Prototipo en línea (GitHub Pages):** https://ferteleco.github.io/HCI---Trabajos-/telon-hci-eventos-culturales/
- **Memoria en línea:** https://ferteleco.github.io/HCI---Trabajos-/telon-hci-eventos-culturales/memoria.html
- **Cómo se sube:** Fernando sube los cambios desde la web de GitHub (Add file → Upload files), no con `git push`. Guíale paso a paso y dile exactamente qué archivos han cambiado. Cuando termine, comprueba que lo que hay en GitHub coincide con esta carpeta.
- **Aviso sobre el PDF:** el visor de GitHub a veces muestra «Invalid PDF», pero el archivo es válido. Por eso el README remite a la memoria en línea.
- **Git local:** la carpeta `.git` local llegó incompleta al pasar al portátil nuevo. La copia de referencia es la de GitHub.

## Qué hace el prototipo

- Listado de eventos con filtros por categoría, fecha, distrito, distancia, precio y accesibilidad.
- Detalle de cada evento, «Mi lista» (guardados y reservas) y reserva de entradas.
- **Viaje en Metro con billete QR** a 1,50 € por persona. Es la mejora diferenciadora del trabajo. Es una oferta ficticia y el QR no es válido en el Metro real. La casilla está desmarcada por defecto y el total muestra el desglose.
- **Activar el billete deslizando** (Unidad 9): el QR aparece velado hasta deslizar el tirador al final. Usa Pointer Events, con alternativas de teclado (`role="slider"`, flechas, Inicio y Fin) y «Activar con dos toques» (WCAG 2.5.7). El foco inicial va a «Cerrar». La activación se guarda en la reserva (`activado`).
- Cancelar una reserva pide confirmación, con «No, mantener» seleccionado por defecto. Se corrigió a raíz de la evaluación heurística.
- Concepto visual de «cartelera»: fondo oscuro, un color por categoría y titulares en Anton.
- Diseño adaptable con tema oscuro, foco visible, navegación por teclado y compatibilidad con lectores de pantalla.

## Estado de la memoria

- **Indicaciones del profesor Juan Moya Sáez:** el planteamiento va bien. Pide reforzar la usabilidad, la experiencia de usuario y la justificación de las decisiones de diseño.
- **Secciones añadidas siguiendo los temas de clase:**
  - 2.3: evaluación heurística de Nielsen.
  - 2.4: diseño responsivo, con una auditoría de 6 anchos × 4 pantallas (Unidad 8).
  - 2.5: navegación (Unidad 7).
  - 6: casos de uso.
  - 5.3: limitaciones de la verificación.
  - 2.6: verificación con Lighthouse, axe-core y contraste sobre fotos.
  - 4.4, «Activar el billete deslizando» (Unidad 9), con la figura 5.
- **Resultados de las pruebas automáticas, ya en la memoria:**
  - Lighthouse en móvil: rendimiento 98 y 100 en accesibilidad, buenas prácticas y SEO. Antes daba 99; la versión anterior, medida en las mismas condiciones, también da 98.
  - Lighthouse en escritorio: 100 en las cuatro categorías.
  - axe-core 4.14: 0 violaciones en 11 situaciones.
  - Casos de uso: 8 de 8. CU4 incluye ahora la activación.
  - Contraste del texto sobre las fotos: el peor caso es 7,6:1.
- **Pendiente:**
  - Una pasada manual con WAVE, que no se puede automatizar sin clave de pago.
  - Probar el deslizador con el dedo en un móvil real y con un lector de pantalla.
  - Pruebas con usuarios reales.

## Reglas para este trabajo

- **No inventes datos de usuarios.** Nada de tiempos, puntuaciones, aprobaciones ni resultados de pruebas de usabilidad que no se hayan hecho. La memoria está escrita para no afirmar nada que no se haya comprobado, y el apartado de limitaciones (5.3) lo dice expresamente. Si falta un dato, se reconoce como limitación.
- **Fotos de terceros:** no tienen autor ni licencia documentados. Fernando decidió usarlas con fines académicos y asume la responsabilidad, como dicen el README y la memoria. No vuelvas a añadir una tabla de créditos con huecos.
- **Si cambias el prototipo**, actualiza las capturas, `memoria.html` y el PDF para que coincidan con él.
- **Para ejecutar las pruebas**, lanza `python -m http.server 8000` en esta carpeta y abre `http://localhost:8000/pruebas/...`, como explica `pruebas/LEEME.md`.
