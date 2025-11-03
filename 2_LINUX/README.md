# Entornos virtuales de Python en Linux

## 1) Crear un entorno virtual de Python

Crear el entorno virtual con el nombre **miEntorno**

```console
python3 -m venv miEntorno
```

Ingresar al entorno

```console
source miEntorno/bin/activate
```

Actualizar el pip

```console
python -m pip install --upgrade pip
```

Salir del entorno virtual

```console
deactivate
```

> Usar **pip list** para listar las librerias actuales usadas en el entorno virtual.

<div align="center">
    <img src="./img/img_1.png" alt="drawing" width="600"/>
    <p> Figura 1. Creación del entorno virtual </p>
</div>

Visualizar el contenido de los archivos y carpetas instaladas en el entorno virtual. 

```console
tree -L 2
```

<div align="center">
    <img src="./img/img_2.png" alt="drawing" width="600"/>
    <p> Figura 2. Diagrama de la estructura del entorno virtual.</p>
</div>

## 2) Instalar librerias

Instalar la última versión de una libreria de Python con pip.

```console
pip install numpy
```

<div align="center">
    <img src="./img/img_3.png" alt="drawing" width="600"/>
    <p> Figura 3. Instalación de la libreria Numpy</p>
</div>

Instalar librerias de versiones anteriores.

```console
pip install numpy==2.0.1
```

<div align="center">
    <img src="./img/img_4.png" alt="drawing" width="600"/>
    <p> Figura 4. Instalación de la libreria Numpy de una versión específica.</p>
</div>

Desinstalar librerias de Python.

```console
pip uninstall numpy
```

<div align="center">
    <img src="./img/img_5.png" alt="drawing" width="600"/>
    <p> Figura 5. Desinstalación de la libreria Numpy.</p>
</div>

## 3) Uso de los *requirements*

Para llevar el entorno virtual de Python a otra ubicaciòn (otro directorio u otra PC), se debe crear nuevamente un entorno virtual e instalar las mismas librerias. Las librerias se exportan en un archivo llamado **requirements.txt**.

Exportar las librerias utilizadas en el entorno virtual a un archivo de texto **requirements.txt**.

```console
pip freeze > requirements.txt
```

<div align="center">
    <img src="./img/img_6.png" alt="drawing" width="600"/>
    <p> Figura 6. Exportación de las librerias en requirements.txt.</p>
</div>

Importar el archivo de **requirements.txt** e instalar las librerias al nuevo entorno virtual.

```console
pip install -r requirements.txt
```

<div align="center">
    <img src="./img/img_7.png" alt="drawing" width="600"/>
    <p> Figura 7. Instalación de las librerias del requirements.txt.</p>
</div>