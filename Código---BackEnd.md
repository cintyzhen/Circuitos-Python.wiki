# Circuito RL

## Variables
Para el circuito RL se le va a pedir al usuario que ingrese los valores de los componentes del circuito, además de los parámetros que va a seguir el circuito. Para ello se utilizaron los siguientes código:

`L1 = float(self.textbox1.GetValue())/1000` Esta variable es el inductor 

`R1 = float(self.textbox2.GetValue())*1000` Resistencia

`V1 = float(self.textbox3.GetValue())` Voltaje

`i0 = float(self.textbox4.GetValue())` Corriente inicial, evaluado en cero

`dt = float(self.textbox6.GetValue())` Ingresar el paso del tiempo

`Ls = float(self.textbox7.GetValue())/1000` Ingresar el límite superior de la gráfica
##  Función de Derivada
Esta función es necesaria para utilizar el módulo de derivar que viene por defecto con la librería NumPy. Para desarrollar esta función requiere de una serie de parámetros como lo es el voltaje, la resistencia, el tiempo, la corriente, y el inductor.

`def modeloLR(i,t, L, R, V):`

`didt = (V-R*i)/L`

`return(didt)`           

##Principal
El código prinicpal para el desarrollo de un circuito RC es el siguiente, además de la generación de su gráfica.
                     `original = np.arange(0,Ls, dt)`
                     `xoriginal = odeint(modeloLR, i0, original,args=(L1, R1, V1))`
                     `matplotlib.pyplot.figure()`
                     `matplotlib.pyplot.plot(original,xoriginal)` 
                     `matplotlib.pyplot.title('Comportamiento de Corriente en Circuito LR')`
                     `matplotlib.pyplot.legend(['Comportamiento de la corriente'])`
                     `matplotlib.pyplot.ylabel('i')`
                     `matplotlib.pyplot.xlabel('t')`
                     `matplotlib.pyplot.show()`
                
## Atrapar Errores posibles
                `if (L1 <=0):`
                `wx.MessageBox("L debe ser mayor a 0","Error")`
                `elif(R1<=0):`
                    `wx.MessageBox("R debe ser mayor 0","Error")`
                `elif(V1<=0):`
                    `wx.MessageBox("V debe ser mayor a 0","Error")`
                `elif(i0<=0):`
                    `wx.MessageBox("i(0) debe ser mayor a 0","Error")`
                `elif(Ls <= 0):`
                    `wx.MessageBox("Ls debe ser mayor a 0","Error")`