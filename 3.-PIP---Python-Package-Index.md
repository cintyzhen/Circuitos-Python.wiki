Python permite utilizar o instalar librerías o módulos de terceros para evitar tener que realizar todo el procedimiento cada que se va a realizar un proyecto nuevo. Su nombre correcto es PyPI acrónimo de Python Package Index, este permite descargar, instalar y administrar paquetes de forma fácil y rápida. Para el desarrollo de este proyecto se va a utilizar de gran manera el comando de pip para instalar y actualizar las librerías.

# Instalación y verificación de PIP
Las versiones posteriores a Python 2.7.9 vienen con Pip instalado. Sin embargo si está utilizando una versión anterior de python se deben de seguir una serie de pasos para poder utilizar esta herramienta.

## 1. Revisar la versión del Python
Para poder utilizar pip, es necesario tener el python instalado correctamente. Si obtiene una version entonces quiere decir que Python está listo para funcionar.
### Windows
Para ello entre a la consola mediante el atajo de teclas de "windows + x" y luego seleccionar la opción de Sistema. Y posteriormente utilizar el comando
`python --version`

### MAC
Para revisar la versión del Python en MAC, es necesario abrir la terminal para ello es necesario hacer clic en el ícono de buscar, y luego se seleccionan aplicaciones y luego utilidades. y le damos clic en el ícono de terminal. Posteriormente utilizamos el siguiente comando
`python --version`

### Linux
Para entrar a la terminal de Linux es necesario utilizar la combinación de teclas genérica "ctrl+alt+t"  _siempre y cuando no haya cambiado la distribución de teclas por defecto_
Posteriormente se escribe el siguiente comando
`python --version`

Para los usuarios de Python 3.x puede que sea necesario escribir el siguiente comando
`python3 --version`

## 2. Instalar Pip

### Windows
Las siguientes instrucciones deberían funcionar en Windows 7, Windows 8.1 y Windows 10:
1. Descargue el script del instalador [get-pip.py](https://bootstrap.pypa.io/get-pip.py). Si estás en Python 3.2, necesitarás esta versión de [get-pip.py](https://bootstrap.pypa.io/3.2/get-pip.py). De cualquier manera, haga clic derecho en el enlace y seleccione Guardar como y guárdelo en cualquier carpeta de la computadora.
2. Abra el símbolo del sistema y navegue hasta el archivo get-pip.py.
3. Ejecute el siguiente comando: `python get-pip.py`

### MAC
Para instalar python en las MAC utilice el siguiente comando en la terminal del python.
`sudo easy_install pip`
Sin embargo para las versiones que no traigan instaladas pip, son casi obsoletas para este sistema operativo por lo tanto se exorta a actualizar la versión del python.

### Linux
Si su distribución de Linux vino con Python ya instalado, debería poder instalar PIP usando el administrador de paquetes de su sistema. Esto es preferible ya que las versiones de Python instaladas en el sistema no funcionan muy bien con el script get-pip.py utilizado en Windows y Mac.

# Nota
Es importante destacar que la información presentada se obtuvo de [Tecno Nucleos](https://tecnonucleous.com/2018/01/28/como-instalar-pip-para-python-en-windows-mac-y-linux/). Para mayor información visite el enlace presentado.