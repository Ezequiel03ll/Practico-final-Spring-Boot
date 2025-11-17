
-----

# \# Trabajo Práctico Final - APIs REST con Spring Boot 🚀

## 📝 Descripción del proyecto

Este proyecto es una aplicación web desarrollada con **Java y Spring Boot** que permite gestionar productos dentro de un sistema de e-commerce básico.

Incluye funcionalidades CRUD completas (Crear, Listar, Actualizar, Eliminar) para productos, además de:

  * Filtro por **categoría**.
  * Actualización de **stock** de forma parcial (`PATCH`).

Utiliza una base de datos en memoria **(H2)** para facilitar pruebas y visualizar los cambios dinámicamente sin necesidad de una base de datos externa.

Está estructurado en capas (**controller, service, repository, model, dto**), aplica validaciones con **Bean Validation**, manejo global de excepciones y está completamente documentado con **Swagger/OpenAPI**. La API está diseñada para retornar respuestas claras y consistentes, utilizando códigos HTTP apropiados como **200, 201, 204, 400, 404 y 500**, según el resultado de cada operación.

-----

## ⚙️ Tecnologías utilizadas

  * **Java. Versión: 17**
  * **Spring Boot. Versión: 3.5.7**
  * **Spring Data JPA** (Persistencia)
  * **Gradle** (Gestor de dependencias)
  * **Lombok** (Para simplificar getters/setters/constructores)
  * **Springdoc OpenAPI** (Swagger UI para documentación)

Se hizo uso de **Spring Initializr** (`start.spring.io`) para crear la base del proyecto.

-----

## 🚀 Instrucciones para clonar y ejecutar el proyecto

1.  **Clonar el repositorio:**

    ```bash
    git clone https://github.com/MateoGut113/Tp-API-REST-con-Spring-Boot.git
    cd Tp-API-REST-con-Spring-Boot
    ```

2.  **Ejecutar el proyecto con Gradle:**

    ```bash
    ./gradlew bootRun
    ```

    O directamente desde el IDE (IntelliJ, VSCode, etc.) ejecutando la clase principal `ProductosApiApplication` ubicada en:
    `src/main/java/com/utn/productos_api/ProductosApiApplication.java`

-----

## 🌐 Tabla de Endpoints (API REST)

| Método | Ruta | Descripción | Código HTTP |
| :--- | :--- | :--- | :--- |
| **GET** | `/api/productos` | Listar todos los productos (opcionalmente con filtros) | `200` |
| **GET** | `/api/productos/{id}` | Obtener producto por ID | `200` / `404` |
| **GET** | `/api/productos/categoria/{categoria}` | Filtrar productos por categoría | `200` / `500` |
| **POST** | `/api/productos` | Crear nuevo producto (aplica validaciones) | `201` / `400` / `500` |
| **PUT** | `/api/productos/{id}` | Actualizar producto completo | `200` / `400` / `404` / `500` |
| **PATCH** | `/api/productos/{id}/stock` | Actualizar solo el stock | `200` / `400` / `404` / `500` |
| **DELETE** | `/api/productos/{id}` | Eliminar producto | `204` / `404` |

-----

## 📸 Capturas de pantalla de la Validación Final

Todas las capturas de pantalla de las pruebas de la API (Creación, Listado, Errores 400/404) y la consola H2 **se encuentran ubicadas en el directorio `capturas/`** en la raíz del proyecto.

Las imágenes demuestran la validación exitosa de los siguientes puntos:

  * Documentación completa de endpoints en Swagger UI.
  * Respuesta `201 CREATED` para la creación exitosa.
  * Respuesta `200 OK` para el listado de productos.
  * Manejo de errores `404 NOT FOUND` al buscar un ID inexistente.
  * Manejo de errores `400 BAD REQUEST` para fallos de validación.
  * Persistencia de datos en la **Consola H2**.

-----

## 🔗 Instrucciones para acceder a Swagger UI y consola H2

Asegurarse de que la aplicación esté corriendo (`./gradlew bootRun`).

### 📘 Swagger UI (Documentación Interactivo)

Abrir el navegador y acceder a:

`http://localhost:8080/swagger-ui/index.html`

### 🗄️ Consola H2 (Base de datos en memoria)

Acceder a:

`http://localhost:8080/h2-console`

Usar los siguientes datos de conexión (configurados en `src/main/resources/application.properties`):

  * **JDBC URL:** `jdbc:h2:mem:productosdb`
  * **Usuario:** `sa`
  * **Contraseña:** (dejar vacío)

Presionar "Connect" para visualizar la tabla y consultar los datos.

-----

## 💭 Conclusiones personales sobre lo aprendido

En lo personal este trabajo práctico me permitió:

  * Consolidar los fundamentos de Spring Boot aplicando **arquitectura en capas** (Controller, Service, Repository), visto en las actividades.
  * Implementar una **API REST** completa, integrando conceptos clave como **DTOs**, validaciones con **Bean Validation** y manejo global de excepciones.
  * Trabajar con **Spring Data JPA** y una base de datos en memoria **(H2)**, lo que me ayudó a comprender mejor el vínculo entre persistencia y el ciclo de vida de los datos.
  * Documentar la API con **Swagger/OpenAPI**, lo que da una visión más profesional sobre cómo presentar y probar servicios web.
  * Familiarizarme con mas gestiones de dependencias usando **Gradle**.

Finalmente, considero que este trabajo fue una excelente oportunidad para integrar múltiples conceptos y acercarme al desarrollo de aplicaciones reales con un enfoque mas profesional.
## 👤 nombre y legajo

**Nombre:** [Llampa Pablo]
**Comision:** [3k10]
**Legajo:** [50974]
-----

