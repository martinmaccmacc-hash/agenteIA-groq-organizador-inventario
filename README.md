# Inventory Agent

Agente de inteligencia artificial para organizar el inventario de un comercio mediante lenguaje natural. El proyecto utiliza Groq para interpretar las solicitudes del usuario y ejecutar acciones sobre una API construida con FastAPI.

Actualmente funciona como una aplicación de consola y sirve como base para una futura aplicación web de gestión de stock.

## Demo conceptual

El usuario puede escribir solicitudes como:


- ¿Qué productos tienen poco stock?
- Agregá 20 bolsas de café arábica
- Registrá una salida de 3 paquetes de vasos térmicos
- ¿Cuánto stock queda de leche de avena?


El agente decide qué herramienta utilizar, consulta o modifica el inventario y responde con el resultado. Las conversaciones y las llamadas a herramientas se registran en `conversation_log.csv`.

## Funcionalidades

- Consulta de todos los productos del inventario.
- Creación de nuevos productos con nombre, cantidad y unidad de medida.
- Registro de entradas y salidas de stock mediante incrementos positivos o negativos.
- Detección de productos por debajo de un umbral de stock.
- Validación para impedir cantidades negativas y productos duplicados.
- API REST con FastAPI.
- Integración con modelos compatibles con la API de OpenAI mediante Groq.
- Registro básico de eventos de la conversación y de las herramientas utilizadas.

## Arquitectura

```text
Usuario
	|
	v
agent.py  --->  Groq
	|
	v
FastAPI (api/app.py)
	|
	v
products.csv
```

### Componentes principales

- `agent.py`: ejecuta el ciclo conversacional, mantiene la memoria de la sesión, llama a Groq y ejecuta las herramientas del agente.
- `api/app.py`: expone los endpoints para consultar y actualizar el inventario.
- `products.csv`: almacenamiento local utilizado por la API en esta primera versión.
- `conversation_log.csv`: historial de eventos de la interacción.
- `main.py`: archivo de ejemplo heredado de la plantilla inicial de Python; no es el punto de entrada del agente.

## Requisitos

- Python 3.10 o superior.
- Una API key de Groq.
- Las dependencias indicadas en la sección de instalación.

## Instalación

Cloná el repositorio y entrá en su carpeta:

```bash
git clone https://github.com/martinmaccmacc-hash/agenteIA-groq-organizador-inventario.git
cd inventory-agent
```

Creá y activá un entorno virtual:

```bash
python -m venv myenv
```

En Windows PowerShell:

```powershell
myenv\Scripts\Activate.ps1
```

Instalá las dependencias:

```bash
pip install fastapi uvicorn openai python-dotenv
```

## Configuración

Creá un archivo `.env` en la raíz del proyecto:

```env
GROQ_API_KEY=tu_api_key_de_groq
GROQ_MODEL=openai/gpt-oss-20b
```

No publiques el archivo `.env` ni compartas la API key. Se recomienda agregar `.env` al archivo `.gitignore` antes de subir el proyecto a GitHub.

## Ejecución

Abrí una terminal y levantá la API:

```bash
uvicorn api.app:app --reload
```

En otra terminal, con el entorno virtual activado, iniciá el agente:

```bash
python agent.py
```

La API quedará disponible en `http://127.0.0.1:8000`. FastAPI también genera documentación interactiva en `http://127.0.0.1:8000/docs`.

Para finalizar el agente de consola, escribí `salir`, `exit` o `quit`.

## Endpoints disponibles

| Método | Endpoint | Descripción |
| --- | --- | --- |
| `GET` | `/inventory` | Lista todos los productos. |
| `POST` | `/inventory` | Crea un producto nuevo. |
| `PATCH` | `/inventory/{product_id}` | Suma o resta stock de un producto. |
| `GET` | `/inventory/alerts?threshold=10` | Devuelve productos por debajo del umbral. |

## Próxima evolución: aplicación web

El proyecto ya cuenta con una separación inicial entre el agente y la API, por lo que puede evolucionar hacia una solución web sin rehacer la lógica principal.

La hoja de ruta propuesta es:

1. Convertir el ciclo de consola de `agent.py` en un servicio reutilizable.
2. Agregar un endpoint como `POST /chat` para recibir mensajes desde un frontend.
3. Crear una interfaz web con tabla de inventario, alertas, formularios y chat.
4. Reemplazar el archivo CSV por una base de datos y una capa de persistencia más robusta.
5. Incorporar autenticación, autorización, sesiones por usuario y auditoría.
6. Agregar tests automatizados, manejo de errores y despliegue en la nube.


## Puntos de interes del proyecto:

- Integración de un LLM con herramientas funcionales.
- Diseño de un flujo de tool calling para ejecutar acciones reales.
- Desarrollo de una API REST con FastAPI y modelos Pydantic.
- Validación de reglas de negocio para operaciones de inventario.
- Persistencia inicial en archivos CSV.
- Registro de conversaciones y trazabilidad de acciones del agente.
- Diseño de una arquitectura preparada para una futura interfaz web.

Es un prototipo educativo y funcional. Para un entorno productivo sería necesario incorporar una base de datos, autenticación, pruebas automatizadas, control de concurrencia y una estrategia segura de configuración y despliegue.

## Estado del proyecto

`Prototipo funcional - interfaz de consola`

La API de inventario está disponible y el agente puede consultar, crear productos, actualizar stock y generar alertas utilizando lenguaje natural. La interfaz web forma parte de la evolución planificada del proyecto.


Este proyecto se publica con fines de portfolio. 
