En esta sección aplicaremos el método de volúmenes finitos a un problema a los valores iniciales y de contorno unidimensional que describe tranferencia de calor por conducción y convección de un fluido y su enfriamieno por covección natural.

Consideramos una tubería circular de largo $L$ (m) y diámetro interno $d_i$ (m) en la cual se transporta un líquido criogénico, en este caso Nitrógeno a 70 K y presion atmosférica (101325 Pa). La tubería tiene un ancho de pared muy delgado, por lo cual se considerará que el diámetro externo e interno son aproximadamente iguales. El fluido entra a la tubería en $x=0$ a una temperatura $T_{in}$ (K) de 70 K y se calienta por convección natural a medida que se tranporta a lo largo de la tubería, ya que la temperatura de los alrededores $T_{aire}$ es mayor a la temperatura del fluido. El perfil de velocidad del fluido dentro de la tubería alcanza un perfil de velocidad estacionario. Por simplicidad, asumiremos que podemos describir el perfil de velocidad como flujo pistón, es decir, que es independiente de la coordenada axial y radial y con un valor fijo de $v_0$ (m $\textrm{s}^{-1}$).

<p align="center"> 
<img width="600" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_1_Seccion_1.1_c.png"/>
</p>

### Ecuación diferencial y condiciones de borde e inicial

Primero escribimos la ecuación diferencial que describe el cambio de energía interna (o ecuación de energía calorífica) por unidad de volumne:

$$ \begin{alignat}{5}
&\frac{\partial (\rho \hat{\mathcal{U}})}{\partial t} + \left(\rho\mathbf{v}\cdot\nabla\hat{\mathcal{U}}\right) = && && && &&\qquad\text{(Velocidad de ganacia de energía interna)}\\
& && -\left(\nabla\cdot \mathbf{q}\right) && && &&\qquad\text{(Transporte neto de entrada energía interna por conducción)}\\
& && && -p\left(\nabla\cdot \mathbf{v}\right) && &&\qquad\text{(Cambio reversible de aumento de energía interna por compresión)}\\
& && && && -\left(\mathbf{\tau}:\nabla\mathbf{v}\right) &&\qquad\text{(Cambio irreversible de aumento de energía interna por disipación viscosa)}
\end{alignat}$$

Haciendo uso de la definición termodinámica de energía internal, $\hat{\mathcal{U}} = \hat{\mathcal{H}} - p\hat{V}$, y teniendo en cuenta que la entalpía se puede considerar una función de la temperatura y la presión, $d\hat{\mathcal{H}} = \hat{C}_p dT +\left[\hat{V} - T\left(\frac{\partial \hat{V}}{\partial T}\right)_p\right]dp$, podemos expresar la ecuación de cambio de energía interna en función de la temperatura:

$$\rho \hat{C}_p \frac{\partial T}{\partial t} + \rho\hat{C}_p\mathbf{v}\cdot\nabla T = -\left(\nabla\cdot \mathbf{q}\right) - \left(\frac{\partial \ln{\rho}}{\partial\ln{T}}\right)_p\left(\frac{\partial p}{\partial t} +\mathbf{v}\cdot\nabla p\right)-\left(\mathbf{\tau}:\nabla\mathbf{v}\right)$$

Esta ecuación es de gran utilidad en Ingeniería Química ya que permite obtener el cambio de energía en terminos de la temperatura del fluido, lo que es un parámetro observable y medible en diversas aplicaciones.

Aquí consideramos dos suposiciones: (1) el término de discipación viscosa es despreciable, ya que en general es sólo importante en fluidos con gradientes de velocidad enormes, y (2) se considera a un fluido con densidad contante y por lo tanto el tercer término de la derecha de la ecuación se elimina $\left(\left(\frac{\partial \ln{\rho}}{\partial\ln{T}}\right)_p=0\right)$, quedando:

$$\rho \hat{C}_p \frac{\partial T}{\partial t} + \rho\hat{C}_p\mathbf{v}\cdot\nabla T = -\left(\nabla\cdot \mathbf{q}\right)$$

Por ultimo, aplicando esta ecuación a nuestro problema unidimensional, utilizando la ecuación de Fourier para describir el flux de calor por conducción, un perfil de velocidad flujo pistón con una velocidad fija $v_0$ y agregando un término de fuente por covección natural como un termino de fuente homogéneo, tenemos:

$$\rho \hat{C}_p \frac{\partial T}{\partial t} = k \frac{\partial^2 T}{\partial x^2} - \rho \hat{C}_p v_0 \frac{\partial T}{\partial x} + S$$

Esta ecuación esta sujeta a la condición inicial:

$$ T(x,t=0) = T_{in}$$

Y a las condiciones de borde:

En $x=0$ (CB1) fijamos la temperatura de entrada de Nitrógeno (Dirichlet):

$$ T(x=0,t) = T_{in} $$

En $x = L$ (CB2) utilizamos una condicion de salida para lo que seteamos un gradiente de temperatura nulo:

$$ \frac{d T}{d x}(x=L,t) = 0$$

Hemos escrito la transferencia de calor por convección natural como un término de fuente homogéneo, $S$ (W $\textrm{m}^{-3}$), pero en realidad es un fenómeno que ocurre en la superficie de la tubería. Para encontrar el término fuente volumétrico, realizamos un balance diferencial sobre un elemento de cilindro diferencial de espesor $\Delta x$: 

$$ S = \frac{\text{flux de calor}\times\text{área de transferencia diferencial}}{\text{volumen de elemento diferencial}} = \frac{-h(T-T_\text{aire})(\pi d_i \Delta x)}{\pi \frac{d_i^2}{4} \Delta x} = \frac{-4 h(T-T_\text{aire})}{d_i} $$

### Grilla

Generamos una grilla regular unidimensional (1-D) como se muestra en la Figura 2, creando $N$ puntos a lo largo de la tubería que representan los centros de $N$ volúmenes de control (VC). La distancia entre los puntos es $\Delta x = \delta x$, la cual es también el ancho de cada VC. La distancia entre el centro del volumen inicial y final y el borde de la tubería es de $\Delta x/2$ (mitad del ancho de un VC).

<p align="center">
<img src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_2_Seccion_1.1_c.png">
</p>

En la Figura 2 hemos resaltado un volumen de control de interés, cuyo centro hemos designado con la letra $P$, y el cual representa a cualquier volumen de control interno en nuestra grilla. También designamos los centros de los volúmenes de control vecinos con las letras $W$ and $E$ (west and east, en inglés) y definimos las fronteras o planos, ubicadas en puntos intermedios entre $WP$ y $PE$ e identificadas con las letras minusculas $w$ y $e$, respectivamente. 

### Discretización

Discretizamos la ecuación diferencial utilizando el método de volúmenes finitos. Comenzamos por integrar en el espacio la ecuación diferencial en el volúmen de control con punto central $P$:

$$ \begin{alignat}{5}
&\int_{V_P}\frac{\partial}{\partial t} \rho C_p T d V && && && &&\qquad\text{(Acumulacion de energia en volumne P)}\\
& &&+ \int_{V_P} \rho C_p v_0 \frac{\partial T}{\partial x} d V && && &&\qquad\text{(Transport neto de energia por conveccion)}\\
& && && - \int_{V_P} k \frac{\partial^2 T}{\partial x^2} d V && &&\qquad\text{(Transporte neto de energia por conduccion)}\\
& && && && = \int_{V_P} S d V &&\qquad\text{(Produccion neta de energia en volumen P)}
\end{alignat}$$

Un paso fundamental del método de volumenes finitos  es convertir las integrales volumétricas que aparecen en nuestra aproximación a integrales de superficie en los volumnes de control. Para esto se utiliza el teorema de la divergencia o teorema de Gauss, el que expresa que el flujo saliente de un campo vectorial a través de una superficie cerrada es igual a la integral de volumen de la divergencia sobre la región dentro de esta misma superficie. El teorema de la divergencia en su forma general para multiple dimensiones se define como:

$$ \int_{V} \left(\nabla\cdot\mathbf{F}\right)d V = \int_{\partial V} \left(\mathbf{F}\cdot\vec{n}\right)d S$$

En nuestro caso se trata de un problema unidimensional en la coordenada $x$, en la coordenada $x_{i+1/2}$ se encuentra la forntera $e$ y en la coordenada $x_{i-1/2}$ la frontera $w$.Aplicando teorema de Gauss al segundo y tercer término:

$$ \int_{V_P} \rho C_p v_0 \frac{\partial T}{\partial x} d V = {\left( \rho C_p v_0 \frac{\partial T}{\partial x} \right)}_e - {\left(\rho C_p v_0 \frac{\partial T}{\partial x}\right)}_w $$

$$ \int_{V_P} k \frac{\partial^2 T}{\partial x^2} d V = {\left(k \frac{\partial^2 T}{\partial x^2} \right)}_e - {\left(k \frac{\partial^2 T}{\partial x^2} \right)}_w$$

Definimos la cantidad promedio aproximada de nuestra variable desconocida, la temperatura $T$, dentro de nuestro volumen de control, como:

$$ T_i(t) = \frac{1}{\Delta x}\int_{x_{i-1/2}}^{x_{i+1/2}} T(t,x) d x$$

y tambien el promedio local del termino de produccion en nuestro volumen de control, como:

$$ S_i(t) = \frac{1}{\Delta x}\int_{x_{i-1/2}}^{x_{i+1/2}} S(t,x) d x$$

Necesitamos evaluar los valores de temperature y de gradientes de temperature en las fronteras del volumen de control, $w$ y $e$ ubicados en $x_{i-1/2}$ y $x_{1+1/2}$, respectivamente, para evaluas el flux de calor por convección y conducción. Para esto recordaremos dos esquemas de interporlación, la interpolación Upwind y la interpolación lineal:

$$ \textrm{Upwind:}\quad T_e =\begin{cases}
T_P &\textrm{ if } (\mathbf{v}\cdot\vec{n})_e>0\\
T_E &\textrm{ if } (\mathbf{v}\cdot\vec{n})_e<0
\end{cases}$$

$$ \textrm{Lineal:}\quad T_e = T_E\lambda_e + T_P(1 - \lambda_e),\quad\textrm{where, }\lambda_e = \frac{x_e - x_P}{x_E - x_P}$$

De esta forma podemos escribir la ecuación diferencial como:

$$ \rho C_p \frac{\partial T_i(t)}{\partial t} + \frac{\rho C_p v_0}{\Delta x}\left(T(t,x_{i+1/2})-T(t,x_{i-1/2})\right) - k\frac{1}{\Delta x}\left(\frac{\partial T}{\partial x}(t,x_{i+1/2})-\frac{\partial T}{\partial x}(t,x_{i-1/2})\right) = S_i(t)$$

Esta ecuación tambien puede ser escrita en terminos de los indices $W$, $P$, $E$ para los volúmenes de control y las interfaces $w$ y $e$:

$$ \rho C_p \frac{\partial T_P(t)}{\partial t} + \left(\frac{\rho C_p v_0}{\Delta x}T_E(t)\right) - \left(\frac{\rho C_p v_0}{\Delta x}T(t,x_{i-1/2})\right) - k\frac{1}{\Delta x}\left(\frac{\partial T}{\partial x}(t,x_{i+1/2})-\frac{\partial T}{\partial x}(t,x_{i-1/2})\right) = S_i(t)$$

Para el flux de calor por convección utilizamos interpolación lineal para evaluar el valor de la temperature, por ejemplo en la frontera $e$ ubicada en $x_{i-1/2}$:

$$ \begin{alignat}{2}
F^C_{i-1/2} = \rho C_p v_0 T(t,x_{i-1/2}) = & \rho C_p v_0 \frac{\left(T(t,x_{i}) + T(t,x_{i-1})\right)}{2} + O(\Delta x^2)\\
=& \rho C_p v_0 \frac{\left(T_i(t) + T_{i-1}(t)\right)}{2} + O(\Delta x^2)\\
\approx & \rho C_p v_0 \frac{\left(T_i(t) + T_{i-1}(t)\right)}{2}
\end{alignat}$$

Realizamos una aproximación analoga para el flux por convección de calor que cruza la frontera $e$, $F^C_{i+1/2}$. 

Para el flux de conducción de calor utilizamos un esquema central de segundo order, por lo que aproximamos las primeras derivadas en la coordenada $x$ por ejemplo para el flux que cruza la frontera $w$ en $x_{i-1/2}$, como:

$$ \begin{alignat}{2}
F^D_{i-1/2} = -k \frac{\partial T}{\partial x}\left(t,x_{i-1/2}\right) =& -k \frac{T(t,x_{i}) - T(t,x_{i-1})}{\Delta x} + O(\Delta x^2)\\
=& -k \frac{T_{i}(t) - T_{i-1}(t)}{\Delta x} + O(\Delta x^2) \\
\approx & -k \frac{T_{i}(t) - T_{i-1}(t)}{\Delta x}
\end{alignat}$$

Realizamos una aproximación análoga para el flux por conducción de calor que cruza la frontera $e$, $F^D_{i+1/2}$. 

Después de que hemos aproximado los flux de calor por conducción y convección, podemos escribir la forma semi-discreta de la ecuación en la que hemos discretizado todos los términos dependientes del espacio (en la coordenada $x$) y también hemos sustituido el término de fuente homogéneo definido mas arriba:

$$ \rho C_p \frac{\partial T_i(t)}{\partial t} + \frac{\rho C_p v_0}{2 \Delta x}\left(T_{i+1}(t)-T_{i-1}(t)\right) - \frac{k}{\Delta x^2}\left(T_{i+1}(t)-2 T_{i}(t)+T_{i-1}(t)\right) = \frac{-4 h(T_i(t)-T_\text{aire})}{d_i}$$

Agrupamos los coeficientes para cada variable de temperatura en la grilla:

$$ \rho C_p \frac{\partial T_i(t)}{\partial t} + \left[\frac{\rho C_p v_0}{2 \Delta x} - \frac{k}{\Delta x^2}\right]T_{i+1}(t) + \left[\frac{-\rho C_p v_0}{2 \Delta x} - \frac{k}{\Delta x^2}\right]T_{i-1}(t) + \left[\frac{2 k}{\Delta x^2} + \frac{4 h}{d_i}\right]T_i(t) = \frac{4 hT_\text{aire}}{d_i}$$

Nos referimos a este método en el que sólo discretizamos los términos en el espacio de nuestro problema a los valores iniciales y de contorno  como Método de Lineas (ML). En el ML, las ecuacione diferenciales parciales se discretizan en todas excepto una de las dimensiones (usualmente el tiempo) para luego integrar el problema semi-discreto como un sistem de ecuaciones diferenciales ordinarias (EDO) o un sistema de ecuaciones diferenciales algebraicas (EDA).

De manera alternativa, también podemos discretizar la derivada en el tiempo, para lo que utilizamos un esquema explicito Euler hacia delante:

$$ T^{n+1} = T^n + f\left(t_n,T^n\right)\Delta t$$

Discretizando la derivada en el tiempo de la temperatura en la ecuación anterior, obtenemos:

$$ T_i^{n+1} = T_i^{n} + \Delta t\left[\left(-\frac{v_0}{2 \Delta x} + \frac{k}{\Delta x^2\rho C_p}\right)T_{i+1}^n + \left(\frac{v_0}{2 \Delta x} + \frac{k}{\Delta x^2\rho C_p}\right)T_{i-1}^n + \left(-\frac{2 k}{\Delta x^2\rho C_p} - \frac{4 h}{\rho C_p d_i}\right)T_i^n + \frac{4 hT_\text{aire}}{\rho C_p d_i}\right]$$

Por último discretizamos las condiciones de borde, que estan definidas por:

$$T(x=0,t) = T_{in}$$

$$\frac{d T}{d x}(x=L,t) = 0$$

Discretizamos las condiciones de borde y obtenemos en $x=0$:

$$T_1 = T_{in}$$

y en $x=L$:

$$\frac{T_{N+1} - T_{N}}{\Delta x} = 0$$
 
$$ T_{N+1} = T_{N} $$

Evaluando la ecuacion discretizada en el volúmen de control N:

$$ T_N^{n+1} = T_N^{n} + \Delta t\left[\left(-\frac{v_0}{2 \Delta x} + \frac{k}{\Delta x^2\rho C_p}\right)T_{N+1}^n + \left(\frac{v_0}{2 \Delta x} + \frac{k}{\Delta x^2\rho C_p}\right)T_{N-1}^n + \left(-\frac{2 k}{\Delta x^2\rho C_p} - \frac{4 h}{\rho C_p d_i}\right)T_N^n + \frac{4 hT_\text{aire}}{\rho C_p d_i}\right]$$

$$ T_N^{n+1} = T_N^{n} + \Delta t\left[\left(-\frac{v_0}{2 \Delta x} + \frac{k}{\Delta x^2\rho C_p}\right)T_{N}^n + \left(\frac{v_0}{2 \Delta x} + \frac{k}{\Delta x^2\rho C_p}\right)T_{N-1}^n + \left(-\frac{2 k}{\Delta x^2\rho C_p} - \frac{4 h}{\rho C_p d_i}\right)T_N^n + \frac{4 hT_\text{aire}}{\rho C_p d_i}\right]$$

$$ T_N^{n+1} = T_N^{n} + \Delta t\left[\left(\frac{v_0}{2 \Delta x} + \frac{k}{\Delta x^2\rho C_p}\right)T_{N-1}^n + \left(-\frac{v_0}{2 \Delta x} -\frac{k}{\Delta x^2\rho C_p} - \frac{4 h}{\rho C_p d_i}\right)T_N^n + \frac{4 hT_\text{aire}}{\rho C_p d_i}\right]$$

### Solución de problema 1-D in Python


#### Referencias:
Bird - heat conservation chapter ?

Ferziger, Joel H., Milovan Perić, and Robert L. Street. Computational methods for fluid dynamics. Springer, 2019. Chapters ?

Versteeg, H K, and Malalasekera, W, An Introduction to Computational Fluid Dynamics - The Finite Volume Method. Pearson Prentice Hall, 2007, 2nd edition.