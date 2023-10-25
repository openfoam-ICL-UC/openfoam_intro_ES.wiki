En esta sección aplicaremos el método de volumenes finitos a un problema a los valores iniciales y de contorno unidimensional que describe tranferencia de calor por conducción y convección de un fluido y su enfriamieno por coveccion natural.

Consideramos una tubería circular de largo $L$ y diámetro interno $d_i$ en la cual se transporta un fluido caliente. La tubería tiene un ancho de pared muy delgado, por lo cual se considera que el diámetro externo e interno son aproximadamente iguales. El fluido entra a la tubería en $x=0$ a una temperature $T_{in}$ y se enfría por convección natural a medida que se tranporta por la tubería ya que la temperatura de los alrededores $T_{aire}$ es menor a la temperatura del fluido. El perfil de velocidad del fuido dentro de la tuberia alcanza un perfil de velocidad estacionario. Por simplicidad, asumiremos que podemos describir el perfil de velocidad como flujo piston, es decir, que es independiente de la coordenada axial y radial y con un valor fijo de $v_0$.

<p align="center"> 
<img width="600" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_1_Seccion_1.1_c.png"/>
</p>

### Ecuacion diferencial y condiciones de borde

[Explicar reduccion de balance de energia micro a esta ecuacion]

$$\rho C_p \frac{\partial T}{\partial t} = k \frac{\partial^2 T}{\partial x^2} - \rho C_p v_0 \frac{\partial T}{\partial x} + S$$

[Aplicar FVM steps to equation]

$$ S = \int_A -h(T-T_\text{aire}) dA$$

### Grilla

Generamos una grilla regular unidimensional (1-D) como se muestra en la Figura 2, creando $N$ puntos a lo largo de la tuberia que representan los centros de $N$ volumenes de control. La distancia entre los puntos es $\Delta x = \delta x$, la cual es tambien el ancho de cada volumen. La distancia entre el centro del volumen inicial y final y el borde de la tuberia es de $\Delta x/2$, la cual es la mitad del ancho de un volumen.

<p align="center">
<img src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_2_Seccion_1.1_c.png">
</p>

En la Figura 2 hemos resaltado un volumen de control de interes, cuyo centro hemos designado con la letra $P$, y el cual representa a cualquier VC interno en nuestra grilla. Tambien deginamos los centros de los VC vecinos con las letras $W$ and $E$ (west and east, en ingles) y definimos las fronteras o planos que dividen dos volumenes vecinos, ubicadas en puntos intermedios entre $WP$ y $PE$ identificados con las letras minusculas $w$ y $e$, respectivamente. 

### Discretización

Discretizamos la ecuacion dieferencial utilizando el metodo de volumenes finitos. Ademas utilizaremos un metodo semi-discreto donde solo discretizamos en el espacio y no el tiempo, este metodo se conoce como metodo de lineas (MOL).
Comenzamos por integrar la equation diferencial en el volumen de control con punto central $P$:

$$ \begin{alignat}{5}
&\frac{\partial}{\partial t}\int_{V_P} \rho C_p T d V && && && &&\qquad\text{(Acumulacion de energia en volumne P)}\\
& &&+ \int_{V_P} \rho C_p v_0 \frac{\partial T}{\partial x} d V && && &&\qquad\text{(Transport neto de energia por conveccion)}\\
& && && - \int_{V_P} k \frac{\partial^2 T}{\partial x^2} d V && &&\qquad\text{(Transporte neto de energia por conduccion)}\\
& && && && = \int_{V_P} S d V &&\qquad\text{(Produccion neta de energia en volumen P)}
\end{alignat}$$

Nuestro caso se trata de un proble unidimensional en la coordenada $x$, entonces podemos expresar la misma ecuacion en la siguiente forma:

$$ \frac{\partial}{\partial t}\frac{1}{\Delta x}\int_{x_{i-1/2}}^{x_{i+1/2}} \rho C_p T(t,x) d x + \frac{1}{\Delta x}\int_{x_{i-1/2}}^{x_{i+1/2}} \rho C_p v_0 \frac{\partial T(t,x)}{\partial x} d x - \frac{1}{\Delta x}\int_{x_{i-1/2}}^{x_{i+1/2}}  k \frac{\partial^2 T(t,x)}{\partial x^2} d x = \frac{1}{\Delta x}\int_{x_{i-1/2}}^{x_{i+1/2}}  S(t,x) d x $$

Definimos la cantidad promedio aproximada de nuestra variable desconocida, en este caso la temperatura $T$, dentro de nuestro volumen de control, como:

$$ T_i(t) = \frac{1}{\Delta x}\int_{x_{i-1/2}}^{x_{i+1/2}} T(t,x) d x$$

y tambien el promedio local del termino de produccion en nuestro volumen de control, como:

$$ S_i(t) = \frac{1}{\Delta x}\int_{x_{i-1/2}}^{x_{i+1/2}} S(t,x) d x$$

De esta forma podemos escribir la ecuacion deiferencial como

$$ \rho C_p \frac{\partial T_i(t)}{\partial t} + \rho C_p v_0\frac{T(t,x_{1+1/2})-T(t,x_{1-1/2})}{\Delta x} - k\frac{1}{\Delta x}\left(\frac{\partial T}{\partial x}(t,x_{i+1/2})-\frac{\partial T}{\partial x}(t,x_{i-1/2})\right) = S_i(t)$$

Utilizaremos un esquema central de segundo order para aproximar los flux de transporte de calor. Para el flux de conveccion de calor...

[Add central approx for convective term]

Para el flux de conduccion de calor aproximamos las primeras derivadas en la coordenada $x$ por ejemplo para el flux que cruza la frontera $w$ en $x_{i-1/2}$, como:

$$ \begin{alignat}{2}
F^D_{i-1/2} = -k \frac{\partial T}{\partial x}\left(t,x_{i-1/2}\right) =& -k \frac{T(t,x_{i}) - T(t,x_{i-1})}{\Delta x} + O(\Delta x^2)\\
=& -k \frac{T_{i}(t) - T_{i-1}(t)}{\Delta x} + O(\Delta x^2) \\
\approx & -k \frac{T_{i}(t) - T_{i-1}(t)}{\Delta x}
\end{alignat}$$

Realizamos la misma aproximacion para el flux por conduccion de calor que cruza la frontera $e$, $F^D_{i+1/2}$. 

[Continua...]

### Solución de problema 1-D in Python

[Comentar que en section f se implementa en 3-D en OF el mismo problema]

Como vimos una parte fundamental del metodo de volumenes finitos  es convertir las integrales volumentricas que aparecen en nuestra aproximacion a integrales de superficie en los volumnes de control. Para esto se utiliza el teorema de la divergencia o teorema de Gauss, el que expresa que el flujo saliente de un campo vectorial a través de una superficie cerrada es igual a la integral de volumen de la divergencia sobre la región dentro de esta misma superficie. El teorema de la divergencia en su forma general para multiple dimensiones es:

$$ \int_{V} \left(\nabla\cdot\mathbf{F}\right)d V = \int_{\partial V_P} \left(\mathbf{F}\cdot\vec{n}\right)d S$$
