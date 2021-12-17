
En los últimos meses se realizó una interfaz gráfica del software con la cual se pondrán lanzar los distintos algoritmos de procesamiento de datos sísmicos desarrollados en este proyecto. Para esto, lo primero que se realizó fue el diseño de la interfaz de usuario en el programa QT Designer, como se muestra en la Figura 1. 


<img align="right" src="https://github.com/carlosh93/9836_seismic_project/raw/main/assets/imgs/uso.png" width="320"/>

Figura 1. Diseño de las interfaces de usuario (UI) en el software QT Designer. 

 

Una vez finalizado el diseño, se generaron las clases de Python necesarias para lanzar la aplicación QT y cargar la UI. Esto se realizó con la utilidad pyuic5, la cual permite compilar las interfaces diseñadas en QT a código Python. 

 

Luego de esto, se empezó a desarrollar cada funcionalidad de la aplicación software. Específicamente, de desarrollaron funciones que responden a eventos (por ejemplo, clic en un botón) realizados por el usuario. En la Figura 2, se observa la interfaz principal del software la cual cuenta con un botón de cargar los datos sísmicos; un botón desplegable para seleccionar el algoritmo que se desea ejecutar; campos para ingresar los valores de los parámetros asociados a dicho algoritmo; una barra de progreso y un área de texto para visualizar el progreso del algoritmo; y un botón para iniciar la ejecución del algoritmo. Al finalizar la ejecución, la rutina guardará los resultados con el nombre de archivo especificado en la interfaz. 

 

Figura 2. Interfaz principal del software. 

 

Adicionalmente, también se implementaron mensajes de alerta para evitar que el usuario no ingrese información necesaria para ejecutar los algoritmos. En la Figura 3, se muestran ejemplos de estos mensajes de advertencia. 

 

 

Figura 3. Ejemplos de mensajes de alerta. 

 

Al dar clic en el botón de Cargar, se abrirá el explorador de archivos del sistema operativo y permite seleccionar el dato sísmico a utilizar. Note que se implementaron filtros en el código para asegurarse de que el usuario cargue únicamente archivos con la extensión .npy, que es el formato en el que se encuentran actualmente los datos de prueba. En un futuro, se puede cambiar el filtro para que el usuario pueda seleccionar distintos tipos de datos. 

 

 

Figura 4. Al abrir el explorador, solo se seleccionan archivos específicos (.npy). 

 

Una vez seleccionado el dato sísmico, el algoritmo e introducidos los valores de los parámetros y nombre de archivo para guardar los resultados, se da clic en el botón iniciar el cual ejecuta el algoritmo con los datos ingresados. En la Figura 5, se puede visualizar el avance del algoritmo FISTA al procesar el dato sísmico seleccionado. Es importante mencionar, que para programar la ejecución del algoritmo se utilizó la librería de programación multihilo proporcionada por QT (QThread). De esta forma, se puede iniciar la ejecución del algoritmo sin que se la interfaz principal se “congele”. Esto se logra al programar un thread (hilo) para que el algoritmo FISTA se ejecute, y este se mantiene separado del hilo donde se ejecuta la interfaz principal. Por lo tanto, ambos procesos pueden coexistir en memoria y CPU. 

 

Figura 5. Ejecución del algoritmo. 

 

El código fuente, y una pequeña descripción se añadió al repositorio principal del proyecto en https://github.com/carlosh93/9836_seismic_project. Por último, la actividades restante en este contrato corresponde a: “Realizar un manual detallado sobre la instalación, uso y recomendaciones del software.” 