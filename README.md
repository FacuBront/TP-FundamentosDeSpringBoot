# Gestor de Tareas - Fundamentos de Spring Boot

Este proyecto es el Trabajo Práctico de la materia **Programación III** de la Tecnicatura Universitaria en Programación de la UTN.

El objetivo es construir una aplicación simple de gestión de tareas (To-Do List) para aplicar los conceptos fundamentales de **Spring Boot**.

-   **Alumno:** Facundo Bront
-   **Legajo:** 52608

---

## Descripción del Proyecto

La aplicación es un **CRUD** (Crear, Leer, Actualizar, Borrar) de tareas que funciona íntegramente en memoria, sin necesidad de una base de datos externa.

El foco principal del trabajo es demostrar el uso profesional de los siguientes pilares de Spring:

* **Inyección de Dependencias (IoC):** Se utiliza la inyección por constructor para desacoplar los componentes.
* **Estereotipos:** Se utilizan `@Service` para la lógica de negocio y `@Repository` para la capa de acceso a datos (simulada).
* **Configuración Externa (`.properties`):** La aplicación se configura usando archivos `application.properties`, inyectando valores con `@Value`.
* **Gestión de Perfiles (`@Profile`):** La aplicación tiene dos comportamientos distintos según el perfil activo (`dev` o `prod`), cargando configuraciones diferentes y beans condicionales.

---

## Tecnologías Utilizadas

* **Java 17**
* **Spring Boot 3.5.7**
* **Maven** (Gestor de dependencias)
* **Lombok** (Para reducir código boilerplate en modelos)

---

## Cómo Cambiar entre Perfiles (dev/prod)

Este proyecto utiliza perfiles de Spring para gestionar diferentes configuraciones. El perfil activo se define en el archivo:

`src/main/resources/application.properties`

Para cambiar el perfil, simplemente modificá la siguiente línea:

```properties
# Cambia "dev" por "prod" para activar el modo producción
spring.profiles.active=dev
```
* `spring.profiles.active=dev` (Desarrollo): 

    * Carga application-dev.properties. 

    * Límite máximo de tareas: 10 (ejemplo). 

    * Muestra estadísticas: true. 

    * Logging: DEBUG. 

    * Mensajes de bienvenida/despedida detallados (MensajeDevService).


* `spring.profiles.active=prod` (Producción): 

    * Carga application-prod.properties. 

    * Límite máximo de tareas: 1000 (ejemplo). 

    * Muestra estadísticas: false. 

    * Logging: ERROR. 

    * Mensajes de bienvenida/despedida simples (MensajeProdService).

---

## Capturas de Pantalla de la Consola

A continuación se muestran los resultados de la ejecución con ambos perfiles.

1. **Perfil `dev` (Desarrollo)**

    En esta ejecución se observa el saludo de bienvenida de desarrollo, el nivel de log en `DEBUG`, la configuración de `max-tareas` baja (ej. 10) y el comportamiento correspondiente (ej. estadísticas visibles).

    ![img.png](img.png)
    ![img_1.png](img_1.png)

2. Perfil `prod` (Producción)
   En esta ejecución se observa el saludo conciso de producción, el log limpio (solo `ERROR`), la configuración de `max-tareas` alta (ej. 1000) y las estadísticas desactivadas.

   ![img_2.png](img_2.png)
   ![img_3.png](img_3.png)
