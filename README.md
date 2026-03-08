
# API de Extracción de Información con FastAPI

## Descripción
Este proyecto implementa una API RESTdesarrollada con FastAPI que permite analizar texto y extraer información estructurada automáticamente.

La API recibe un texto y un dominio de contexto, procesa el contenido y devuelve datos relevantes como resumen, entidades identificadas, acciones detectadas y un nivel de confianza del análisis.

---

## Funcionalidades

La API realiza las siguientes tareas:

- Generar un **resumen del texto**
- Detectar **entidades importantes**
  - Personas
  - Organizaciones
  - Fechas
  - Ubicaciones
- Identificar **acciones relevantes**
- Calcular un **nivel de confianza del análisis**
- Indicar si el texto requiere **aclaraciones adicionales**

La respuesta se entrega en formato **JSON estructurado**.

---

## Tecnologías utilizadas

Este proyecto utiliza las siguientes tecnologías:

- Python
- FastAPI
- Uvicorn
- Pydantic
- Modelos de lenguaje para análisis de texto

---


## Requisitos

Antes de ejecutar el proyecto es necesario tener instalado:

- Python 3.10 o superior

- pip

## Instalación
1. Clonar el repositorio o descargar el proyecto

2. Instalar dependencias:
```bash
pip install fastapi uvicorn
```
## Ejecutar el proyecto
Para iniciar el servidor API ejecutar en la terminal:
```bash
uvicorn main:app --reload
```

Luego abrir el navegador en:
http://127.0.0.1:8000/docs

Ahí se podrá probar la API utilizando la interfaz interactiva de Swagger.

## Endpoint disponible
### POST /extract
Este endpoint recibe un texto y devuelve información estructurada.

### Request (ejemplo)

```bash
{
  "text": "Hay una reunión la próxima semana para revisar el proyecto. Necesitamos decidir el lugar y quién presentará.",
  "domain": "universidad"
}

```
### Response (ejemplo)

 ```bash
{
  "summary": "Se menciona una reunión para revisar un proyecto la próxima semana, pero faltan detalles clave como fecha exacta, lugar y responsable de presentación.",
  "entities": [
    { "name": "la próxima semana", "type": "DATE" }
  ],
  "actions": [],
  "confidence": 0.42,
  "needs_clarification": true,
  "clarifying_questions": [
    "¿Cuál es la fecha y hora exacta de la reunión?",
    "¿Dónde será la reunión (lugar o enlace si es virtual)?",
    "¿Quién será la persona encargada de presentar?"
  ]
}
 ```
