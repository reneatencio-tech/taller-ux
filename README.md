# Laboratorio 11 - Fundamentos de UX/UI

## Datos del estudiante

- Estudiante: René Percy Atencio Oliva
- Institución: TECSUP
- Curso: Diseño Avanzado de Interfaces
- Laboratorio: 11
- Tema: Fundamentos de UX/UI

## Descripción del proyecto

En este laboratorio desarrollé y rediseñé un formulario
de inscripción a talleres de programación, aplicando
principios de experiencia de usuario (UX), diseño de
interfaces (UI), heurísticas de Nielsen, leyes de
usabilidad y criterios básicos de accesibilidad web.

El formulario original presentaba problemas de diseño,
legibilidad, navegación y validación de datos.

Mediante HTML, CSS y JavaScript implementé mejoras
para obtener una interfaz más clara, organizada,
accesible y fácil de utilizar.

## Enlaces del proyecto

- [Página publicada](https://reneatencio-tech.github.io/taller-ux/)
- [Repositorio GitHub](https://github.com/reneatencio-tech/taller-ux)
- [Código fuente HTML](index.html)
- [Código fuente CSS](estilos.css)
- [Código fuente JavaScript](app.js)

## Objetivos

- Diferenciar los conceptos de UX y UI.
- Aplicar las heurísticas de usabilidad de Nielsen.
- Identificar problemas de usabilidad.
- Aplicar las leyes de Fitts, Hick y Miller.
- Mejorar el diseño visual de una interfaz web.
- Implementar criterios básicos de accesibilidad.
- Evaluar la interfaz mediante Lighthouse.
- Publicar el proyecto utilizando GitHub Pages.

## Tecnologías utilizadas

- HTML5
- CSS3
- JavaScript
- Visual Studio Code
- Live Server
- Google Chrome DevTools
- Lighthouse
- Git
- GitHub
- GitHub Pages

## Estructura del proyecto

    taller-ux/
    ├── img/
    │   └── banner.png
    ├── index.html
    ├── estilos.css
    ├── app.js
    └── README.md

## Auditoría de usabilidad

| Heurística | Problema inicial | Gravedad | Solución aplicada |
|---|---|---|---|
| Visibilidad del estado | No se mostraba una confirmación visible de inscripción. | Alta | Mensajes visibles de éxito y error. |
| Coincidencia con el mundo real | El botón OK no explicaba claramente su función. | Media | Botón denominado Inscribirme. |
| Control y libertad | Los datos se eliminaban sin confirmación. | Alta | Confirmación antes de limpiar el formulario. |
| Prevención de errores | No existía validación adecuada de los campos. | Alta | Campos obligatorios y validación de datos. |
| Reconocer, no recordar | Los campos dependían de los placeholders. | Media | Etiquetas permanentes y talleres agrupados. |
| Accesibilidad | Bajo contraste y ausencia de foco visible. | Alta | Mejora del contraste, etiquetas y foco visible. |

## Aplicación de las leyes de usabilidad

### Ley de Fitts

Incrementé el tamaño del botón principal y lo separé
del botón secundario para facilitar su selección.

### Ley de Hick

Organicé los talleres en categorías mediante optgroup,
facilitando la búsqueda y selección de las opciones.

### Ley de Miller

Dividí el formulario en dos grupos de información:
datos personales y selección del taller, reduciendo
la carga cognitiva del usuario.

## Mejoras de diseño visual

- Jerarquía visual mediante títulos y subtítulos.
- Tipografía más clara y legible.
- Mayor contraste entre texto y fondo.
- Distribución vertical de los campos.
- Espaciado uniforme entre componentes.
- Botón principal diferenciado mediante color azul.
- Botón secundario con menor protagonismo visual.
- Presentación del formulario dentro de una tarjeta.
- Adaptación del diseño a diferentes tamaños de pantalla.

## Mejoras de accesibilidad

- Uso de etiquetas label asociadas a los campos.
- Texto alternativo para la imagen.
- Indicador visible de foco.
- Navegación mediante teclado.
- Mensajes de validación visibles.
- Identificación de campos incorrectos.
- Uso de elementos HTML semánticos.
- Identificación del idioma español.
- Mejora del contraste visual.

## Comparación antes y después

| Característica | Antes | Después |
|---|---|---|
| Diseño | Desordenado | Organizado |
| Tipografía | Pequeña y poco legible | Clara y legible |
| Campos | Sin etiquetas permanentes | Etiquetas visibles |
| Validación | Insuficiente | Campos obligatorios |
| Mensajes | Solo en consola | Visibles en pantalla |
| Limpieza | Sin confirmación | Con confirmación |
| Talleres | Lista desordenada | Agrupados por categoría |
| Navegación | Sin foco visible | Foco visible |
| Botones | Sin jerarquía | Principal y secundario |

## Resultados de Lighthouse

Realicé dos auditorías utilizando las herramientas
de desarrollo de Google Chrome.

| Indicador | Primera auditoría | Segunda auditoría | Variación |
|---|---:|---:|---:|
| Rendimiento | 69 | 70 | +1 |
| Accesibilidad | 88 | 91 | +3 |
| Buenas prácticas | 96 | 96 | 0 |
| SEO | 91 | 100 | +9 |

La accesibilidad alcanzó 91 puntos, superando el
objetivo mínimo de 90 puntos establecido en la guía.

Lighthouse indicó que las extensiones del navegador
podían afectar los resultados de rendimiento.

## Pruebas funcionales

| Prueba realizada | Resultado |
|---|---|
| Inscripción con datos válidos | Correcto |
| Validación de campos vacíos | Correcto |
| Mensaje de inscripción exitosa | Correcto |
| Mensaje de error | Correcto |
| Identificación visual de campos incorrectos | Correcto |
| Confirmación antes de limpiar | Correcto |
| Cancelación de la limpieza | Correcto |
| Limpieza definitiva del formulario | Correcto |
| Visualización desde GitHub Pages | Correcto |

## Control de versiones

Durante el desarrollo utilicé Git para registrar
progresivamente las mejoras realizadas.

| Commit | Descripción |
|---|---|
| 5894f24 | Versión inicial del formulario |
| 960a625 | Aplicación de heurísticas de Nielsen |
| aefc54b | Mejora visual y accesibilidad mediante CSS |
| 04907af | Mejoras según auditoría Lighthouse |

## Observaciones

Durante el desarrollo identifiqué que una aplicación
puede funcionar técnicamente y, al mismo tiempo,
presentar problemas de usabilidad y accesibilidad.

La auditoría Lighthouse permitió identificar
oportunidades de mejora en la estructura HTML.

También observé que las extensiones de Chrome podían
influir en los resultados de rendimiento.

## Conclusiones

- La experiencia de usuario es fundamental para
  desarrollar aplicaciones fáciles de utilizar.

- Las heurísticas de Nielsen permiten identificar
  problemas y plantear soluciones concretas.

- Las leyes de Fitts, Hick y Miller ayudan a organizar
  los componentes y facilitar las decisiones.

- La accesibilidad debe considerarse desde el inicio
  del desarrollo de una interfaz.

- Lighthouse permite detectar oportunidades de mejora,
  aunque no reemplaza las pruebas manuales.

- Git y GitHub permiten registrar los cambios y
  publicar aplicaciones web de manera organizada.

## Reflexión personal

Este laboratorio me permitió comprender que desarrollar
una aplicación web no consiste únicamente en escribir
código que funcione, sino también en considerar las
necesidades de las personas que utilizarán la interfaz.

Al comparar el formulario original con el formulario
mejorado, pude observar cómo los cambios en el diseño,
la validación y la accesibilidad contribuyen a una
mejor experiencia de usuario.

Considero que los conocimientos adquiridos serán útiles
para desarrollar futuras aplicaciones web más claras,
funcionales y accesibles.

## Estado del proyecto

Formulario desarrollado y publicado en GitHub Pages.

Proyecto académico - TECSUP 2026.