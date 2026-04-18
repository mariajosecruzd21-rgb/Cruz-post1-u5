# Cruz-post1-u5

## Descripción del Proyecto

Este proyecto es una API REST desarrollada con Spring Boot para la gestión de libros. Permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) sobre libros, así como buscar libros por palabra clave. Utiliza una base de datos H2 embebida para el almacenamiento de datos.

## Dependencias

El proyecto utiliza las siguientes dependencias principales:

- Spring Boot Starter Web: Para crear aplicaciones web RESTful.
- Spring Boot Starter Data JPA: Para el acceso a datos con JPA.
- Spring Boot Starter Validation: Para validación de datos.
- H2 Database: Base de datos embebida para desarrollo y pruebas.

## Instrucciones de Ejecución

### Prerrequisitos

- Java 17 o superior instalado.
- Maven instalado.

### Pasos para Ejecutar

1. Clona o descarga el proyecto.
2. Navega al directorio raíz del proyecto.
3. Ejecuta el comando: `mvn spring-boot:run`
4. La aplicación se iniciará en el puerto 8080 por defecto.

### Endpoints

- **Crear un libro**: `POST /api/libros`
- **Listar todos los libros**: `GET /api/libros`
- **Buscar por palabra**: `GET /api/libros/buscar?q=<palabra>`
- **Eliminar libro por ID**: `DELETE /api/libros/{id}`

### Capturas de Pantalla

#### Crear Libro
![Crear Libro](CrearLibro.png)

#### Listar Libros
![Listar Libros](ListarLibros.png)

#### Buscar por Palabra
![Buscar por Palabra](BuscarPorPalabra.png)

#### Eliminar Libro por ID
![Eliminar Libro por ID](EliminarLibroID.png)
