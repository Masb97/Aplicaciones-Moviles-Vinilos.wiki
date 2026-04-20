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

## 4. Arquitectura de Alto Nivel

La aplicación está diseñada siguiendo el patrón MVVM (Model-View-ViewModel) con separación estricta en tres capas: Presentación, Dominio y Datos. Este diseño garantiza que cada capa tenga una única responsabilidad, facilite las pruebas unitarias y permita escalar el proyecto de forma ordenada.

<img width="862" height="645" alt="Arquitectura de Alto Nivel" src="https://github.com/user-attachments/assets/81b84352-10e9-45a8-9833-f19625265f95" />

## 5. Vista de Contexto
<img width="442" height="322" alt="Vista de contexto" src="https://github.com/user-attachments/assets/ed881162-ed86-4361-b62f-035d333f6939" />


