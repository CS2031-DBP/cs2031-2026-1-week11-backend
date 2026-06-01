# CS2031 DBP — Week 11 Backend

Backend REST API construido con Spring Boot para el laboratorio de la semana 11 del curso **Desarrollo Basado en Plataformas (CS2031 - UTEC)**.

## Stack

- Java 21, Spring Boot 3.3.4, Spring Data JPA, H2 in-memory

## Arrancar

```bash
./mvnw spring-boot:run
```

Servidor en `http://localhost:8080`. Consola H2: `http://localhost:8080/h2-console`

## Endpoints

| Método | URL | Descripción |
|--------|-----|-------------|
| GET | /student | Listar estudiantes |
| GET | /student/{id} | Obtener estudiante |
| POST | /student | Crear estudiante |
| PUT | /student/{id} | Actualizar estudiante |
| DELETE | /student/{id} | Eliminar estudiante |
| GET | /student/{id}/courses | Cursos del estudiante |
| POST | /student/{studentId}/enroll/{courseId} | Matricular en curso |
| DELETE | /student/{studentId}/enroll/{courseId} | Desmatricular de curso |
| GET | /course | Listar cursos |
| GET | /course/{id} | Obtener curso |
| POST | /course | Crear curso |
| PUT | /course/{id} | Actualizar curso |
| DELETE | /course/{id} | Eliminar curso |
| POST | /auth/register | Registrar estudiante |

## Datos semilla

Al arrancar el servidor se crean automáticamente:
- 3 cursos (DBP, AED, Bases de Datos)
- 3 estudiantes (Ana, Carlos, Lucía)
