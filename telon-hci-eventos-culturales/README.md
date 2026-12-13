# Telón · eventos culturales cerca de ti

Prototipo de interfaz web y móvil para consultar, filtrar, guardar y reservar eventos culturales cercanos, con opción de añadir un viaje en Metro con billete QR.

**Autor:** Fernando Robledo Villanueva
**Asignatura:** [HCI: Desarrollo web y móvil](https://campus.euniv.eu/general/prt/prg/curso_gen.php?codcurso=INF26E07&varp=391)
**Trabajo académico:** diseño de una interfaz para una aplicación de gestión de eventos culturales

## Ver el prototipo

- **En línea (GitHub Pages):** <https://ferteleco.github.io/HCI---Trabajos-/telon-hci-eventos-culturales/>
- **Código en GitHub:** <https://github.com/Ferteleco/HCI---Trabajos-/tree/main/telon-hci-eventos-culturales>
- **En local:** descarga el repositorio y abre `index.html` en un navegador. No necesita servidor ni conexión.

## Memoria del trabajo

- **Memoria en línea (se lee en el navegador):** <https://ferteleco.github.io/HCI---Trabajos-/telon-hci-eventos-culturales/memoria.html>
- **Memoria en PDF:** [Telon_Trabajo_Academico.pdf](Telon_Trabajo_Academico.pdf). Si el visor de GitHub no la muestra, pulsa el icono de descarga (la flecha hacia abajo) y ábrela en tu equipo.

Contenido: objetivos, usabilidad y accesibilidad (WCAG 2.1), evaluación heurística de Nielsen, diseño responsivo, casos de uso, pantallas, justificación del diseño, proceso y autoevaluación.

## Qué incluye

- Listado de eventos con filtros por categoría, fecha, distrito, distancia, precio y accesibilidad.
- Detalle de evento, lista personal (guardados y reservas) y reserva de entradas o inscripción.
- Viaje en Metro con billete QR por 1,50 € por persona (oferta ficticia de prototipo; el código no es válido en el Metro real). El billete se activa deslizando un tirador hasta el final, o con el teclado o dos toques para quien no puede arrastrar.
- Diseño adaptable (móvil, tableta y escritorio), tema oscuro, foco visible, navegación por teclado y compatibilidad con lectores de pantalla.

## Estructura

| Ruta | Contenido |
|---|---|
| `index.html`, `estilos.css`, `app.js` | El prototipo |
| `fuentes/` | Tipografía Anton (licencia SIL OFL) |
| `libs/` | Generador de códigos QR `qrcode-generator` (licencia MIT) |
| `capturas/` | Capturas usadas en la memoria |
| `pruebas/` | Auditoría responsiva y casos de uso ejecutables, con sus resultados |
| `memoria.html` | Fuente editable de la memoria |

## Nota sobre las fotografías

Las fotografías de los eventos (`img/`) son de terceros y no tienen todavía autor ni licencia documentados. Se usan únicamente con fines académicos, como ilustración del prototipo. El autor del trabajo asume la responsabilidad de su uso y las retirará si su titular lo solicita.

## Créditos y avisos

- Tipografía [Anton](https://fonts.google.com/specimen/Anton): SIL Open Font License 1.1.
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) de Kazuhiko Arase: licencia MIT. «QR Code» es marca registrada de DENSO WAVE INCORPORATED.
- Los eventos, los recintos y la usuaria de ejemplo son ficticios. Este trabajo no está vinculado a Metro de Madrid.
