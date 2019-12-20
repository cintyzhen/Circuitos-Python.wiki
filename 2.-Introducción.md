# Descripción
Los circuitos que se van a desarrollar en este proyecto son los circuitos RC y circuitos RL. Los circuitos RC son circuitos que están formados por una resistencia y un condensador, como bien define su abreviatura.

La corriente en este tipo de circuitos, pueden variar con el tiempo. Es por ello por lo que cuando el tiempo es igual a cero, el condensador está sin cargar, sin embargo cuando empieza a correr el tiempo, el condensador empieza a cargarse ya que hay corriente en el circuito. Debido al espacio existente entre las placas del condensador, en el circuito no puede circular la corriente, por ello se utiliza una resistencia. Mientras que los circuitos RL son circuitos que contienen una bobina o también conocida como inductor que evita cambios instantáneos en la corriente. 

_Importante: Tanto la resistencia, el capacitor y el inductor son elementos pasivos, la diferencia entre ellos es su comportamiento. Ya que el resistor elimina la potencia que recibe en forma de calor, mientras que el inductor almacena energía temporal en forma de corriente, y el capacitor almacena energía de forma temporal en forma de voltaje._

# Problemática
En ramas de la ingeniería es importante estudiar los circuitos tanto RC como RL, además de observar el comportamiento de los componentes que forman el circuito mismo. Sin embargo es difícil encontrar programas que permitan resolver los circuitos tanto RC como RL, ya que en general son programas diferentes para resolver cada circuito. Inclusive estos no permiten observar el comportamiento de los componentes, y del propio circuito. Cabe destacar que este programa permite desde el estudiante o profesional hasta un aficionado, a comparar los resultados que pudo obtener en papel, y revisar si está correcto o si falló en algún punto. 

# Solución
Aprovechando la capacidad de resolver ecuaciones del Python desde un ámbito científico, el desarrollo del Backend se hará mediante el uso de la librería Scipy y Numpy, con ello se van a resolver los diferentes circuitos introducidos por el usuario. Además, se permitirá observar el comportamiento de las variables, mediante gráficas generadas utilizando la librería de Matplotlib.

Para el desarrollo del Frontend, se tiene pensado implementar botones para calcular los circuitos, mediante cuadros de texto que el usuario ingrese los valores del circuito, entre otras. Cabe destacar que por cuestiones de tiempo se va a utilizar el interfaz de desarrollo rápido WxFormBuilder, sin embargo la calidad de la GUI generada es bastante decente.