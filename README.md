# 🧠 API de Detección y Segmentación de Tumores Cerebrales
**Proyecto:** `Brain_MRI_Analysis_API`

Esta aplicación web permite analizar imágenes de resonancia magnética **(MRI)** y aplicar modelos de inteligencia artificial para detectar y segmentar tumores cerebrales.
El sistema está desarrollado con **Django** e integra procesamiento de datos, entrenamiento de redes neuronales convolucionales (CNN) y **visualización automática de métricas y resultados**.

---

## 🚀 Descripción General

La API automatiza el flujo completo de análisis y entrenamiento en imágenes médicas:

1. **Carga y preprocesamiento de datos** desde el dataset Brain_MRI (archivos .csv y rutas de imágenes).

2. **Entrenamiento de un modelo AlexNet** para clasificación de tumores cerebrales (detección de presencia o ausencia).

3. **Entrenamiento de un modelo ResUNet** para segmentación y localización precisa del área tumoral.

4. **Evaluación automática del desempeño** de ambos modelos con métricas como accuracy, matriz de confusión y reportes de clasificación.

5. **Generación de gráficas y resultados visuales**, incluyendo:

  * Pérdidas de entrenamiento y validación.

 * Precisión por épocas.

 * Comparaciones visuales entre la máscara real y la predicha por la IA.

6. **Exportación de resultados** en formato de imagen (.png) dentro de la carpeta /static/plots/.

El resultado es una plataforma integral de diagnóstico asistido por IA, enfocada en la detección automática y segmentación médica de tumores cerebrales a partir de imágenes MRI.
---

## ⚙️ Requisitos Previos

Antes de iniciar el proyecto, asegúrate de tener instalados los siguientes componentes:

- **Python 3.8+**
- **pip** (administrador de paquetes de Python)
- **Git** *(opcional, para clonar el repositorio)*

---

## 📦 Instalación

### 1️⃣ Clonar el repositorio
```bash
git clone https://github.com/Jesusnm21/API_Deteccion_De_Tumores.git
cd brain_api

```

### 2️⃣ Crear y activar entorno virtual

```bash
python -m venv venv
source venv/bin/activate       # Linux / macOS
venv\Scripts\activate          # Windows
```
### 3️⃣ Instalar dependencias
```bash
pip install -r requirements.txt
```
### 4️⃣ Ejecutar el servidor de desarrollo
```bash
python manage.py runserver 0.0.0.0:8000
```
El sistema estará disponible en:
🔗 http://127.0.0.1:8000/

(o en tu dirección local configurada)

### 🧪 Prueba de Funcionamiento

- Abre tu navegador en http://localhost:8000/.

- En la interfaz principal, selecciona y carga un archivo CSV (por ejemplo, data_mask.csv) que contenga las rutas de las imágenes de resonancia magnética cerebral y sus máscaras correspondientes. [Dataset Utilizado](https://drive.google.com/drive/folders/1XVkRuSvtyj-4sWz8OBnsPhsD-C6zncnU?usp=drive_link)

**Nota:** cambiar ruta del dataset en el archvio brain_models.py

- Haz clic en “Ejecutar modelo”.
- La aplicación:

  * Cargará y validará los datos del dataset.

- Entrenará dos modelos:

  * 🧠 AlexNet (clasificación: detectar si existe o no un tumor).

  * 🩻 ResUNet (segmentación: localizar el área del tumor).

Una vez finalizado el proceso, la interfaz mostrará los resultados automáticos:

### 📂 Estructura del Proyecto
```bash
📂 Malware_Feature_Selection_API/
 ┣ 📂 brain_api/                     # Configuración principal de Django
 ┃ ┣ __init__.py
 ┃ ┣ asgi.py
 ┃ ┣ settings.py                    # Configuraciones del proyecto (apps, BD, middleware, etc.)
 ┃ ┣ urls.py                        # Enrutamiento global de la API
 ┃ ┗ wsgi.py                        # Configuración para despliegue (Gunicorn, uWSGI, etc.)
 ┃
 ┣ 📂 models_api/                   # Aplicación principal de la API
 ┃ ┣ __init__.py
 ┃ ┣ admin.py                       # Registro de modelos en el panel de administración
 ┃ ┣ apps.py                        # Configuración de la app
 ┃ ┣ brain_models.py                # Módulo con lógica de modelos predictivos y análisis
 ┃ ┣ models.py                      # Definición de modelos de base de datos
 ┃ ┣ tests.py                       # Pruebas unitarias
 ┃ ┣ urls.py                        # Rutas específicas de la API
 ┃ ┣ utilities.py                   # Funciones auxiliares (procesamiento de datos, métricas, etc.)
 ┃ ┣ views.py                       # Controladores de vistas y lógica de endpoints
 ┃ ┣ 📂 migrations/                 # Migraciones de base de datos
 ┃ ┣ 📂 static/                     # Archivos estáticos (JS, CSS, imágenes)
 ┃ ┗ 📂 templates/                  # Plantillas HTML para la interfaz
 ┃
 ┣ 📜 manage.py                     # Script principal de administración de Django
 ┣ 📜 requirements.txt              # Dependencias del entorno
 ┣ 📜 README.md                     # Documentación del proyecto
 ┗ 📜 db.sqlite3                    # Base de datos local
                # Script de administración Django

```
### 💡 Características Principales

1. **🧠 Comparación Inteligente de Modelos:**
Evalúa y compara automáticamente el rendimiento de AlexNet y ResUNet sobre un conjunto de datos de segmentación cerebral.

2. **📊 Visualización Dinámica de Resultados:**
Presenta métricas clave (precisión, tiempo de entrenamiento y modelo ganador) junto con gráficas interactivas generadas por la API.

3. **⚙️ Integración Automática con la API Django:**
La interfaz envía una petición POST al endpoint /run_alexnet/, el cual procesa los modelos, genera las gráficas (.png) y retorna los resultados en formato JSON.

4. **🎨 Interfaz Moderna y Responsiva:**
Desarrollada con Tailwind CSS, ofrece una experiencia visual limpia, con animaciones suaves, efectos futuristas y compatibilidad con pantallas móviles y de escritorio.

5. **📁 Organización Clara del Proyecto:**
Estructura modular en Django (brain_api + models_api), separando lógica de entrenamiento, vistas, utilidades y visualización de resultados.

6. **📈 Gráficas Comparativas Incluidas:**
El sistema muestra automáticamente los siguientes resultados:

 * alexnet_accuracy_plot.png

 * alexnet_loss_plot.png

 * alexnet_confusion_matrix.png

 * resunet_accuracy_plot.png

 * resunet_loss_plot.png

 * resunet_comparacion_visual.png

7. **🔍 Interacción Visual Avanzada:**
La imagen comparativa de ResUNet puede ampliarse mediante un sistema de popup interactivo, facilitando el análisis visual de los resultados.

8. **🚀 Ejecución con un Solo Clic:**
Al presionar el botón “Ejecutar Modelos”, la interfaz lanza el entrenamiento, activa una animación de carga y muestra los resultados una vez finalizado el proceso.


### 👨‍💻 Autor

Desarrollado por: Jesús Navarrete Martínez

Proyecto: 🧠 API de Detección y Segmentación de Tumores Cerebrales
Licencia: MIT


📘 “Reducir dimensiones no significa perder información, sino descubrir lo esencial que hace que los datos hablen.”
