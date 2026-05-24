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

# **Detalle Arquitectónico por Historias de Usuario \- Sprint 2**

Esta sección detalla la arquitectura específica para las historias de usuario desarrolladas durante el Sprint 2, siguiendo de cerca el patrón MVVM, la inyección de repositorios y la estructura por *features*. 

## **8.3 HU02 Consultar detalle de un álbum**

**Objetivo:** Ver la información profunda (tracks, fecha de lanzamiento, descripción) de un álbum específico.

### **8.3.1 Diagrama de Componentes**

```mermaid
graph TD
    subgraph View [Capa de Vista]
        ADF[AlbumDetailFragment]
    end
    subgraph ViewModel [Capa de Presentación]
        ADVM[AlbumDetailViewModel]
    end
    subgraph Model [Capa de Datos]
        ARI[AlbumRepositoryImpl]
        AS[ApiService : ServiceAdapter]
    end

    ADF -- Observa UiState --> ADVM
    ADVM -- Llama suspend fun(id) --> ARI
    ARI -- Petición GET /albums/{id} --> AS
```

### **8.3.2 Diagrama de Paquetes**
```mermaid
flowchart TD
    subgraph com.movilesuniandes.vinilos
        
        subgraph core
            subgraph remote [core.remote]
                ApiService
                RetrofitClient
            end
        end
        
        subgraph features
            subgraph albums [features.albums]
                
                subgraph albums.view [view]
                    AlbumDetailFragment
                end
                
                subgraph albums.viewmodel [viewmodel]
                    AlbumDetailViewModel
                end
                
                subgraph albums.model [model]
                    AlbumRepositoryImpl
                    AlbumRepository
                    Album
                end
                
                albums.view -. "usa" .-> albums.viewmodel
                albums.viewmodel -. "usa" .-> albums.model
            end
        end
        
        albums.model -. "consume" .-> remote
    end
```
### **8.3.3 Diagrama de Clases**

```mermaid
classDiagram
    class AlbumDetailFragment {
        -viewModel: AlbumDetailViewModel
        +onViewCreated()
        -bindAlbum(album: Album)
    }
    class AlbumDetailViewModel {
        -repository: AlbumRepository
        +uiState: LiveData~AlbumDetailUiState~
        +loadAlbumDetail()
    }
    class AlbumRepository {
        <<interface>>
        +getAlbumDetail(id: Int): Album
    }
    class AlbumRepositoryImpl {
        -apiService: ApiService
        +getAlbumDetail(id: Int): Album
    }
    AlbumDetailFragment ..> AlbumDetailViewModel : observa
    AlbumDetailViewModel --> AlbumRepository : usa
    AlbumRepositoryImpl ..|> AlbumRepository : implementa
```
## **8.4 HU04 Consultar detalle de un artista**

**Objetivo:** Mostrar información detallada de un artista o banda, incluyendo sus fechas de creación/nacimiento.

### **8.4.1 Diagrama de Componentes**
```mermaid
graph TD
    subgraph View [Capa de Vista]
        ArDF[ArtistDetailFragment]
    end
    subgraph ViewModel [Capa de Presentación]
        ArDVM[ArtistDetailViewModel]
    end
    subgraph Model [Capa de Datos]
        ArRI[ArtistRepositoryImpl]
        AS[ApiService : ServiceAdapter]
    end

    ArDF -- Observa UiState --> ArDVM
    ArDVM -- Llama suspend fun(id, kind) --> ArRI
    ArRI -- Petición GET /musicians/{id} o /bands/{id} --> AS
```
### **8.4.2 Diagrama de Paquetes**
```mermaid
flowchart TD
    subgraph com.movilesuniandes.vinilos
        
        subgraph core
            subgraph remote [core.remote]
                ApiService
                RetrofitClient
            end
        end
        
        subgraph features
            subgraph artists [features.artists]
                
                subgraph artists.view [view]
                    ArtistDetailFragment
                end
                
                subgraph artists.viewmodel [viewmodel]
                    ArtistDetailViewModel
                end
                
                subgraph artists.model [model]
                    ArtistRepositoryImpl
                    ArtistRepository
                    Artist
                end
                
                artists.view -. "usa" .-> artists.viewmodel
                artists.viewmodel -. "usa" .-> artists.model
            end
        end
        
        artists.model -. "consume" .-> remote
    end
```

### **8.4.3 Diagrama de Clases**
```mermaid
classDiagram
    class ArtistDetailFragment {
        -viewModel: ArtistDetailViewModel
        +onViewCreated()
    }
    class ArtistDetailViewModel {
        -repository: ArtistRepository
        +uiState: LiveData~ArtistDetailUiState~
        +loadArtistDetail()
    }
    class ArtistRepository {
        <<interface>>
        +getArtistDetail(id: Int, kind: ArtistKind): Artist
    }
    class ArtistRepositoryImpl {
        -apiService: ApiService
        +getArtistDetail(id: Int, kind: ArtistKind): Artist
    }
    ArtistDetailFragment ..> ArtistDetailViewModel : observa
    ArtistDetailViewModel --> ArtistRepository : usa
    ArtistRepositoryImpl ..|> ArtistRepository : implementa
```

## **8.5 HU05 Consultar listado de coleccionistas**

**Objetivo:** Listar los usuarios que son coleccionistas de vinilos.

### **8.5.1 Diagrama de Componentes**
```mermaid
graph TD
    subgraph View [Capa de Vista]
        CLF[CollectorListFragment]
        CA[CollectorAdapter]
    end
    subgraph ViewModel [Capa de Presentación]
        CVM[CollectorViewModel]
    end
    subgraph Model [Capa de Datos]
        CRI[CollectorRepositoryImpl]
        AS[ApiService : ServiceAdapter]
    end

    CLF -- Observa LiveData --> CVM
    CLF -- Pasa datos --> CA
    CVM -- Llama suspend fun --> CRI
    CRI -- Petición GET /collectors --> AS
```

### **8.5.2 Diagrama de Paquetes**

```mermaid
flowchart TD
    subgraph com.movilesuniandes.vinilos
        
        subgraph core
            subgraph remote [core.remote]
                ApiService
                RetrofitClient
            end
        end
        
        subgraph features
            subgraph collector [features.collector]
                
                subgraph collector.view [view]
                    CollectorListFragment
                    CollectorAdapter
                end
                
                subgraph collector.viewmodel [viewmodel]
                    CollectorViewModel
                end
                
                subgraph collector.model [model]
                    CollectorRepositoryImpl
                    CollectorRepository
                    Collector
                end
                
                collector.view -. "usa" .-> collector.viewmodel
                collector.viewmodel -. "usa" .-> collector.model
            end
        end
        
        collector.model -. "consume" .-> remote
    end
```

### **8.5.3 Diagrama de Clases**
<img width="922" height="667" alt="Blank diagram - Page 1 (2)" src="https://github.com/user-attachments/assets/41459702-4f75-4702-a596-d10ea33102b7" />


# **Detalle Arquitectónico por Historias de Usuario Sprint 3**
Esta sección detalla la arquitectura específica para las historias de usuario desarrolladas durante el Sprint 3

## **8.6 HU06: Consultar la información detallada de coleccionista**

#### 8.6.1 Diagrama de Componentes
<img width="926" height="509" alt="Diagrama de Componentes HU06" src="https://github.com/user-attachments/assets/be2371a4-e6df-448b-8123-209b5314f7ef" />

#### 8.6.2 Diagrama de Paquetes
<img width="907" height="769" alt="Diagrama de Paquetes HU06" src="https://github.com/user-attachments/assets/33a7ea35-4331-4475-ae55-609fb424d370" />

#### 8.6.3 Diagrama de Clases
<img width="935" height="632" alt="Diagrama de Clases HU06" src="https://github.com/user-attachments/assets/29c21733-68ef-470a-a3cd-df4ace3ff4a3" />

## **8.7 HU07: Crear un álbum.**

#### 8.7.1 Diagrama de Componentes
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/205f2f3c-ec37-4079-bdb1-25f751f19bb7" />

#### 8.7.2 Diagrama de Paquetes
<img width="900" height="770" alt="image" src="https://github.com/user-attachments/assets/8a0bc624-5fe0-4ea4-9dad-352bb998989d" />

#### 8.7.3 Diagrama de Clases
<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/b18f3d1a-8c3c-48f6-80d9-2ced572422e7" />

## **8.8 HU10: Agregar artistas favoritos.**

#### 8.8.1 Diagrama de Componentes
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/52e46acb-3234-4e36-9d3b-48d3be00e5f8" />


#### 8.8.2 Diagrama de Paquetes
<img width="900" height="770" alt="image" src="https://github.com/user-attachments/assets/3bd6f178-75e3-48de-8ad7-99eba249b54f" />


#### 8.8.3 Diagrama de Clases
<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/12972ef6-b2fe-467b-8814-4c5c080e824e" />

