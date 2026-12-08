# Movies — Análisis de películas

## 1. Descripción del proyecto

Este proyecto tiene como objetivo analizar un conjunto de datos de películas de MovieLens utilizando Python y Pandas, ampliar la información mediante la API de TMDB y generar resúmenes en español utilizando inteligencia artificial con Google Gemini.

## 2. Tecnologías utilizadas

- Python 3.10
- Pandas
- Jupyter Notebook
- Visual Studio Code
- Git y GitHub
- API de TMDB
- API de Google Gemini
- Python-dotenv

## 3. Estructura del proyecto

```text
project_movies/
├── Datas/
│   ├── movies.csv
│   ├── links.csv
│   ├── ratings.csv
│   └── tags.csv
├── parte1.ipynb
├── parte2.ipynb
├── parte3.ipynb
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## 4. Instalación y configuración

### 4.1. Clonar el repositorio

```bash
git clone https://github.com/alegogasolutions/project_movies.git
cd project_movies
```

### 4.2. Crear un entorno virtual

```powershell
python -m venv .venv
```

Activar el entorno virtual en Windows mediante PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4.3. Instalar las dependencias

```powershell
python -m pip install -r requirements.txt
```

## 5. Configuración de las claves API

Crear un archivo `.env` a partir de la plantilla proporcionada:

```powershell
Copy-Item .env.example .env
```

Completar las variables del archivo `.env` con las credenciales correspondientes:

```dotenv
TMDB_READ_ACCESS_TOKEN=tu_token_de_tmdb
GEMINI_API_KEY=tu_clave_de_gemini
```

### Obtener el token de TMDB

1. Crear una cuenta en https://www.themoviedb.org/.
2. Acceder a https://www.themoviedb.org/settings/api.
3. Obtener el API Read Access Token.
4. Introducirlo en la variable `TMDB_READ_ACCESS_TOKEN`.

### Obtener la clave de Gemini

1. Acceder a https://aistudio.google.com/apikey.
2. Crear una clave API.
3. Introducirla en la variable `GEMINI_API_KEY`.

El archivo `.env` contiene información privada y está excluido del repositorio mediante `.gitignore`. No se deben publicar las credenciales en GitHub.

## 6. Orden de ejecución

Abrir el proyecto en Visual Studio Code, seleccionar el kernel correspondiente al entorno virtual `.venv` y ejecutar los notebooks desde la carpeta raíz del proyecto en el siguiente orden:

### Parte 1 — Análisis de datos con Pandas

Archivo: `parte1.ipynb`

- Carga y exploración de los archivos CSV.
- Limpieza y transformación de datos.
- Extracción del año de estreno.
- Unión de películas, valoraciones y etiquetas.
- Análisis y agregación de datos.
- Resolución de las diez preguntas del ejercicio.

### Parte 2 — Integración con TMDB

Archivo: `parte2.ipynb`

- Conexión con la API de TMDB.
- Selección de diez películas.
- Obtención de las sinopsis originales.
- Obtención de las páginas web oficiales disponibles.
- Control de los códigos de estado HTTP.

### Parte 3 — Inteligencia artificial con Gemini

Archivo: `parte3.ipynb`

- Recuperación de información mediante TMDB.
- Conexión con Google Gemini.
- Generación de resúmenes en español mediante el modelo `gemini-flash-lite-latest`.
- Gestión de errores y reintentos.
- Visualización de las tres primeras películas con su sinopsis original y su resumen en español.

## 7. Gestión de errores

El proyecto incorpora mecanismos para gestionar errores de las APIs externas:

- HTTP 401: revisar las credenciales de acceso.
- HTTP 429: límite de uso de la API alcanzado.
- HTTP 503: servicio temporalmente no disponible.
- HTTP 504: tiempo de espera agotado.

En Gemini se realizan hasta tres intentos ante errores 503 y 504. Si se alcanza el límite de uso con un error 429, se detiene el procesamiento y se conservan los resúmenes generados durante la sesión.

Algunas películas pueden no disponer de página web oficial en TMDB.

## 8. Control de versiones

El proyecto utiliza Git y GitHub para gestionar el desarrollo mediante ramas:

- `main`: versión principal del proyecto.
- `develop`: rama de integración.
- `feature/*`: desarrollo de funcionalidades.
- `fix/*`: correcciones y mejoras.

Las nuevas modificaciones deben integrarse en `develop` antes de incorporarse a `main` mediante Pull Requests.

## 9. Resultados

- Corrección de la extracción del año, identificando 13 películas sin año.
- Conservación de 100.836 valoraciones y 3.683 etiquetas mediante uniones de datos.
- Recuperación de información de diez películas mediante TMDB.
- Generación satisfactoria de diez resúmenes en español mediante Gemini.

## 10. Autor

Alejandro García.
