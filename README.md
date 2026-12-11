<div align="center">

# 🗒️ API de Tareas · FastAPI + Docker

API REST para gestionar tareas con **FastAPI**, validación con **Pydantic** y
despliegue en **Docker**.

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Licencia](https://img.shields.io/badge/Licencia-MIT-22c55e?style=flat-square)](LICENSE)

**Autora:** María José Clavijo Rodríguez

</div>

---

## 📖 Descripción

Proyecto de práctica y portafolio: una API REST que implementa un **CRUD completo** de
tareas, con validación de datos, filtros y documentación automática. Las tareas se
almacenan **en memoria**, para concentrar el ejercicio en el diseño de endpoints, la
validación y el empaquetado con Docker.

---

## ✨ Funcionalidades

- Crear tareas con validación de longitud y prioridad.
- Listar todas las tareas y **filtrar** por estado y prioridad.
- Obtener una tarea por su `id`.
- Actualizar y eliminar tareas.
- Manejo personalizado de errores de validación (`422`).
- Ejemplos de petición en la documentación OpenAPI (`/docs`).

---

## 🧾 Modelo de datos

| Campo | Tipo | Reglas |
| :--- | :--- | :--- |
| `id` | `int` | Asignado automáticamente |
| `title` | `str` | Obligatorio, 3–300 caracteres |
| `description` | `str \| None` | Opcional, máximo 500 caracteres |
| `completed` | `bool` | Por defecto `false` |
| `priority` | `str` | `alta`, `media` o `baja` |

---

## 🔌 Endpoints

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `POST` | `/tasks` | Crea una tarea |
| `GET` | `/tasks` | Lista tareas (filtros `completed` y `priority`) |
| `GET` | `/tasks/{id}` | Obtiene una tarea por ID |
| `PUT` | `/tasks/{id}` | Actualiza una tarea |
| `DELETE` | `/tasks/{id}` | Elimina una tarea |

---

## 🚀 Uso

### Con Python

```bash
pip install -r requirements.txt
uvicorn ApiTareas:app --reload
```

Abre la documentación interactiva en <http://127.0.0.1:8000/docs>.

### Con Docker

```bash
docker build -t fastapi-tasks-api .
docker run -p 8000:8000 fastapi-tasks-api
```

### Ejemplo de petición

```bash
curl -X POST http://127.0.0.1:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Estudiar FastAPI","priority":"alta"}'
```

```json
{
  "title": "Estudiar FastAPI",
  "description": null,
  "completed": false,
  "priority": "alta",
  "id": 1
}
```

---

## 🗂️ Estructura

```
.
├── ApiTareas.py        # Aplicación FastAPI (modelos y endpoints)
├── Dockerfile          # Imagen basada en python:3.11-slim
├── requirements.txt    # fastapi, uvicorn, pydantic
└── README.md
```

---

## 🛠️ Stack

- Python 3.11
- FastAPI
- Pydantic
- Uvicorn
- Docker

---

## 👩‍💻 Autora

**María José Clavijo Rodríguez**

- 🐙 GitHub: [@MariaJ2004](https://github.com/MariaJ2004)
- 🌐 Portafolio: [mariaj2004.github.io](https://mariaj2004.github.io)
- 💼 LinkedIn: [María José Clavijo Rodríguez](https://www.linkedin.com/in/maria-jos%C3%A9-clavijo-rodriguez)

## 📄 Licencia

MIT.
