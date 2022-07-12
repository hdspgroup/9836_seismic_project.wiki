A continuación se detallan los pasos para realizar la instalación del software:

### Instalación
1. Descargar el instalador `Seismic_9836.exe` en los archivos "[releases](https://github.com/carlosh93/9836_seismic_project/releases/tag/installer-2)" asociados a este proyecto en GitHub.
2. Ejecutar el instalador. Probablemente el instalador solicitará permisos de administrador para poder ejecutarse; deberá dar click en aceptar para permitir la ejecución.

![image](https://user-images.githubusercontent.com/58752635/173257760-6c3c134c-f434-43e2-b074-1e3a797f8d09.png)

3. Una vez ejecutado el instalador, solo se deberá escoger el directorio donde se desea instalar, como el software no se instala directamente con los demás programas que tenga el sistema operativo, entonces la instalación es libre y el directorio que escoja puede ser cualquiera que desee usar.

4. Una vez finalizada la instalación, debe dirigirse al directorio donde lo instaló y ejecutar la aplicación `main_window` y el software estará listo para ser usado.

![image](https://user-images.githubusercontent.com/58752635/173257893-b48e0fc0-140a-4b7a-afc6-c47fac56180b.png)

### Desinstalación
Para desinstalar el software, simplemente elimine el directorio donde lo instaló.

<!-- El instalador se elaboró siguiendo la guia en https://www.advancedinstaller.com/create-msi-python-executable.html-->

<!--
A continuación se detallan los pasos para realizar la instalación del software segun el sistema operativo
## Windows
### Instalación
1. Descargar el instalador en los archivos "[releases](https://github.com/carlosh93/9836_seismic_project/releases)" asociados a este proyecto en GitHub.
2. Ejecutar el instalador. Probablemente el instalador solicitará permisos de administrador para poder ejecutarse; deberá dar click en aceptar para permitir la ejecución.

<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/screen1.jpg" width="520"/>
<br>
</p>
<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/screen2.jpg" width="520"/>
<br>
</p>
<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/screen3.jpg" width="520"/>
<br>
</p>
<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/screen4.jpg" width="520"/>
<br>
</p>
<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/screen5.jpg" width="520"/>
<br>
</p>

Una vez finalice el instalador, se creará un enlace directo en el escritorio con el nombre de "Seismic_9836.exe". Consulte el manual de uso para conocer las distintas funciones de la interfaz del software. Por defecto, los resultados se guardarán en la carpeta de usuario con el nombre "Seismic_9836_Results".

### Desinstalación
El software se debe desinstalar desde el panel de control de Windows. A continución se muestran capturas de pantalla donde se puede evidenciar el proceso de desinstalación.

<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/screen6.jpg" width="720"/>
<br>
</p>
<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/screen7.jpg" width="720"/>
<br>
</p>
<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/screen8.jpg" width="720"/>
<br>
</p>


## Linux
### Instalación
1. Clone este repositorio: `git clone https://github.com/carlosh93/9836_seismic_project.git`
2. Ingrese a la carpeta del proyecto y ejecute el comando `pip install -r requirements.txt` para instalar las dependencias del software.
3. Finalmente ejecute el software con el comando `python main_windows.py`

### Desinstalación
Para desinstalar el software en Linux, simplemente elimine la carpeta `9836_seismic_project`.
--!>