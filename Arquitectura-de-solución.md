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

<img width="887" height="545" alt="Arquitectura de Alto Nivel" src="https://github.com/user-attachments/assets/a077d677-fe47-4623-9bc1-3f4f829e4cae" />
 
## 6. Decisiones Arquitectónicas

* **Uso de MVVM clásico:** Permite separar la UI de la lógica de presentación, delegando la gestión del estado al ViewModel
* **Adopción de  Clean Architecture:** Favorece el desacoplamiento y la organización del código mediante separación de responsabilidades
* **Repository Pattern:** Centraliza el acceso a datos y abstrae las fuentes (API REST y cache local)
* **Consumo de API mediante Retrofit:** Facilita integración con servicios REST
* **Uso de DTO + Mappers:** Evita acoplamiento con contratos del backend
* **Patrón FragmentFactory:** Para mocks en Espresso, intercepta la construcción del Fragment para inyectar un repositorio fake sin modificar código de producción

## 7. Organización del Código

La aplicación se organiza por features, donde cada funcionalidad agrupa sus componentes siguiendo MVVM clásico. Esto facilita la modularidad, el trabajo en equipo y mantiene coherencia con los principios de Clean Architecture.

* ```core/``` — Componentes compartidos: Contiene todo lo que no pertenece a ninguna historia de usuario en particular, pero que múltiples features necesitan para funcionar.

* ```features/``` — Funcionalidades de negocio: Cada carpeta dentro de features/ representa una capacidad visible para el usuario, alineada directamente con una historia de usuario del backlog. Su estructura interna es siempre la misma, siguiendo MVVM:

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
<img width="873" height="425" alt="Diagrama de Componentes HU01" src="https://github.com/user-attachments/assets/c9728bf5-de37-4b69-bbd6-50ac47036946" />

#### 8.1.2 Diagrama de Paquetes
<img width="905" height="514" alt="Diagrama de Paquetes HU01" src="https://github.com/user-attachments/assets/00ee1054-28cf-4cdc-a06a-cbe0efdf562a" />

#### 8.1.3 Diagrama de Clases
<img width="922" height="677" alt="Diagrama de Clases HU01" src="https://github.com/user-attachments/assets/33db37f1-f3ce-467e-a0ec-7a9a4759638e" />

### 8.2 HU03 – Consultar listado de artistas
Permite al usuario visualizar el listado de artistas registrados en el sistema.

#### 8.2.1 Diagrama de Componentes
<img width="924" height="534" alt="Diagrama de Componentes HU03" src="https://github.com/user-attachments/assets/d4048894-b16a-41d2-a69c-00eeaa3a4073" />

#### 8.2.2 Diagrama de Paquetes
<img width="905" height="514" alt="Diagrama de Paquetes HU03" src="https://github.com/user-attachments/assets/aecd5bf0-1ca4-4239-ae99-c1b8b2c2252f" />

#### 8.2.3 Diagrama de Clases
<img width="922" height="609" alt="Diagrama de Clases HU03" src="https://github.com/user-attachments/assets/f4ecbde8-7f2f-4cb2-b2b5-9777ab258055" />

Here is a simple flow chart:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

