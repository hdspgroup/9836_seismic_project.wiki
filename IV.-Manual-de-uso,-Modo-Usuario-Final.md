Con el propósito de que el usuario pueda comprender mejor como usar este software de sísmica (actualmente en desarrollo), se desarrolló un manual guiado que le explicará como realizar las diversas herramientas disponibles con diferentes tipos de muestras sísmicas para la reconstrucción de trazas.

El manual se encuentra ingresando a este [enlace](https://github.com/hdspgroup/9836_seismic_project/blob/develop-branch/Desarrollo/ReDS/user_manual/UserGuide.pdf)

<!---
En la Figura 1 se muestra la interfaz principal del software, el cual permite ejecutar los distintos algoritmos desarrollados en este proyecto.

<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/uso.png" width="320"/>
<br>
Figura 1. Interfaz principal del software
</p>

La interfaz principal del software cuenta con un botón de cargar los datos sísmicos; un botón desplegable para seleccionar el algoritmo que se desea ejecutar; campos para ingresar los valores de los parámetros asociados a dicho algoritmo; una barra de progreso y un área de texto para visualizar el progreso del algoritmo; y un botón para iniciar la ejecución del algoritmo. Al finalizar la ejecución, la rutina guardará los resultados con el nombre de archivo especificado en el campo "Guardar como" en la interfaz del software. 

Adicionalmente, se implementaron mensajes de alerta para evitar que el usuario no ingrese información necesaria para ejecutar los algoritmos. En la Figura 2, se muestran ejemplos de estos mensajes de advertencia. 

<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/g3370.png" width="320"/>
<br>
Figura 2. Ejemplos de mensajes de alerta.
</p>

Al dar clic en el botón de Cargar, se abrirá el explorador de archivos del sistema operativo y permite seleccionar el dato sísmico a utilizar (ver Figura 3). Note que se implementaron filtros en el código para asegurarse de que el usuario cargue únicamente archivos con la extensión .npy, que es el formato en el que se encuentran actualmente los datos de prueba. En un futuro, se puede cambiar el filtro para que el usuario pueda seleccionar distintos tipos de datos.

<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/g3374.png" width="320"/>
<br>
Figura 3. Explorador de archivos. Al abrir el explorador, solo se seleccionan archivos específicos (.npy). 
</p>
 
Una vez seleccionado el dato sísmico, el algoritmo e introducidos los valores de los parámetros y nombre de archivo para guardar los resultados, se da clic en el botón iniciar el cual ejecuta el algoritmo con los datos ingresados. En la Figura 4, se puede visualizar el avance del algoritmo FISTA al procesar el dato sísmico seleccionado.

<p align="center">
<img src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/g1888.png" width="320"/>
<br>
Figura 4.  Ejecución del algoritmo. 
</p> 
---!>