# Método del Punto Fijo
Sea la ecuación:

![ec1]

de la cual se desea encontrar la raiz real ![\bar{x}].


**Paso 1:** Hay que transformar la ecuación anterior a una forma equivalente:

![x=g(x)]

**Paso 2:** Una vez obtenida la forma equivalente, se tantea una raíz ![x_0]. 

**Paso 3:** Se evalúa la forma equivalente en ![x_0] y se obtiene ![x_1]:

![g(x_0)=x_1]

**Paso 4:** Comparar el valor de ![x_1] con el ![x_0]

> **Caso 1. ![x_1=x_0]**
>> El problema queda concluido. Se ha elegido como valor inicial ![(x_0)] una raíz, es decir, que al evaluar la función original, se tiene que ![f(x_0)=0].

> **Caso 2. ![x_1\not=x_0]**
>> Se procede a evaluar nuevamente la función equivalente, pero ahora en ![x_1], con lo cual se obtiene ![x_2]:

![x_2=g(x_1)]

>> El proceso se repite n veces, o bien, hasta que $d=\lvert x_n-x_{n-1}\rvert \leq \epsilon$ o $\lvert f(x_i) \rvert \leq \epsilon$. Lo que suceda primero.

>> _Por otro lado, para determinar si la sucesión ![x_0, x_1, x_2,\ldots,x_n] está convergiendo o divergiendo de ![\bar{x}], se puede calcular la sucesión ![f(x_0), f(x_1), f(x_2),\ldots, f(x_n)]. Si la sucesión tiende a cero, el algoritmo está convergiendo a ![\bar{x}], de ser el caso contrario, se dice que el algoritmo está  divergiendo de ![\bar{x}]._



# Ejemplo
Sea la siguiente función

![f(x)= 2x^2-x-5]

![g(x)_1 = 2x^2 - 5]

![g(x)_2 = \dfrac{5}{(2x-1)}]

![g(x)_3 = \sqrt{\dfrac{x + 5}{2}}]


```python
fx = lambda x:2*x**2-x-5
g_1 = lambda x:2*x**2-5
```


```python
x0 = 3.0
epsilon = 0.0001
```

## Iteración 1


```python
x1 = g_1(x0)
print(x1)
```

    13.0
    


```python
dif1 = abs(x1-x0)
print(dif1)
```

    10.0
    


```python
dif1<epsilon 
```




    False



## Iteración 2


```python
x2 = g_1(x1)
print(x2)
```

    333.0
    


```python
dif2=abs(x2-x1)
print(dif2)
```

    320.0
    


```python
dif2<epsilon

```




    False



## Iteración 3


```python
x3 = g_1(x2)
print(x3)
```

    221773.0
    


```python
dif3 = abs(x3-x2)
print(dif3)
```

    221440.0
    


```python
dif3<epsilon
```




    False



## Iteración 4


```python
x4 = g_1(x3)
print(x4)
```

    98366527053.0
    


```python
dif4 = abs(x4-x3)
print(dif4)
```

    98366305280.0
    


```python
dif4<epsilon
```




    False




```python
# Si solo se desea borrar unas cuantas variables, se puede usar del
del x0, x1, x2, x3, x4, epsilon 

```


```python
"""
Para borrar todas las variables
"""
from IPython import get_ipython
get_ipython().magic('reset -sf')
```


```python
print(dif4)
```


    ---------------------------------------------------------------------------

    NameError                                 Traceback (most recent call last)

    <ipython-input-18-903581df8f23> in <module>()
    ----> 1 print(dif4)
    

    NameError: name 'dif4' is not defined


## Código para el método de punto fijo


```python
# Datos reqeridos
x0 = 10.0    # Valor inicial
f = lambda x: 2*x**2-x-5    # Funcion a la cual se le desea encontrar su raiz
g = lambda x: 2*x**2-5    # Funcion equivalente

EPSILON = 0.0001    # Criterio de paro
MAXIT = 30    # Numero maximo de iteraciones. Criterio de paro

for i in range(MAXIT):
  x1 = g(x0)   
  d = abs(x1-x0)
  print (i," ",d, " ",f(x1)," ", g(x1))
  if d <= EPSILON:
    print(x1)
    break
  else:
    x0 = x1


```

    0   185.0   75850.0   76045.0
    1   75850.0   11565608000.0   11565684045.0
    2   11565608000.0   2.6753009484596943e+20   2.6753009485753513e+20
    3   2.6753009484596943e+20   1.4314470330896349e+41   1.4314470330896349e+41
    4   1.4314470330896349e+41   4.0980812170822364e+82   4.0980812170822364e+82
    5   4.0980812170822364e+82   3.358853932360445e+165   3.358853932360445e+165
    


    ---------------------------------------------------------------------------

    OverflowError                             Traceback (most recent call last)

    <ipython-input-19-654c6c49bbff> in <module>()
         10   x1 = g(x0)
         11   d = abs(x1-x0)
    ---> 12   print (i," ",d, " ",f(x1)," ", g(x1))
         13   if d <= EPSILON:
         14     print(x1)
    

    <ipython-input-19-654c6c49bbff> in <lambda>(x)
          1 # Datos reqeridos
          2 x0 = 10.0    # Valor inicial
    ----> 3 f = lambda x: 2*x**2-x-5    # Funcion a la cual se le desea encontrar su raiz
          4 g = lambda x: 2*x**2-5    # Funcion equivalente
          5 
    

    OverflowError: (34, 'Numerical result out of range')



```python
get_ipython().magic('reset -sf')

```


```python
x0 = 3.0
f = lambda x: 2*x**2-x-5    # Funcion a la cual se le desea encontrar su raiz
g = lambda x: 5.0/(2*x-1)    # Funcion equivalente

EPSILON = 0.0001    # Criterio de paro
MAXIT = 40    # Numero maximo de iteraciones. Criterio de paro.


for i in range(MAXIT):
  
  x1 = g(x0)   
  d = abs(x1-x0)
  
  print (i," ",d, " ",f(x1)," ", g(x1))
  if d <= EPSILON:
    print("-----------")
    print(x1)
    
    break
  else:
    x0 = x1
```

    0   2.0   -4.0   5.0
    1   4.0   40.0   0.5555555555555556
    2   4.444444444444445   -4.938271604938271   44.99999999999998
    3   44.44444444444442   3999.9999999999964   0.0561797752808989
    4   44.94382022471908   -5.049867440979674   -5.632911392405064
    5   5.689091167685963   64.09229290177858   -0.4076367389060887
    6   5.225274653498976   -4.26002783928193   -2.754405912450256
    7   2.346769173544167   12.927909773532111   -0.7681893615162896
    8   1.9862165509339664   -3.0515808481901012   -1.971314439202452
    9   1.2031250776861624   4.743475675618608   -1.0116074103491282
    10   0.9597070288533238   -1.941693484304333   -1.653868579158783
    11   0.6422611688096549   2.1244311334161665   -1.1607022007704861
    12   0.4931663783882969   -1.144838601482614   -1.5053872987222634
    13   0.34468509795177726   1.0377691370308897   -1.2466419836172693
    14   0.2587453151049941   -0.6451255457483303   -1.4313179366171753
    15   0.18467595299990602   0.5286600079812711   -1.294452846214905
    16   0.13686509040227035   -0.35433081163735825   -1.3931823314685183
    17   0.09872948525361336   0.2750963489006315   -1.3205278532579483
    18   0.07265447821057003   -0.1918845242819609   -1.3732280972939215
    19   0.052700244035973176   0.14473891168888908   -1.3345945448989995
    20   0.038633552394921944   -0.10312025655266499   -1.3626989172899961
    21   0.028104372390996613   0.0765955956566513   -1.3421385371486663
    22   0.02056038014132988   -0.05518975705220974   -1.357118343482243
    23   0.01497980633357665   0.040658739914217534   -1.3461716151660552
    24   0.010946728316187704   -0.02947234987637337   -1.354153633098262
    25   0.007982017932206764   0.02161775716470693   -1.3483240845703486
    26   0.005829548527913397   -0.015720241364714838   -1.3525766508534873
    27   0.004252566283138748   0.011503843721560436   -1.3494718282497207
    28   0.003104822603766655   -0.008379741270992724   -1.3517372699674575
    29   0.0022654417177367936   0.006124564005607347   -1.3500835353624088
    30   0.0016537346050486956   -0.0044653597242705345   -1.3512903348498155
    31   0.0012067994874067622   0.003261472966868517   -1.3504094700536589
    32   0.0008808647961566773   -0.002379056325133355   -1.3510523159652357
    33   0.000642845911576817   0.0017370369152898135   -1.3505831134202002
    34   0.0004692025450354631   -0.0012673940681970919   -1.350925544424516
    35   0.0003424310043158574   0.0009251975818660441   -1.3506756160617428
    36   0.00024992836277326624   -0.0006751442907209082   -1.3508580208778167
    37   0.00018240481607390002   0.000492806017680536   -1.350724891806834
    38   0.0001331290709827293   -0.00035964149999934136   -1.3508220541407907
    39   9.716233395673513e-05   0.0002624980470811167   -1.35075114023351
    -----------
    -1.3508220541407907
    


```python

```


```python
get_ipython().magic('reset -sf')
```


```python
x0 = 3.0
f = lambda x: 2*x**2-x-5    # Funcion a la cual se le desea encontrar su raiz
g = lambda x: ((x+5)/2)**(0.5)    # Funcion equivalente

EPSILON = 0.0001    # Criterio de paro
MAXIT = 40    # Criterio de paro

for i in range(MAXIT):
  x1 = g(x0)   
  d = abs(x1-x0)
  print (i," ",d , " ",f(x1)," ", g(x1))
  if d <= EPSILON:
    print("--------------")
    print(x1)
    break
  else:
    x0 = x1
```

    0   1.0   1.0   1.8708286933869707
    1   0.12917130661302934   0.12917130661302956   1.8534870775631227
    2   0.017341615823847967   0.017341615823847967   1.8511465470841473
    3   0.002340530478975422   0.002340530478974756   1.8508304280895302
    4   0.00031611899461703175   0.00031611899461747583   1.850787727980917
    5   4.270010861318063e-05   4.2700108613402676e-05   1.8507819601429172
    --------------
    1.850787727980917
    


```python
import numpy as np
import matplotlib.pyplot as plt
```


```python
x = np.linspace(-2,2)
y = f(x)
```


```python
plt.plot(x,y)
plt.axhline(linewidth=1, color="k")
plt.text(-1.35, 0, "-1.35")
plt.text(1.85, 0, "1.85")
plt.show()
```


    
![png](https://github.com/css-umar/Metodos-Numericos/blob/master/Images/output_32_0.png)
    



```python
get_ipython().magic('reset -sf')
```

## Orden de convergencia


```python
import numpy as np
import matplotlib.pyplot as plt
```


```python

x0 = 3.0
f = lambda x: 2*x**2-x-5    # Funcion a la cual se le desea encontrar su raiz
g = lambda x: ((x+5)/2)**(0.5)    # Funcion equivalente

EPSILON = 0.0001    # Criterio de paro
MAXIT = 40    # Criterio de paro

iteracion = np.zeros(MAXIT)    # Lista para almacenar las iteaciones
distancia = np.zeros_like(iteracion)    # Lista para almacenar las distancias

for i in range(MAXIT):
  iteracion[i] = i

  x1 = g(x0)   
  dif = abs(x1-x0)
  distancia[i] = dif
  print (i," ",dif, " ",f(x1)," ", g(x1))
  if dif <= EPSILON:
    print("--------------")
    print(x1)
    pf = i+1     # Almacena la iteracion final
    break
  else:
    x0 = x1
```

    0   1.0   1.0   1.8708286933869707
    1   0.12917130661302934   0.12917130661302956   1.8534870775631227
    2   0.017341615823847967   0.017341615823847967   1.8511465470841473
    3   0.002340530478975422   0.002340530478974756   1.8508304280895302
    4   0.00031611899461703175   0.00031611899461747583   1.850787727980917
    5   4.270010861318063e-05   4.2700108613402676e-05   1.8507819601429172
    --------------
    1.850787727980917
    


```python
plt.plot(iteracion[0:pf],distancia[0:pf])
plt.xlabel("Iteracion")
plt.ylabel(r"$| x_i-x_0|$")
plt.show()
```


    
![png](https://github.com/css-umar/Metodos-Numericos/blob/master/Images/output_37_0.png)
    
[ec1]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=0
[\bar{x}]: http://chart.apis.google.com/chart?cht=tx&chl=\bar{x}
[x=g(x)]: http://chart.apis.google.com/chart?cht=tx&chl=x=g(x)
[x_0]: http://chart.apis.google.com/chart?cht=tx&chl=x_0
[x_1]: http://chart.apis.google.com/chart?cht=tx&chl=x_1
[g(x_0)=x_1]: http://chart.apis.google.com/chart?cht=tx&chl=g(x_0)=x_1
[x_1=x_0]: http://chart.apis.google.com/chart?cht=tx&chl=x_1=x_0
[f(x_0)=0]:http://chart.apis.google.com/chart?cht=tx&chl=f(x_0)=0
[(x_0)]:http://chart.apis.google.com/chart?cht=tx&chl=(x_0)
[x_1\not=x_0]:http://chart.apis.google.com/chart?cht=tx&chl=x_1\not=x_0
[x_2]:http://chart.apis.google.com/chart?cht=tx&chl=x_2
[x_2=g(x_1)]:http://chart.apis.google.com/chart?cht=tx&chl=x_2=g(x_1)
[d=\lvert x_n-x_{n-1}\rvert \leq \epsilon]: http://chart.apis.google.com/chart?cht=tx&chl=d=\lvert x_n-x_{n-1}\rvert \leq \epsilon
[\lvert f(x_i) \rvert \leq \epsilon]: http://chart.apis.google.com/chart?cht=tx&chl=\lvert f(x_i) \rvert \leq \epsilon
[x_0, x_1, x_2,\ldots,x_n]: http://chart.apis.google.com/chart?cht=tx&chl=x_0, x_1, x_2,\ldots,x_n
[f(x_0), f(x_1), f(x_2),\ldots, f(x_n)]:  http://chart.apis.google.com/chart?cht=tx&chl=f(x_0), f(x_1), f(x_2),\ldots, f(x_n)
[f(x)= 2x^2-x-5]: f(x)= http://chart.apis.google.com/chart?cht=tx&chl=2x^2-x-5
[g(x)_1 = 2x^2 - 5]: f(x)= http://chart.apis.google.com/chart?cht=tx&chl=g(x)_1 = 2x^2 - 5
[g(x)_2 = \dfrac{5}{(2x-1)}]: f(x)= http://chart.apis.google.com/chart?cht=tx&chl=g(x)_2 = \dfrac{5}{(2x-1)}
[g(x)_3 = \sqrt{\dfrac{x + 5}{2}}]: f(x)= http://chart.apis.google.com/chart?cht=tx&chl=g(x)_3 = \sqrt{\dfrac{x + 5}{2}}
