# 🛸 Rick and Morty | Álbum de Colección

Aplicación web full-stack que simula un álbum físico de cromos coleccionables para explorar personajes del universo de *Rick and Morty*. Combina una interfaz interactiva con animación de cambio de página y un servidor en Python que actúa como proxy y formateador de datos.

## 🛠️ Tecnologías
* **Backend:** Python, FastAPI, HTTPX (peticiones asíncronas), Uvicorn.
* **Frontend:** HTML5, CSS3 (Grid Layout, perspectiva 3D y animaciones), JavaScript (ES6 / Fetch API).
* **API Externa:** [The Rick and Morty API](https://rickandmortyapi.com/).

## ⚙️ Funcionalidades
* **Álbum Interactivo:** Visualización en doble página con capacidad para 8 estampas por vista, botones de paginación y animación de paso de hoja.
* **Búsqueda en Tiempo Real (`GET /personajes/buscar`):** Filtra personajes por nombre desde la API externa, normalizando su ID (`#001`), imagen, especie, origen y estado vital con indicadores visuales de color (*Alive*, *Dead*, *unknown*).
* **Servidor Integrado (`GET /`):** FastAPI sirve directamente la interfaz `index.html` desde la misma ruta local.

## 🚀 Instalación y Ejecución

1. **Instalar dependencias:**
   ```bash
   pip install -r requeriments.txt
