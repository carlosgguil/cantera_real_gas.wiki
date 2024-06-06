En Windows, usaremos wsl (tiene que estar instalado, es recomendable instalarlo con ubuntu). Tendremos que instalar también python3 (_sudo apt get python3_) y, si se desea, instar también ‘_sudo apt get python-is-python3_’ para que el comando ‘_python_’ haga referencia directamente a python3 (de hecho, si esto no se hace, todos los comandos que más adelante en esta guía comienzan por _python _se deben sustituir por _python3_).

En primer lugar, ir al directorio donde se quiera hacer el proyecto (por ejemplo, en Desktop). La carpeta que contendrá todo (cantera, virtual environment y scripts); en este documento, la llamaremos _cantera_project_. Hay dos partes: 1) instalación de virtual environment y 2) instalación de cantera.


# Instalación de virtual environment

Para poder ejecutar Python, se creará un virtual environemnt donde habrá que instalar los distintos paquetes. Dentro de la carpeta cantera_project, haremos lo siguiente:
1. Crear un virtual environment de la siguiente forma: 

    <code>python -m venv venv_cantera</code> 

    Esto creará una carpeta llamanda ‘_venv_cantera_’ que contiene el virtual environment. **Posible error**: que venv no esté instalado. En este caso, instalar mediante ‘_sudo apt install python3.X-ven_v’ (la misma terminal indicará el comando a ejecutar).

2.	Activar virtual environment: 

    <code>source venv_cantera/bin/activate</code> 

3.	Instalar los siguientes paquetes : 

    <code>pip install scons numpy cython wheel ruamel.yaml  pytest matplotlib setuptools</code> 

    **Posible error**: <code> Defaulting to user installation because normal site-packages is not writeable</code>  . En este caso, instalar con el siguiente commando: 
    <code>python -m pip install scons numpy cython wheel ruamel.yaml  pytest matplotlib</code> 
    El virtual environment ya estará listo y activado. Para desactivarlo, simplemente ejecutar ‘deactivate’. Para activarlo de nuevo, ir al punto 2.


# Instalacion y compilación de cantera en local

Instalaremos cantera desde un fork contenido en el usuario carlosgguil de github. Pasos:
1.	Clonar git desde el repositorio que contiene el fork. Esto creará una carpeta que contiene el repositorio de cantera y otros repositorios ajenos (de ahí el _recursive_) necesarios para su funcionamiento. Para clonar, ejecutar:

    <code> git clone --recurse-submodules  https://github.com/carlosgguil/cantera_real_gas.git</code> 

    Esto creará una carpeta llamada ‘cantera_real_gas’ que contiene el código. Los archivos fuente de cantere se cuentran dentro de cantera_real_gas/src.

2.	Crear una carpeta donde realizaremos la instalación de cantera, FUERA de la carpeta que contiene los archivos fuente. La llamaremos ‘_cantera_real_gas_install_’:

    <code> mkdir cantera_real_gas_install</code> 

3.	Guardaremos el path absoluto de la carpeta ‘cantera_project’, ejecutando:

    <code>pwd</code>   

    El path que nos salga lo llamaremos aquí ‘_path_to_cantera_project_’. Lo necesitaremos para, al compilar, indicarle que la carpeta de instalación será ‘_[path_to_cantera_project]/cantera_real_gas_install_’. 

4.	Entrar a carpeta cantera_real_gas:

    <code>cd cantera_real_gas</code>

5.	Ejecutar, por si acaso:

    <code>git pull --recurse-submodules</code>

6.	Ahora, compilemos cantera con _scons_, para lo que tendremos primero que entrar en ‘_cantera_real_gas_’:


    <code>scons build -j 4 prefix=[path_to_cantera_project]/cantera_real_gas_install python_package=y f90_interface=n</code> 

   Esto empezará a compilar cantera,  y tardará un rato (~ 30 min la primera vez).

7.	Una vez compilado, comprobaremos los tests mediante el siguiente comando (esto también llevará un rato):

    <code>scons test</code> 

8.	Instalamos cantera:

    <code>scons install</code> 

De esta forma, habremos instalado cantera en la carpeta ‘_cantera_real_gas_install_’. Para usarlo en un script, tendremos que, al principio de un script de Python, indicar el path donde está instalado cantera:


    import sys
    sys.path.append('[path_to_cantera_project]/cantera_real_gas_install/lib/python3.X/site-packages')
    import cantera as ct

Donde en <code>python3.X</code> se tiene que indicar la versión de python empleada en el virtual environment. Esto importará cantera tal cual hemos compilado, pero SOLO FUNCIONARÁ dentro del virtual environment que hemos creado. Luego, cuando hagamos modificaciones, podremos recompilar cantera según los pasos 6-8.



# Actualización de python en WSL

Si estás empleando windows con WSL y necesitas actualizar python a una versión más reciente, los pasos a seguir son:

1. Actualizar los paquetes:

    <code> sudo apt update</code> 

2. Instalar librerías dependientes:

    <code>sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libsqlite3-dev libreadline-dev libffi-dev curl libbz2-dev</code> 

3. Descargar la versión de python a utilizar. Por ejemplo, para la 3.12.0:

    <code>wget https://www.python.org/ftp/python/3.12.0/Python-3.12.0.tgz </code>

   Donde las versiones dispoinbles se pueden ver en la web <code>https://www.python.org/ftp/python/</code>

4. Descomprimir el paquete .tgx:

    <code>tar -xzf Python-3.12.0.tgz</code>

5. Entrar al directorio de python:

    <code>cd Python-3.12.0</code>

6. Configurar el python para compilar con las siguientes opciones:

    <code>./configure --enable-optimizations --enable-shared LDFLAGS="-Wl,-rpath /usr/local/lib"</code>

7. Compilar:

    <code>make -j 2</code>

8. Instalar:
    
    <code>sudo make install</code>

9. Comprobar que la versión es la que toca, ejecutando:

    <code>python3</code>

10. Para linkar el comando python a la nueva versión de python, añadir el siguiente alias dentro del .bashrc:

    <code>alias python='/usr/local/bin/python3.12'</code>

Una vez instalado, habrá que reinstalar el virtual environment y recompilar cantera como indicado en las secciones superiores.