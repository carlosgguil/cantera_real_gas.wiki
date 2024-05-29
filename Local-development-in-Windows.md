En Windows, usaremos wsl (tiene que estar instalado, es recomendable instalarlo con ubuntu). Tendremos que instalar también python3 (_sudo apt get python3_) y, si se desea, instar también ‘_sudo apt get python-is-python3_’ para que el comando ‘_python_’ haga referencia directamente a python3 (de hecho, si esto no se hace, todos los comandos que más adelante en esta guía comienzan por _python _se deben sustituir por _python3_).

En primer lugar, ir al directorio donde se quiera hacer el proyecto (por ejemplo, en Desktop). La carpeta que contendrá todo (cantera, virtual environment y scripts); en este documento, la llamaremos _cantera_project_. Hay dos partes: 1) instalación de virtual environment y 2) instalación de cantera.


# Instalación de virtual environment

Para poder ejecutar Python, se creará un virtual environemnt donde habrá que instalar los distintos paquetes. Dentro de la carpeta cantera_project, haremos lo siguiente:
1. Crear un virtual environment de la siguiente forma: 

    <code>python -m venv venv_cantera</code> 

    Esto creará una carpeta llamanda ‘_venv_cantera_’ que contiene el virtual environment. **Posible error**: que venv no esté instalado. En este caso, instalar mediante ‘_sudo apt install python3.X-ven_v’ (la misma terminal indicará el comando a ejecutar).

2.	Activar virtual environment: 

    <code>source venv_cantera /bin/activate</code> 

3.	Instalar los siguientes paquetes : 

    <code>pip install scons numpy cython wheel ruamel.yaml  pytest matplotlib</code> 

    **Posible error**: <code> Defaulting to user installation because normal site-packages is not writeable</code>  . En este caso, instalar con el siguiente commando: 
    <code> python -m pip install scons numpy cython wheel ruamel.yaml  pytest matplotlib</code> 
    El virtual environment ya estará listo y activado. Para desactivarlo, simplemente ejecutar ‘deactivate’. Para activarlo de nuevo, ir al punto 2.


# Instalacion y compilación de cantera en local