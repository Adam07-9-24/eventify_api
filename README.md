# Eventify API

## Descripción del proyecto

Eventify API es una API REST desarrollada con Django y Django REST Framework.

El proyecto permite administrar eventos y organizadores. Cada evento contiene información básica como nombre, fecha y ubicación. Además, cada evento está relacionado con un organizador, el cual contiene datos como nombre y contacto.

El CRUD del sistema se realiza exclusivamente mediante endpoints de Django REST Framework, sin utilizar Django Admin como interfaz de gestión.

---

## Tecnologías usadas

- Python
- Django
- Django REST Framework
- SQLite
- Git y GitHub
- Entorno virtual con venv

---

## Instrucciones para ejecutar el servidor

### 1. Clonar el repositorio

```bash
git clone https://github.com/Adam07-9-24/eventify_api.git
cd eventify_api
```

### 2. Crear el entorno virtual

```bash
python -m venv .venv
```

### 3. Activar el entorno virtual

En Windows:

```bash
.venv\Scripts\activate
```

### 4. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 5. Ejecutar migraciones

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Ejecutar el servidor

```bash
python manage.py runserver
```

El servidor se ejecutará en:

```txt
http://127.0.0.1:8000/
```

---

## Endpoints disponibles

### Eventos

| Método | Endpoint                          | Descripción                          |
| ------ | --------------------------------- | ------------------------------------ |
| GET    | `/api/eventos/`                   | Lista todos los eventos              |
| POST   | `/api/eventos/`                   | Crea un nuevo evento                 |
| GET    | `/api/eventos/{id}/`              | Obtiene un evento por ID             |
| PUT    | `/api/eventos/{id}/`              | Actualiza completamente un evento    |
| PATCH  | `/api/eventos/{id}/`              | Actualiza parcialmente un evento     |
| DELETE | `/api/eventos/{id}/`              | Elimina un evento                    |
| GET    | `/api/eventos/?search=Tecnología` | Busca eventos por nombre o ubicación |

### Organizadores

| Método | Endpoint                   | Descripción                            |
| ------ | -------------------------- | -------------------------------------- |
| GET    | `/api/organizadores/`      | Lista todos los organizadores          |
| POST   | `/api/organizadores/`      | Crea un nuevo organizador              |
| GET    | `/api/organizadores/{id}/` | Obtiene un organizador por ID          |
| PUT    | `/api/organizadores/{id}/` | Actualiza completamente un organizador |
| PATCH  | `/api/organizadores/{id}/` | Actualiza parcialmente un organizador  |
| DELETE | `/api/organizadores/{id}/` | Elimina un organizador                 |

---

## Ejemplos de uso

### Crear organizador

URL:

```txt
http://127.0.0.1:8000/api/organizadores/
```

Método:

```txt
POST
```

JSON:

```json
{
  "nombre": "Eventos Globales SAC",
  "contacto": "contacto@eventosglobales.com"
}
```

---

### Crear evento

URL:

```txt
http://127.0.0.1:8000/api/eventos/
```

Método:

```txt
POST
```

JSON:

```json
{
  "nombre": "Conferencia de Tecnología",
  "fecha": "2026-05-20",
  "ubicacion": "Lima, Perú",
  "organizador": 1
}
```

---

### Listar eventos

URL:

```txt
http://127.0.0.1:8000/api/eventos/
```

Método:

```txt
GET
```

---

### Buscar evento

URL:

```txt
http://127.0.0.1:8000/api/eventos/?search=Tecnología
```

Método:

```txt
GET
```

---

### Editar evento parcialmente

URL:

```txt
http://127.0.0.1:8000/api/eventos/1/
```

Método:

```txt
PATCH
```

JSON:

```json
{
  "ubicacion": "Auditorio Principal - Lima"
}
```

---

### Eliminar evento

URL:

```txt
http://127.0.0.1:8000/api/eventos/2/
```

Método:

```txt
DELETE
```

---

## Relación entre eventos y organizadores

Cada evento está relacionado con un organizador mediante una clave foránea.

Además, la respuesta del endpoint de eventos muestra el campo `organizador_nombre`, permitiendo visualizar directamente el nombre del organizador asociado.

Ejemplo:

```json
{
  "id": 1,
  "nombre": "Conferencia de Tecnología",
  "fecha": "2026-05-20",
  "ubicacion": "Lima, Perú",
  "organizador": 1,
  "organizador_nombre": "Eventos Globales SAC"
}
```

---

## Capturas de prueba

### Listado de eventos

![Listado de eventos](docs/img/listado-eventos.png)

### Creación de evento

![Creación de evento](docs/img/crear-evento.png)

### Búsqueda de evento

![Búsqueda de evento](docs/img/busqueda-evento.png)

### Relación evento-organizador

![Relación evento-organizador](docs/img/relacion-evento-organizador.png)

## Autor

Desarrollado por: Yefry Calderon
