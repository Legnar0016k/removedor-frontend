Removedor de Fondos Legnar v1.3

Este proyecto contiene el código fuente del cliente web (index.html) para la aplicación de remoción de fondos de imágenes, utilizando una API desplegada en Google Cloud Run. La aplicación permite a los usuarios subir una imagen, remover su fondo y, de manera opcional, aplicar un color mate sólido de fondo (ideal para fotos de documentos o carné) de forma instantánea.

Características

Cliente en un solo archivo: Todo el HTML, CSS (vía Tailwind CDN) y JavaScript está contenido en index.html.

Procesamiento Asíncrono: Utiliza un API de backend (Cloud Run) para realizar la tarea pesada.

Manejo de Cold Start: Implementa una función de "Warm-up" y lógica de reintentos con Exponential Backoff para gestionar la latencia inicial de Cloud Run.

Cambio de Fondo Instantáneo: Utiliza un Canvas y precarga de imágenes en memoria para que el cambio entre fondos de color sea instantáneo, sin latencia.

Estructura del Proyecto

Solo hay un archivo:

index.html: Contiene toda la interfaz de usuario y la lógica del cliente.

Configuración y Despliegue

Requisito Principal

Debes tener una API de remoción de fondos funcionando en Google Cloud Run.

El código del cliente depende de que el backend esté accesible en una URL específica y que acepte peticiones POST con un FormData que contenga el archivo bajo la clave 'file'.

1. Configurar la URL de la API

Abre el archivo index.html. En la sección de <script>, encontrarás la siguiente línea:

// *************************************************************************
// *** IMPORTANTE: REEMPLAZA ESTA URL CON LA URL DE TU SERVICIO CLOUD RUN ***
const API_URL = "[https://removedor-final-507905586748.us-central1.run.app/remover](https://removedor-final-507905586748.us-central1.run.app/remover)";
// *************************************************************************


Deberás reemplazar el valor de API_URL con la URL de tu propio servicio Cloud Run.

2. Despliegue

Dado que es un archivo estático de una sola página, tienes varias opciones de despliegue:

GitHub Pages: Sube el archivo index.html a un repositorio de GitHub y habilita GitHub Pages para servir el archivo directamente.

Firebase Hosting: Sube el archivo a un servicio de hosting estático como Firebase Hosting o Netlify.

Local: Simplemente abre el archivo index.html en tu navegador (file:///.../index.html).

Autor: Raúl Rangel