# Clasificación de imágenes satelitales para la detección y cuantificación del área afectada por la inundación de Bahía Blanca (2025)

**Grupo 7** — Jessica Aquino, Pedro Cataño y Nicolás Caviglia

## Resumen del proyecto

Este repositorio contiene el flujo de trabajo completo para estimar la superficie inundada en el partido de Bahía Blanca (marzo de 2025) a partir de imágenes Sentinel-2 y Sentinel-1, comparando cinco estrategias de detección (NDWI/MNDWI, K-Means, Dynamic World, SAR y Random Forest) y su integración mediante operaciones lógicas. Incluye:

- `estrategia1_ndwi.ipynb`, `03_estrategia2_kmeans.ipynb`, `Deteccion_Inundacion_DynamicWorld.ipynb`, `Descarga_Sentinel1_SAR.ipynb`, `Clasificacion_RF_Inundacion.ipynb`: un notebook por cada estrategia de clasificación.
- `Union_Estrategias_Inundacion.ipynb`: alineación de máscaras y cálculo de unión, intersección y voto mayoritario.
- `final_poligonos_inundacion_2.gpkg`: polígonos de referencia utilizados como etiquetas para Random Forest.
- `requirements.txt`: dependencias del entorno Python.

# Configuración del entorno

Este proyecto utiliza un entorno virtual de Python y un archivo `requirements.txt` generado automáticamente a partir de las dependencias utilizadas en el código y en los notebooks.

## Requisitos previos

- Python instalado.
- PowerShell.
- `pip` disponible.

## Instalación

Abrir PowerShell en la carpeta raíz del proyecto y ejecutar los siguientes comandos.

### 1. Crear el entorno virtual

```powershell
python -m venv .venv
```

### 2. Activar el entorno virtual

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Instalar `pipreqs`

```powershell
pip install pipreqs
```

### 4. Generar el archivo `requirements.txt`

```powershell
pipreqs . --force --ignore .venv --encoding=utf-8 --scan-notebooks
```

Este comando analiza los archivos de Python y los notebooks del proyecto, ignora la carpeta del entorno virtual y genera o reemplaza el archivo `requirements.txt`.

### 5. Instalar las dependencias

```powershell
pip install -r requirements.txt
```

## Ejecución en una nueva computadora

Una vez que el archivo `requirements.txt` ya fue generado e incluido en el proyecto, solamente es necesario ejecutar:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```