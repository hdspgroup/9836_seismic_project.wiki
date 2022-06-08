## **Inicio rápido**

Esta es una guía para instalar las dependencias necesarias para poder ejecutar la aplicación de forma correcta.

### **Prerequisitos**

1. Instalar anaconda.
2. Crear entorno virtual en anaconda. 
3. Instalar Pycharm.
4. Instalar dependencias en el entorno virtual creado.
5. Correr `main_window.py` con el entorno virtual creado.

De acuerdo al sistema operativo las anteriores instrucciones se puede cumplir de la siguiente manera:

#### **Linux**

Abrir una terminal `Ctrl + Alt + T` y seguir los siguientes pasos:

**Instalación de anaconda**

1. Actualizar el administrador de paquetes local.

```
sudo apt-get update
```

2. Descargar el archivo de instalación de anaconda

```
wget https://repo.anaconda.com/archive/Anaconda3-2021.05-Linux-x86_64.sh
```

3. Instalar anaconda

```
bash Anaconda3-2021.05-Linux-x86_64.sh
```

Aquí se iniciará la configuración inicial en la terminal de la siguiente forma:

```
Welcome to Anaconda3 2021.05

In order to continue the installation process, please review the license
agreement.
Please, press ENTER to continue
>>>
```

Debe presionar `ENTER`, luego aceptar los términos escribiendo `yes` y presionar nuevamente `Enter`. Finalmente, se le dará una locación donde será instalado el programa, se recomienda dejar la ruta por defecto, entonces se presiona nuevamente `Enter`. Esto hará que finalmente anaconda sea instalada en el sistema operativo.

#### **Windows**

**Instalación de conda**

En este caso se puede instalar mediante la interfaz gráfica ingresando al sitio web de [anaconda](https://www.anaconda.com/) y descargando la aplicación para windows.



**Creando un entorno virtual**

Se debe abrir una nueva terminal `Ctrl + Alt + T` e ingresar el siguiente comando:

```
conda create -n nombre_entorno python=3.9
```

en `nombre_entorno` se podrá colocar el nombre que desee que tenga su repositorio y se usará `python 3.9`.

Una vez creado el entorno, se podrá acceder a él mediante:

```
conda activate nombre_entorno
```
Aquí se podrá instalar las dependencias requeridas para el funcionamiento de la aplicación.



