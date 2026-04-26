## 1. Visión General
### 1.1 Problema
La plataforma Vinilos actualmente solo cuenta con una versión web. Se requiere una aplicación móvil Android que permita a los usuarios consultar y gestionar información de álbumes, artistas y coleccionistas de forma eficiente y usable en dispositivos móviles.

### 1.2 Objetivo
Construir una aplicación móvil en Kotlin que:

* Consuma una API REST existente
* Replique funcionalidades clave del sistema web
* Ofrezca una experiencia optimizada para dispositivos móviles

## 2. Alcance Funcional

El alcance funcional del sistema está definido por las [historias de usuario](https://github.com/Masb97/Aplicaciones-Moviles-Vinilos/wiki/Backlog-de-producto) del proyecto.

## 3. Restricciones
El diseño de la solución está condicionado por las siguientes restricciones:

### Tecnológicas
* Uso de Kotlin como lenguaje de desarrollo
* Plataforma objetivo Android
* Integración con una [API REST](https://github.com/TheSoftwareDesignLab/BackVynils) existente
* Comunicación mediante HTTP
### De proceso
* Uso de GitFlow como modelo de ramas
* Uso obligatorio de Pull Requests
* Desarrollo iterativo en 8 semanas

## 4. Vista de Contexto
<img width="442" height="322" alt="Vista de contexto" src="https://github.com/user-attachments/assets/ed881162-ed86-4361-b62f-035d333f6939" />

## 5. Arquitectura de Alto Nivel

La aplicación está diseñada siguiendo el patrón **MVVM clásico (Model-View-ViewModel)**. La arquitectura se organiza en dos capas principales: Presentación (Views y ViewModels) y Modelo (Repository, API y cache). Este enfoque permite separar responsabilidades, facilitar las pruebas unitarias y mantener una solución simple y mantenible.

Adicionalmente, la solución incorpora principios de **Clean Architecture**, promoviendo una separación clara de responsabilidades y un bajo acoplamiento entre componentes.

<img width="631" height="399" alt="Arquitectura de Alto Nivel" src="https://github.com/user-attachments/assets/7fa3fd9f-20cf-443d-a0db-c64e56e24c7b" />

## 6. Decisiones Arquitectónicas

* **Uso de MVVM clásico:** Permite separar la UI de la lógica de presentación, delegando la gestión del estado al ViewModel
* **Adopción de  Clean Architecture:** Favorece el desacoplamiento y la organización del código mediante separación de responsabilidades
* **Repository Pattern:** Centraliza el acceso a datos y abstrae las fuentes (API REST y cache local)
* **Consumo de API mediante Retrofit:** Facilita integración con servicios REST
* **Uso de DTO + Mappers:** Evita acoplamiento con contratos del backend

## 7. Organización del Código

La aplicación se organiza por features, donde cada funcionalidad agrupa sus componentes siguiendo MVVM clásico. Esto facilita la modularidad, el trabajo en equipo y mantiene coherencia con los principios de Clean Architecture.

```
├── features/
│   ├── albums/
│   │   ├── view/
│   │   ├── viewmodel/
│   │   └── model/
│   │
│   ├── artists/
│   │   ├── view/
│   │   ├── viewmodel/
│   │   └── model/
│   │
│   ├── collectors/
│   │   ├── view/
│   │   ├── viewmodel/
│   │   └── model/
│
├── core/
│   ├── network/
│   ├── cache/
│   └── utils/ 
```

## 8. Detalle Arquitectónico por Historias de Usuario

En esta sección se presentan los diagramas de arquitectura asociados a las historias de usuario. Estos diagramas permiten evidenciar la trazabilidad entre los requerimientos funcionales y la solución implementada, así como la aplicación del patrón MVVM en cada funcionalidad.

### 8.1 HU01 – Consultar catálogo de álbumes
Permite al usuario visualizar el listado de álbumes disponibles en la aplicación.

#### 8.1.1 Diagrama de Componentes
<img width="940" height="458" alt="Diagrama de Componentes HU01" src="https://github.com/user-attachments/assets/eca04b86-3b62-47d3-b8f1-acefbf135493" />

<img width="1115" height="637" alt="Screenshot 2026-04-25 at 7 26 50 PM" src="https://github.com/user-attachments/assets/d9b3fae6-4c10-4721-b5a8-45eca448c9ac" />


#### 8.1.2 Diagrama de Paquetes
<img width="741" height="429" alt="Diagrama de Paquetes HU01" src="https://github.com/user-attachments/assets/21e6143b-381b-4ea1-b3d9-295c9c2dd945" />

#### 8.1.3 Diagrama de Clases
(Incluir diagrama)

### 8.2 HU03 – Consultar listado de artistas
Permite al usuario visualizar el listado de artistas registrados en el sistema.

#### 8.2.1 Diagrama de Componentes
(Incluir diagrama)

#### 8.2.2 Diagrama de Paquetes
<img width="741" height="429" alt="Diagrama de Paquetes HU01" src="https://github.com/user-attachments/assets/21e6143b-381b-4ea1-b3d9-295c9c2dd945" />

#### 8.2.3 Diagrama de Clases
(Incluir diagrama)