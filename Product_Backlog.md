# Backlog de producto

La wiki del proyecto contiene la descripción del backlog de producto, los puntos de historia de usuario, el listado de tareas y el diseño UX/UI. La aplicación será desarrollada en **Kotlin** en **Android Studio**, consumiendo un **backend ya provisto**.

## Historias de usuario y tareas

| ID | Historia de usuario | Puntos | Tareas | Mockup |
|----|---------------------|:------:|--------|:------:|
| **HU01** | Consultar catálogo de álbumes | 3 | - Crear pantalla de listado.<br>- Consumir endpoint de catálogo.<br>- Mostrar nombre, artista y portada.<br>- Implementar estados de carga/error.<br>- Navegación al detalle. | <img width="300" alt="image" src="https://github.com/user-attachments/assets/43c09a2b-d78f-4f18-be2b-85442fbc1a3f" /> |
| **HU02** | Detalle de un álbum | 5 | - Crear pantalla de detalle.<br>- Consumir endpoint de detalle.<br>- Mostrar género, fecha y descripción.<br>- Validar navegación desde catálogo. | <img width="300" alt="image" src="https://github.com/user-attachments/assets/08064685-3684-48f7-b903-f41a7d6ace71" /> |
| **HU03** | Listado de artistas | 3 | - Crear pantalla de artistas.<br>- Consumir endpoint de consulta.<br>- Mapear modelos de artista.<br>- Habilitar navegación al detalle. | <img width="300" alt="image" src="https://github.com/user-attachments/assets/be359f32-8ac0-4107-a5e1-2af846b8a499" /> |
| **HU04** | Detalle de un artista | 5 | - Crear pantalla de detalle de artista.<br>- Recibir ID y consultar endpoint.<br>- Mostrar info detallada y asociados.<br>- Validar navegación. | <img width="300" alt="image" src="https://github.com/user-attachments/assets/8b4d0dab-d285-4571-9a74-b153bf8ae2b5" /> |
| **HU05** | Listado de coleccionistas | 3 | - Crear pantalla de coleccionistas.<br>- Consumir endpoint de consulta.<br>- Mostrar información resumida.<br>- Implementar manejo de errores. | <img width="300" alt="image" src="https://github.com/user-attachments/assets/db379479-eb98-470f-aa76-4f75fe398e05" /> |
| **HU06** | Detalle de coleccionista | 5 | - Crear pantalla de detalle.<br>- Consumir endpoint de detalle.<br>- Mostrar información completa.<br>- Validar navegación. | <<img width="300" alt="image" src="https://github.com/user-attachments/assets/064f3732-6f1f-41bf-9b65-a0912e614c07" /> |
| **HU07** | Crear un álbum | 5 | - Crear pantalla de creación.<br>- Implementar formulario y validaciones.<br>- Consumir endpoint POST.<br>- Feedback de confirmación/error. | <img width="300" alt="image" src="https://github.com/user-attachments/assets/769619a6-209b-4e95-8fc4-594267097440" /> |
| **HU10** | Agregar artistas favoritos | 5 | - Implementar componente de favorito.<br>- Consumir servicio de asociación.<br>- Reflejar cambio en UI.<br>- Manejar errores de red. | <img width="300" alt="image" src="https://github.com/user-attachments/assets/8a5ed45a-5e3b-4fe4-a914-d344501fdb42" /> |

---

## Diseño UX/UI

Los prototipos de alta fidelidad y la definición de componentes se encuentran en el siguiente enlace:

> 🔗 **[Enlace al proyecto en Figma / Herramienta de Diseño](https://www.figma.com/design/dRnNe51XoIiQQdfoSYpAsg/Albumes-Mockups?node-id=0-1&t=CbrYtRW9GZcgraps-1)**

### Componentes Globales
* **Header:** Barra de navegación superior fija (Fixed Top).
* **Navigation:** Menú de navegación principal fijo en la base (Fixed Bottom).
* **Estados:** Definición de vistas para *Loading*, *Empty State* y *Error*.

---

## Consideraciones técnicas

- Desarrollo en **Kotlin**.
- Implementación en **Android Studio**.
- Consumo de servicios REST del backend entregado.
- Manejo de estados de carga, éxito y error.
- Navegación entre pantallas.
- Ajuste visual según los lineamientos UX/UI definidos en la wiki.