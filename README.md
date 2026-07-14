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
