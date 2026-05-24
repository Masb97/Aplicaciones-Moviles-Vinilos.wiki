## 1. Objetivo del sprint
Implementar funcionalidades de detalle de coleccionistas, creación de álbumes y gestión de artistas favoritos.

## 2. Reflexión de la estimación del Sprint 2

El equipo logró ejecutar el 100% de los puntos comprometidos para el sprint 2, cerrando las tres historias de usuario en su totalidad. La estimación inicial resultó acertada en términos de alcance: ninguna historia requirió re-estimación ni fue descartada durante el sprint.

Sin embargo, el análisis de la distribución semanal revela una inconsistencia entre la estimación y el ritmo de ejecución real. Con 13 puntos distribuidos en dos semanas, la velocidad esperada era de aproximadamente 6-7 puntos por semana. En la práctica, el equipo completó únicamente 4 puntos durante la primera semana (HU05 completa + avance parcial), concentrando los 9 puntos restantes en la segunda semana.

La estimación en puntos fue correcta, el equipo tiene capacidad para entregar 13 puntos en dos semanas. El área de mejora no está en cuánto se estima sino en cómo se distribuye y secuencia el trabajo dentro del sprint. Para la iteración 3, el equipo se compromete a:

* Definir el diseño arquitectónico al inicio del sprint antes de cualquier implementación
* Completar al menos el 50% de los puntos comprometidos durante la primera semana
* Validar artefactos de entrega de forma continua y no al cierre del sprint

## 3. Revisión de velocidad - BurnDown Chart Sprint 2

El equipo completó puntos comprometidos para el sprint 2, cumpliendo con la meta establecida en la planeación. Sin embargo, la distribución del trabajo no fue uniforme: 

<img width="697" height="397" alt="BurnDown Chart Sprint 2" src="https://github.com/user-attachments/assets/2394c73c-1c63-46e9-a9fc-022ca1f6435d" />

* Durante la primera semana se entregaron 4 de los 13 puntos (31%), quedando por encima de la línea ideal, lo que indica una carga de trabajo concentrada en la segunda semana. 

* En la semana 2 el equipo aceleró el ritmo completando los 9 puntos restantes (69%), logrando cerrar el sprint en cero.

Si bien el resultado final fue satisfactorio, la acumulación de entregas en la segunda semana representa un riesgo para la calidad y genera presión innecesaria sobre el equipo.

## 4. HU seleccionadas

* [HU06: Consultar la información detallada de coleccionista](https://github.com/users/Masb97/projects/2/views/1?pane=issue&itemId=170267674&issue=Masb97%7CAplicaciones-Moviles-Vinilos%7C7)
* [HU07: Crear un álbum](https://github.com/users/Masb97/projects/2/views/1?pane=issue&itemId=170267812&issue=Masb97%7CAplicaciones-Moviles-Vinilos%7C8)
* [HU10: Agregar artistas favoritos](https://github.com/users/Masb97/projects/2/views/1?pane=issue&itemId=170267866&issue=Masb97%7CAplicaciones-Moviles-Vinilos%7C9)

## 5. Documentación Diseño / Arquitectura
* [Arquitectura de solución](https://github.com/Masb97/Aplicaciones-Moviles-Vinilos/wiki/Arquitectura-de-soluci%C3%B3n)
* [Detalle Arquitectónico por Historias de Usuario](https://github.com/Masb97/Aplicaciones-Moviles-Vinilos/wiki/Arquitectura-de-soluci%C3%B3n#detalle-arquitect%C3%B3nico-por-historias-de-usuario-sprint-3)

## 6. Estrategia de pruebas
Se propone la siguiente estrategia de pruebas para el desarrollo del sprint 3. [Estrategia de pruebas - Sprint 3](https://uniandes-my.sharepoint.com/:b:/g/personal/m_solerb_uniandes_edu_co/IQAWe8rG2iqETrHqaoNWqnv3AYe5sfIKHdG9msV1l5VpT7E?e=f3cd0a)
## 7. Artefactos de pruebas
Se tienen los siguientes artefactos de pruebas para el desarrollo del sprint 3 junto con sus evidencias. [Artefactos de pruebas - Sprint 3](https://uniandes-my.sharepoint.com/:b:/g/personal/m_solerb_uniandes_edu_co/IQALkqaKzO3RQKGZsPkSbwHQAYbe7NRA5XwWoBuimPYSGhs?e=65nTe5)
## 8. Micro-optimizaciones realizadas
### Reporte Lint:
<img width="852" height="568" alt="image" src="https://github.com/user-attachments/assets/655a4f6e-7d80-403b-b869-6d91d5a8b400" />

### Resumen de cambios realizados

- **Mejoramos la actualización de favoritos en la lista de artistas**  
  Reemplazamos la llamada general que invalidaba todo el `RecyclerView` por una actualización dirigida únicamente a los ítems cuyo estado de favorito cambió. Con esto evitamos redraws innecesarios y mejoramos el rendimiento.  
  **Archivo:** `ArtistAdapter.kt`

- **Agregamos soporte de payloads en el Adapter**  
  Añadimos soporte a `onBindViewHolder(..., payloads)` y una función `updateFavorite(...)` en el `ViewHolder` para actualizar únicamente la UI relacionada con el estado de favorito, como el icono, el color y la descripción accesible, cuando corresponde.  
  **Archivo:** `ArtistAdapter.kt`

- **Eliminamos un background redundante para evitar overdraw**  
  Quitamos el atributo `android:background="@color/white"` del layout raíz de la pantalla de artistas, ya que el tema de la aplicación ya se encarga de pintar el fondo. Esto reduce la sobrecarga de dibujo u overdraw.  
  **Archivo:** `fragment_artist_list.xml`

- **Suprimimos la advertencia de vector muy largo en el logo**  
  El vector del logo de la toolbar contiene una ruta muy grande. Decidimos no rasterizarlo ni simplificarlo para mantener la gráfica original, por lo que añadimos una supresión de Lint con `tools:ignore="VectorPath"` para silenciar la advertencia.  
  **Archivo:** `ic_toolbar_logo.xml`

- **Eliminamos un drawable no usado**  
  Borramos el archivo `bg_filter_button.xml` porque no tenía referencias en el código fuente. Con esto eliminamos un recurso innecesario que generaba advertencias.  
  **Archivo eliminado:** `app/src/main/res/drawable/bg_filter_button.xml`

- **Eliminamos strings no usados**  
  Quitamos varias entradas de `strings.xml` que la herramienta Lint marcaba como no usadas, incluyendo algunas relacionadas con la pantalla de creación y un subtítulo duplicado. Esto ayuda a mantener más limpios los recursos del proyecto.  
  **Archivo:** `strings.xml`

- **Evitamos llamadas a APIs superiores al minSdk**  
  Reemplazamos el uso de `java.time` por `Calendar` y `SimpleDateFormat` para evitar errores de Lint relacionados con el nivel mínimo de API, sin necesidad de activar desugaring. Este cambio aplica al parseo, comparación y generación de fechas.  
  **Archivos:** `AlbumCreateViewModel.kt`, `CreateAlbumFragment.kt`

- **Mejoramos la compatibilidad en la obtención de colores**  
  Reemplazamos `resources.getColor(..., null)` por `ContextCompat.getColor(requireContext(), ...)` para evitar dependencias de API 23 y mantener compatibilidad con versiones anteriores.  
  **Archivo:** `ArtistDetailFragment.kt`

- **Usamos `app:tint` en lugar de `android:tint`**  
  Cambiamos `android:tint` por `app:tint` donde correspondía, cumpliendo la regla de AppCompat y evitando advertencias de compatibilidad en Lint.  
  **Archivos:** `fragment_create_album.xml`, `item_collector.xml`

### Cambios de accesibilidad implementados

- **Optimización de la actualización de favoritos en la lista de artistas**  
  Se sustituyó la actualización completa del `RecyclerView` por una actualización puntual de los elementos cuyo estado de favorito cambió. Esto reduce redibujos innecesarios y mejora el rendimiento de la interfaz.  
  Archivo: `ArtistAdapter.kt`  

- **Implementación de payloads en el adaptador**  
  Se incorporó soporte para `onBindViewHolder(..., payloads)` con el fin de refrescar únicamente la parte visual asociada al estado de favorito, incluyendo ícono, color y descripción accesible cuando aplica.  
  Archivo: `ArtistAdapter.kt`  

- **Eliminación de un fondo redundante para reducir overdraw**  
  Se retiró un `background` innecesario en la pantalla de artistas, ya que el tema de la aplicación ya define el fondo visual. Con ello se reduce la sobrecarga de dibujo y se mejora la eficiencia de renderizado.  
  Archivo: `fragment_artist_list.xml`

- **Mejora del contraste y la jerarquía visual en pantallas de detalle**  
  Se ajustaron colores, tamaños tipográficos y estilos de texto para fortalecer la legibilidad de títulos, descripciones y etiquetas, favoreciendo una lectura más clara y consistente.  
  Archivo: `fragment_artist_detail.xml`

- **Inclusión de descripciones accesibles en imágenes y acciones relevantes**  
  Se agregaron `contentDescription` y textos de apoyo para componentes visuales e interactivos, facilitando la navegación mediante lectores de pantalla.  
  Archivo: `strings.xml`

- **Mejora del área táctil de controles interactivos**  
  Se incrementó el tamaño mínimo de interacción en elementos clave, especialmente en favoritos y botones, para hacer la interfaz más cómoda y accesible al tacto.  
  Archivo: `item_artist.xml`

- **Uso de scrim para mejorar la legibilidad sobre fondos complejos**  
  Se añadió un degradado de apoyo que evita que el texto se mezcle con imágenes o fondos visualmente cargados, mejorando la claridad del contenido.  
  Archivo: `scrim_bottom.xml`

- **Revisión de formularios y listas para mejorar consistencia semántica**  
  Se ajustaron formularios, listas y tarjetas para reforzar el orden visual, la claridad de los campos y la coherencia semántica de los elementos en pantalla.  
  Archivo: `fragment_create_album.xml`

## 9. Prácticas usadas para mejorar consumo de memoria, evitar ANRs y mejorar accesibilidad

Este resumen reúne los cambios implementados en el proyecto relacionados con memoria, prevención de ANRs, accesibilidad, uso de dispatchers, uso de DTOs y micro-optimizaciones atendidas a partir de Lint.

### Coroutines y Dispatchers

Se usa `viewModelScope` en `AlbumCreateViewModel` para manejar las operaciones iniciadas desde el ViewModel, manteniendo la lógica asíncrona asociada a su ciclo de vida.

Además, el acceso a red y disco se ejecuta con `withContext(Dispatchers.IO)` en el repositorio de álbumes, evitando que este trabajo se realice directamente en el hilo principal.

### Uso de DTOs

Se incorporó el uso de DTOs para separar los modelos usados en la comunicación con la API de los modelos utilizados internamente por la aplicación.

Esto permite mantener una capa de transformación más clara entre los datos recibidos desde red y las entidades que consume la UI, reduciendo el acoplamiento entre la estructura de la API y la lógica de presentación.

El uso de DTOs también ayuda a controlar mejor qué información se transporta entre capas, evitando exponer datos innecesarios y facilitando futuras modificaciones en los contratos de red sin afectar directamente la interfaz.

### Validación de UI y manejo de errores

En el formulario de creación de álbum se implementó validación por campo usando `TextInputLayout.error`, lo que permite mostrar errores directamente sobre el campo correspondiente.

La validación principal se realiza desde `AlbumCreateViewModel`, donde se procesan reglas ligeras y se retorna un `ValidationError` para que la UI lo represente sin mezclar responsabilidades.

### Memoria y gestión de recursos

Para las listas se usa `ListAdapter` junto con `DiffUtil`, reduciendo actualizaciones innecesarias en el `RecyclerView` y minimizando rebinds.

También se usa Coil para la carga de imágenes, aprovechando placeholders, manejo de error, crossfade, redimensionado y caché provistos por la librería.

### Accesibilidad

Se agregaron y ajustaron `contentDescription` y descripciones de acciones, por ejemplo en el toggle de favoritos y en imágenes relevantes del formulario.

También se atendieron advertencias de accesibilidad reportadas por Lint, especialmente relacionadas con imágenes o elementos visuales sin descripción.

### Estabilidad en pruebas

Se añadieron helpers de Espresso como `waitForView()` para esperar vistas y reducir condiciones de carrera en pruebas E2E.

También se implementó un matcher para validar errores en `TextInputLayout`, lo que permite comprobar correctamente los mensajes mostrados en formularios.

Para evitar dependencias frágiles por reflection, se agregaron helpers públicos de prueba en `FavoritesStore`, como `setFavoritesForTest` y `clearFavoritesForTest`. Estos permiten preparar y limpiar el estado de favoritos de forma más controlada.

Además, algunas pruebas limpian inputs y cierran el teclado antes de ejecutar acciones críticas, reduciendo flakiness en escenarios de formulario.

### Micro-optimizaciones y limpieza detectada por Lint

Se aplicaron correcciones relacionadas con accesibilidad, recursos e imports detectadas por Lint.

También se mantuvo el trabajo de los observers de `LiveData` lo más ligero posible, usando `viewLifecycleOwner` y delegando operaciones de I/O a los repositorios.

En `ArtistAdapter` se usan `ListAdapter`, `DiffUtil` y payloads como `PAYLOAD_FAVORITE` para realizar actualizaciones parciales del estado de favorito, reduciendo redraws innecesarios.

## 10. Reporte del perfilamiento de la app
### CPU profiler
<img width="1820" height="500" alt="image" src="https://github.com/user-attachments/assets/0d7ed267-f64d-48cf-90af-d9726f0bf536" />  

### Memory usage

<img width="1820" height="500" alt="image" src="https://github.com/user-attachments/assets/71b545fa-3917-418e-88df-a15d02d498c7" />  
<img width="1820" height="500" alt="image" src="https://github.com/user-attachments/assets/932fee97-d6ce-495d-a11d-b3b4a874882b" />  

## 11. Reporte de análisis de accesibilidad de la app
### Reporte Lint accesibilidad

<img width="1200" height="170" alt="image" src="https://github.com/user-attachments/assets/9160b10a-20b5-4cea-a433-6273ab1b9513" />

### App test de accesibilidad:

[Reporte antes de cambios](https://uniandes-my.sharepoint.com/:f:/g/personal/m_solerb_uniandes_edu_co/IgC7Gv5Y_IB5RoYr1Q98JKR3AY-VEz_a5mOTcxuPsqQdlHM?e=5t14qP)  
[Reporte después de cambios-1](https://uniandes-my.sharepoint.com/:f:/g/personal/m_solerb_uniandes_edu_co/IgBEN5ElMtWkRJGytWwomzYeAZDUb-kFtzAw9osv0vhlzuY?e=RJzend)  
[Reporte después de cambios-2](https://uniandes-my.sharepoint.com/:f:/g/personal/m_solerb_uniandes_edu_co/IgD8S0xSsLRvSbz6LfpXQaaZAZy5O1f_FZIZJqDUo1pPEtA?e=wjKIFm)  
[Cambios implementados](https://github.com/Masb97/Aplicaciones-Moviles-Vinilos/wiki/Sprint-3#cambios-de-accesibilidad-implementados)
## 12. Pruebas de reconocimiento
### Monkey testing en adb
[Reporte](https://uniandes-my.sharepoint.com/:b:/g/personal/m_solerb_uniandes_edu_co/IQAJyBIkEGTbRqNp3jrJnYjgAd57LijvCU26RSqiZ9jT464?e=6t0JfQ)
###  Pruebas en Firebase
[Reporte de pruebas](https://github.com/Masb97/Aplicaciones-Moviles-Vinilos/tree/2d6a6fc7033af82bc0b0bded4656df0404b056e1/resultados_exploratorias_sistematicas)
## 13. Repositorio
Se acordó crear el [Repositorio](https://github.com/Masb97/Aplicaciones-Moviles-Vinilos) del proyecto y organizarlo siguiendo GitFlow, con la siguiente estructura mínima de ramas:

* main / releases para versiones liberables
* develop para integración
* feature/ para implementación de funcionalidades.
## 14. APK Actualizado
A continuación, una versión funcional de la aplicación está disponible para descarga.

[Descargar APK](https://github.com/Masb97/Aplicaciones-Moviles-Vinilos/tree/main/app/release/app-release.apk)

## 15. Readme
[Ver Readme](https://github.com/Masb97/Aplicaciones-Moviles-Vinilos#vinilos---aplicaciones-m%C3%B3viles-uniandes)

## 16. Actas de reunión
* [Acta reunión Sprint 3 - Semana 1](https://uniandes-my.sharepoint.com/:b:/g/personal/p_camargoj_uniandes_edu_co/IQCjbMA7YTG1T6FaqFofyTvDAU62Ev7RoZ5mzh1w_AZpTiY)
* [Acta reunión Sprint 3 (Seguimiento) - Semana 2](https://uniandes-my.sharepoint.com/:b:/g/personal/p_camargoj_uniandes_edu_co/IQAq42Wl-p3hTJ4vedwRAU6rASnAt81Ywek1sS36a47GlpM)

## 17. Retrospectiva
### Retrospectiva Sprint 2
Se hizo retrospectiva por medio de la metodología estrella de mar [Estrella de mar](https://miro.com/welcomeonboard/Y0xjR3l6QVpYQ2RXQW9RWnV3N1VxTlJRTVVlZEpORko4amRHSFRDUEFkQUJDUzFjTm5KajN4dFZEd2dUQk5XRTVlckJSUU9Lbm5Na3g0dmluaXVDdEhwVHBXNEJ0Sll5R3pQMEtSMjI3Uy9IY0NiZm1tMWs4QW5tSk9MUEF5YmpnbHpza3F6REdEcmNpNEFOMmJXWXBBPT0hdjE=?share_link_id=409405721262)

## ¿Qué hicimos bien?

Durante el sprint el equipo mantuvo una comunicación fluida y constante, lo que permitió resolver dudas, desbloquear tareas de forma oportuna y avanzar de manera coordinada. Además, la integración de código se realizó de forma ordenada y sin conflictos mayores, evidenciando un buen uso de GitFlow, manejo adecuado de ramas y disciplina en la creación y revisión de Pull Requests.

## ¿Por mejorar?

Durante el sprint identificamos que el orden de ejecución no fue el más adecuado, ya que se priorizó la implementación antes de tener completamente definido el diseño arquitectónico. Esto generó reprocesos y algunas decisiones técnicas tuvieron que ser revisadas durante el desarrollo. Adicionalmente, la validación de los artefactos de entrega, URLs y estrategia de pruebas no se realizó con suficiente anticipación, lo que ocasionó errores al momento de la entrega final. También se evidenció que, aunque la aplicación aplica buenas prácticas para evitar ANRs, aún hay oportunidades de mejora en el uso de dispatchers para llamadas de red y en la incorporación de microoptimizaciones.

## ¿Qué vamos a incluir?

- Iniciar el sprint con la definición del diseño arquitectónico antes de comenzar la implementación, para asegurar que el desarrollo sea coherente con la arquitectura desde el inicio.
- Validar con mayor anticipación los artefactos de entrega, URLs, evidencias y estrategia de pruebas, evitando cierres de sprint bajo presión.
- Revisar el uso de dispatchers en llamadas de red y considerar microoptimizaciones que mejoren el desempeño general de la aplicación.