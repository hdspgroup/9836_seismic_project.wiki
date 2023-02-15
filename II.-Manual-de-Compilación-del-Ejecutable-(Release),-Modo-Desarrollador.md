A continuación se detallan los pasos para generar una versión ejecutable de la aplicación ReDs.

Primero, es necesario abrir una terminal de Python. Por favor siga los siguientes pasos según su sistema operativo.

**Linux**

* Use la combinación de teclas `Ctrl + Alt + T`.

**Windows**

* Ingrese al menú de inicio y busque `Anaconda Prompt`. Asegúrese de usar la opción "Abrir como administrador". 

Una vez con la consola iniciada, siga los siguientes pasos

1. Diríjase a la ruta de la copia local del proyecto 9836_seismic_project. Para el caso del tutorial [I. Manual de Instalación Aplicación ReDs, Modo Desarrolador](https://github.com/carlosh93/9836_seismic_project/wiki/I.-Manual-de-Instalaci%C3%B3n-Aplicaci%C3%B3n-ReDs,-Modo-Desarrolador), volveremos a la ruta en la raiz de la unidad `C:` con las siguientes instrucciones:

```
c:
cd 9836_seismic_project
```

2. Siguiendo las insturcciones del tutorial [I. Manual de Instalación Aplicación ReDs, Modo Desarrolador](https://github.com/carlosh93/9836_seismic_project/wiki/I.-Manual-de-Instalaci%C3%B3n-Aplicaci%C3%B3n-ReDs,-Modo-Desarrolador), usaremos el entorno de desarrollo reds así:

```
conda activate reds
```

3. Genere la versión ejecutable (release) con la instrucción:

```
pyinstaller launch_window.spec
```

4. Una vez termine el proceso encontrará el ejecutable `launch_window.exe` en la ruta `C:\9836_seismic_project\dist\launch_window`