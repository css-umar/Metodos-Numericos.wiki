# Introducción

Se desea encontrar el mínimo de la función $f(x)=x^2$ para cuando $-5\leq x \leq 5$.

¿Cuántas posibles soluciones te imaginas? ¿1, 2, 3 o no tienes idea? ¡No te preocupes!

Para poder resolver cualquier problema (complejo o fácil), primero se tiene que entender en qué consiste:

> **Paso 1** : Definir el problema a resolver (entender). 

Entender el problema permite definir cuál es la situación actual y poder visualizar el objetivo del problema (estado final), en este paso se tiene que:

> 1. Analizar la información proporcionada: 
>> + Se sabe que la función es del tipo cuadrática $(ax^2 +bx+c= 0)$ con $a= 1$, $b$ y $c$ igual con cero. 
>> + Su gráfica es una parábola que abre hacia arriba porque $a > 0$. 
>> + Además para funciones del tipo $f(x) =ax^2$ el vértice está en el origen.
> 2. Restricciones: 
>> La búsqueda del mínimo de la función se restringe al intervalo $−5 \leq x \leq 5$.
>3. Buscar información complementaria. Por ejemplo: 
>> + Conceptos relevantes. 
>>> + Mínimo: Valor más pequeño que acepta o puede tomar una variable <a id="footnote-1-ref" href="#footnote-1">[1]</a>. 
>>> + Vértice de una parábola: es el punto más bajo o más alto en una parábola. 
>> + Algoritmos: Verificar si ya existen algoritmos para resolver problemas de este tipo. 
>>> + Aplicar el teorema sobre el valor máximo o mínimo de una función cuadrática <a id="footnote-2-ref" href="#footnote-2">[2]</a>.

Una vez entendido el problema, debería ser relativamente fácil: 

**¿ Definir cuál es el objetivo?** Es importante que el objetivo del problema quede exento de ambigüedades.

El objetivo es encontrar el valor mínimo que toma en específico la función cuadrática $f(x) = x^2$ en el intervalo $-5\leq x \leq 5$.



> **Paso 2**: Generar posibles soluciones

Las ideas van a depender, tanto del conocimiento técnico del ingeniero, como de la información recabada en el **Paso 1**. Se pueden plantear cuatro posibles soluciones, aunque seguramente existan más:

> **Solución 1**: Encontrar el valor mínimo por comparación de los valores que toma la función en el intervalo $-5 \leq x \leq 5$.

> **Solución 2**: Teorema sobre el valor máximo o mínimo de una función cuadrática: 

>> Si $f(x) =ax^2 +bx+c$, dondea $a = 0$, entonces $f(−b/ 2 a)$ es 

$$\text{el valor máximo de } f\,\text{si}\, a < 0$$

$$\text{el valor mínimo de } f\, \text{si}\, a > 0 $$

> **Solución 3**: Aplicar los conceptos de cálculo diferencial (cálculo de extremos locales) para encontrar el mínimo de la función.

> **Solución 4**: Se sabe que para funciones del tipo $f(x) =ax^2$ el vértice (punto más alto o más bajo de una parábola) está en el origen.

> **Paso 3**: Decidir el curso de acción

Si se elige la Solución 1, 2 o 4 existe la posibilidad de que esa solución sólo sea válida para ese problema en particular. Por el contrario, la Solución 3 es válida para cualquier función en una variable, pero se requiere de más conocimientos de cálculo diferencial y de más pasos. ¡Ojo! No se debe perder de vista el objetivo del problema, están pidiendo el mínimo de una función, en específico de $f(x) =x^2$. Por lo tanto, por rapidez y sencillez es más viable aplicar el teorema sobre el valor máximo o mínimo de una función cuadrática, o bien, la Solución 4. Es más, se puede observar que la Solución 4 no requiere hacer ningún cálculo para hallar el mínimo de la función, la solución al problema es conceptual.

> **Paso 4**: Implementar la solución

> **Paso 5**: Evaluar la solución


<p id="footnote-1">
   1. Omar Iván Trejos Buriticá. Lógica de Programación. Ediciones de la U, 2017. ISBN:
9789587627206. <a href="#footnote-1-ref">&#8617;</a> 
</p>
<p id="footnote-2">
   2. Jeffery A Cole y col. Álgebra y Trigonometría con Geometría Analítica. Cengage Learning Editores, 2011. <a href="#footnote-2-ref">&#8617;</a>
</p>


```python

```
