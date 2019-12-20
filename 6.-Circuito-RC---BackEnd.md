
# Descripción del Circuito
Un circuito RC es un circuito eléctrico compuesto de resistencias y condensadores. Los circuitos RC pueden usarse para filtrar una señal alterna, al bloquear ciertas frecuencias y dejar pasar otras. Los filtros RC más comunes son el filtro paso alto, filtro paso bajo, filtro paso banda, y el filtro de rechazo de banda. Entre las características de los circuitos RC está la de ser sistemas lineales e invariantes en el tiempo.

## Variables
Para el circuito RC se le va a pedir al usuario que ingrese los valores de los componentes del circuito, además de los parámetros que va a seguir el circuito. Para ello se utilizaron los siguientes código:

Valor de la Resistencia
                `R1 = float(self.textbox8.GetValue())*1000`

Valor de la Capacitancia
                `C1 = float(self.textbox9.GetValue())/1000000`

Valor del Voltaje 
                `V1 = float(self.textbox10.GetValue())`

Valor del voltaje evaluado en cero
                `vc0 = float(self.textbox11.GetValue())`

Cambio del tiempo
                `dt = float(self.textbox13.GetValue())`

Límite superior de la gráfica
                `Ls = float(self.textbox14.GetValue())/1000`


##  Función de Derivada
Esta función es necesaria para utilizar el módulo de derivar que viene por defecto con la librería NumPy. Para desarrollar esta función requiere de una serie de parámetros como lo es el voltaje, la resistencia, el tiempo, la corriente, y el inductor.

                    `def modeloRC(vc,t, R, C, V):`
                    `didt = (V-vc)/(R*C)`
                    `return(didt)    `      

## Principal
El código prinicpal para el desarrollo de un circuito RC es el siguiente, además de la generación de su gráfica.
                    `   original = np.arange(0,Ls, dt)`

                    `xoriginal = odeint(modeloRC, vc0, original,args=(R1, C1, V1)`

                    `#matplotlib.pyplot.figure()`

                    `matplotlib.pyplot.plot(original,xoriginal)`

                    `matplotlib.pyplot.title('Comportamiento de Voltaje en Circuito RC')`

                    `matplotlib.pyplot.legend(['Comportamiento del voltaje'])`

                    `matplotlib.pyplot.ylabel('Vc')`

                    `matplotlib.pyplot.xlabel('t')`

                    `matplotlib.pyplot.show()`
                
## Atrapar Errores posibles
             `if (C1 <=0):`
                    `wx.MessageBox("L debe ser mayor a 0","Error")`
                `elif(R1<=0):`
                    `wx.MessageBox("R debe ser mayor 0","Error")`
                `elif(V1<=0):`
                    `wx.MessageBox("V debe ser mayor a 0","Error")`
                `elif(vc0<=0):`
                    `wx.MessageBox("Vc debe ser mayor a 0","Error")`
                `elif(Ls <= 0):`
                    `wx.MessageBox("Ls debe ser mayor a 0","Error")`