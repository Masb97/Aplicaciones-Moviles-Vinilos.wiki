# Backlog de producto

La wiki del proyecto contiene la descripción del backlog de producto, los puntos de historia de usuario, el listado de tareas y el diseño UX/UI. La aplicación será desarrollada en **Kotlin** en **Android Studio**, consumiendo un **backend ya provisto**.

## Historias de usuario

| ID | Historia de usuario | Puntos de historia |
|----|---------------------|--------------------|
| HU01 | Consultar catálogo de álbumes | Definido en la wiki |
| HU02 | Consultar la información detallada de un álbum | Definido en la wiki |
| HU03 | Consultar el listado de artistas | Definido en la wiki |
| HU04 | Consultar la información detallada de un artista | Definido en la wiki |
| HU05 | Consultar listado de coleccionistas | Definido en la wiki |
| HU06 | Consultar la información detallada de coleccionista | Definido en la wiki |
| HU07 | Crear un álbum | Definido en la wiki |
| HU10 | Agregar artistas favoritos | Definido en la wiki |

## Listado de tareas

| ID | Historia de usuario | Puntos de historia | Tareas |
|----|---------------------|--------------------|--------|
| HU01 | Consultar catálogo de álbumes | Definido en la wiki | Crear pantalla de listado de álbumes; consumir endpoint del catálogo; mapear respuesta del backend; mostrar nombre, artista, portada e información resumida; implementar estado de carga y manejo de errores; habilitar navegación al detalle del álbum. |
| HU02 | Consultar la información detallada de un álbum | Definido en la wiki | Crear pantalla de detalle de álbum; recibir el identificador del álbum; consumir endpoint de detalle; mostrar nombre, artista, género, fecha, descripción y portada; implementar estado de carga y manejo de errores; validar navegación desde el catálogo. |
| HU03 | Consultar el listado de artistas | Definido en la wiki | Crear pantalla de listado de artistas; consumir endpoint de artistas; mapear datos recibidos; mostrar información resumida; implementar estado de carga, estado vacío y manejo de errores; habilitar navegación al detalle del artista. |
| HU04 | Consultar la información detallada de un artista | Definido en la wiki | Crear pantalla de detalle de artista; recibir el identificador del artista; consumir endpoint de detalle; mostrar información detallada e información asociada disponible; implementar estado de carga y manejo de errores; validar navegación desde el listado. |
| HU05 | Consultar listado de coleccionistas | Definido en la wiki | Crear pantalla de listado de coleccionistas; consumir endpoint correspondiente; mapear respuesta del backend; mostrar información resumida; implementar estado de carga y manejo de errores; habilitar navegación al detalle del coleccionista. |
| HU06 | Consultar la información detallada de coleccionista | Definido en la wiki | Crear pantalla de detalle de coleccionista; recibir el identificador; consumir endpoint de detalle; mostrar información completa y datos asociados si existen; implementar estado de carga y manejo de errores; validar navegación desde el listado. |
| HU07 | Crear un álbum | Definido en la wiki | Crear pantalla de formulario; definir campos requeridos; implementar validaciones en cliente; consumir endpoint de creación; mostrar confirmación o mensaje de error; limpiar formulario o redirigir después del registro. |
| HU10 | Agregar artistas favoritos | Definido en la wiki | Definir la pantalla o sección donde se agregan favoritos; implementar componente para marcar artista favorito; consumir servicio de asociación con el backend; reflejar cambios en la interfaz; evitar duplicados si aplica; manejar errores y confirmar operación al usuario. |

## Diseño UX/UI

La wiki incluye los diseños de las pantallas y flujos de usuario. Estos diseños orientan la implementación visual y la navegación de la aplicación.

### Pantallas contempladas
- Catálogo de álbumes.
- Detalle de álbum.
- Listado de artistas.
- Detalle de artista.
- Listado de coleccionistas.
- Detalle de coleccionista.
- Creación de álbum.
- Flujo de agregar artistas favoritos.

## Consideraciones técnicas

- Desarrollo en **Kotlin**.
- Implementación en **Android Studio**.
- Consumo de servicios REST del backend entregado.
- Manejo de estados de carga, éxito y error.
- Navegación entre pantallas.
- Ajuste visual según los lineamientos UX/UI definidos en la wiki.