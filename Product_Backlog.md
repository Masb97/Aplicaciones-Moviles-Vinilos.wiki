# Backlog de producto

La wiki del proyecto contiene la descripción del backlog de producto, los puntos de historia de usuario, el listado de tareas y el diseño UX/UI. La aplicación será desarrollada en **Kotlin** en **Android Studio**, consumiendo un **backend ya provisto**.

## Historias de usuario y tareas

| ID | Historia de usuario | Puntos de historia | Tareas |
|----|---------------------|--------------------|--------|
| HU01 | Consultar catálogo de álbumes | 3 | - Crear la pantalla de listado de álbumes.<br>- Consumir el endpoint del catálogo de álbumes.<br>- Mapear la respuesta del backend a los modelos de la aplicación.<br>- Mostrar nombre, artista, portada e información resumida de cada álbum.<br>- Implementar estado de carga mientras se consulta la información.<br>- Implementar manejo de errores de red o respuesta inválida.<br>- Habilitar la navegación hacia el detalle del álbum seleccionado. |
| HU02 | Consultar la información detallada de un álbum | 5 | - Crear la pantalla de detalle de álbum.<br>- Recibir el identificador del álbum seleccionado.<br>- Consumir el endpoint de detalle de álbum.<br>- Mostrar nombre, artista, género, fecha, descripción y portada.<br>- Implementar estado de carga de la pantalla.<br>- Implementar manejo de errores cuando el servicio falle o no haya datos.<br>- Validar la navegación desde el catálogo hacia el detalle. |
| HU03 | Consultar el listado de artistas | 3  | - Crear la pantalla de listado de artistas.<br>- Consumir el endpoint de consulta de artistas.<br>- Mapear la respuesta del backend a los modelos de artista.<br>- Mostrar información resumida de cada artista.<br>- Implementar estado de carga y estado vacío.<br>- Implementar manejo de errores de consumo del servicio.<br>- Habilitar navegación hacia el detalle del artista seleccionado. |
| HU04 | Consultar la información detallada de un artista | 5  | - Crear la pantalla de detalle de artista.<br>- Recibir el identificador del artista seleccionado.<br>- Consumir el endpoint de detalle de artista.<br>- Mostrar información detallada del artista y datos asociados disponibles.<br>- Implementar estado de carga de la pantalla.<br>- Implementar manejo de errores de red o consulta.<br>- Validar la navegación desde el listado de artistas. |
| HU05 | Consultar listado de coleccionistas | 3 | - Crear la pantalla de listado de coleccionistas.<br>- Consumir el endpoint de consulta de coleccionistas.<br>- Mapear la respuesta del backend a los modelos correspondientes.<br>- Mostrar información resumida de cada coleccionista.<br>- Implementar estado de carga y manejo de errores.<br>- Habilitar navegación hacia el detalle del coleccionista seleccionado. |
| HU06 | Consultar la información detallada de coleccionista | 5 | - Crear la pantalla de detalle de coleccionista.<br>- Recibir el identificador del coleccionista seleccionado.<br>- Consumir el endpoint de detalle de coleccionista.<br>- Mostrar información completa y datos relacionados si están disponibles.<br>- Implementar estado de carga de la pantalla.<br>- Implementar manejo de errores cuando falle la consulta.<br>- Validar la navegación desde el listado hacia el detalle. |
| HU07 | Crear un álbum | 5 | - Crear la pantalla de creación de álbum.<br>- Diseñar e implementar el formulario de captura de datos.<br>- Identificar y validar los campos requeridos según el backend.<br>- Consumir el endpoint de creación de álbum.<br>- Mostrar mensaje de confirmación o error según el resultado.<br>- Limpiar el formulario o redirigir al usuario después de la creación. |
| HU10 | Agregar artistas favoritos | 5 | - Definir la pantalla o sección donde se realizará la acción.<br>- Implementar el componente para marcar un artista como favorito.<br>- Consumir el servicio del backend para asociar artistas favoritos.<br>- Reflejar el cambio en la interfaz de usuario.<br>- Evitar duplicados si la lógica del backend lo requiere.<br>- Manejar errores de red o rechazo de la operación.<br>- Mostrar retroalimentación visual al usuario. |

## Diseño UX/UI

La wiki incluye los diseños de las pantallas y flujos de usuario. Estos diseños orientan la implementación visual y la navegación de la aplicación.

[Link a figma con los diseños UX/UI](https://www.figma.com/design/dRnNe51XoIiQQdfoSYpAsg/html.to.design-%E2%80%94-by-%E2%80%B9div%E2%80%BARIOTS-%E2%80%94-Import-websites-to-Figma-designs--web-html-css---Community-?node-id=0-1&t=KceeTQ0BjwyRchQk-1)

### Pantallas contempladas
- Catálogo de álbumes.
- Detalle de álbum.
- Listado de artistas.
- Detalle de artista.
- Listado de coleccionistas.
- Detalle de coleccionista.
- Creación de álbum.
- Flujo para agregar artistas favoritos.

## Consideraciones técnicas

- Desarrollo en **Kotlin**.
- Implementación en **Android Studio**.
- Consumo de servicios REST del backend entregado.
- Manejo de estados de carga, éxito y error.
- Navegación entre pantallas.
- Ajuste visual según los lineamientos UX/UI definidos en la wiki.