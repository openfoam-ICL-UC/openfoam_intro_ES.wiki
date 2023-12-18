En esta sección aplicaremos el método de volúmenes finitos a un problema a los valores iniciales y de contorno unidimensional que describe tranferencia de calor por conducción y convección de un fluido y su enfriamieno por covección natural.

Consideramos una tubería circular de largo $L$ (1 m) y diámetro interno $d_i$ (0.0508 m) en la cual se transporta un líquido criogénico, en este caso Nitrógeno líquido (LN2) a 70 K y presion atmosférica (101325 Pa). La tubería tiene un ancho de pared muy delgado, por lo cual se considerará que el diámetro externo e interno son aproximadamente iguales. El fluido entra a la tubería en $x=0$ a una temperatura $T_{in}$ (K) de 70 K y se calienta por convección natural a medida que se tranporta a lo largo de la tubería, ya que la temperatura de los alrededores $T_{aire}$ (298.15 K) es mayor a la temperatura del fluido. El perfil de velocidad del fluido dentro de la tubería alcanza un perfil de velocidad estacionario. Por simplicidad, asumiremos que podemos describir el perfil de velocidad como flujo pistón, es decir, que es independiente de la coordenada axial y radial y con un valor fijo de $v_0$ (0.1 m $\textrm{s}^{-1}$).

<p align="center"> 
<img width="600" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_1_Seccion_1.1_c.png"/>
</p>

Las propiedades termofísicas del fluido y parámetros del problema:

- Coeficiente de transferencia de calor por convección natural, h = 25 $\text{W m}^{-2}~\text{K}^{-1}$ 
- Densidad del fluido, $\rho$ = 838.645 $\text{kg m}^{-3}$
- Viscosida, mu = 0.00022 Pa s
- Conductividad térmica, k = 0.16 $\text{W m}^{-1}~\text{K}^{-1}$ 
- Capacidad calorífica a presión constante, Cp = 2014.03 $\text{J kg}^{-1}~\text{K}^{-1}$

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

Esta ecuación es de gran utilidad en Ingeniería Química ya que permite obtener el cambio de energía en terminos de la temperatura del sistema, un parámetro observable y medible en diversas aplicaciones.

Aquí consideramos dos suposiciones: (1) el término de discipación viscosa es despreciable, ya que en general es sólo importante en fluidos con gradientes de velocidad enormes, y (2) se considera a un fluido con densidad contante y por lo tanto el tercer término de la derecha de la ecuación se elimina $\left(\left(\frac{\partial \ln{\rho}}{\partial\ln{T}}\right)_p=0\right)$, quedando:

$$\rho \hat{C}_p \frac{\partial T}{\partial t} + \rho\hat{C}_p\mathbf{v}\cdot\nabla T = -\left(\nabla\cdot \mathbf{q}\right)$$

Por último, aplicando esta ecuación a nuestro problema unidimensional, y utilizando la ecuación de Fourier para describir el flux de calor por conducción, un perfil de velocidad flujo pistón con una velocidad fija $v_0$ y considerando un término de fuente por covección natural como un termino de fuente homogéneo ($S$), tenemos:

$$\rho \hat{C}_p \frac{\partial T}{\partial t} = k \frac{\partial^2 T}{\partial x^2} - \rho \hat{C}_p v_0 \frac{\partial T}{\partial x} + S$$

Esta ecuación esta sujeta a la condición inicial:

$$ T(x,t=0) = T_{in}$$

Y a las condiciones de borde:

En $x=0$ (CB1) fijamos la temperatura de entrada de Nitrógeno (Dirichlet):

$$ T(x=0,t) = T_{in} $$

En $x = L$ (CB2) utilizamos una condición de salida para lo que seteamos un gradiente de temperatura nulo:

$$ \frac{d T}{d x}(x=L,t) = 0$$

Hemos escrito la transferencia de calor por convección natural como un término de fuente homogéneo, $S$ (W $\textrm{m}^{-3}$), pero en realidad es un fenómeno que ocurre en la superficie de la tubería. Para encontrar el término fuente volumétrico, realizamos un balance diferencial sobre un elemento de cilindro diferencial de espesor $\Delta x$: 

$$ S = \frac{\text{flux de calor}\times\text{área de transferencia diferencial}}{\text{volumen de elemento diferencial}} = \frac{-h(T-T_\text{aire})(\pi d_i \Delta x)}{\pi \frac{d_i^2}{4} \Delta x} = \frac{-4 h(T-T_\text{aire})}{d_i} $$

### Grilla

Generamos una grilla regular unidimensional (1-D) como se muestra en la Figura 2, creando $N$ puntos a lo largo de la tubería que representan los centros de $N$ volúmenes de control. La distancia entre los puntos es $\Delta x = \delta x$, la cual es también el ancho de cada volumen de control. La distancia entre el centro del volumen inicial y final y el borde de la tubería es de $\Delta x/2$ (mitad del ancho de un volumen de control).

<p align="center">
<img src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_2_Seccion_1.1_c.png">
</p>

En la Figura 2 hemos resaltado un volumen de control de interés, cuyo centro hemos designado con la letra $P$, y el cual representa a cualquier volumen de control interno en nuestra grilla. También designamos los centros de los volúmenes de control vecinos con las letras $W$ and $E$ (west and east, en inglés) y definimos las fronteras o planos, ubicadas en puntos intermedios entre $WP$ y $PE$ e identificadas con las letras minusculas $w$ y $e$, respectivamente. 

### Discretización

Discretizamos la ecuación diferencial utilizando el método de volúmenes finitos. Comenzamos por integrar en el espacio la ecuación diferencial en el volumen de control con punto central $P$:

$$ \begin{alignat}{5}
&\int_{V_P}\frac{\partial}{\partial t} \rho C_p T d V && && && &&\qquad\text{(Acumulación de energía en volumen P)}\\
& &&+ \int_{V_P} \rho C_p v_0 \frac{\partial T}{\partial x} d V && && &&\qquad\text{(Transporte neto de energía por convección)}\\
& && && - \int_{V_P} k \frac{\partial^2 T}{\partial x^2} d V && &&\qquad\text{(Transporte neto de energía por conducción)}\\
& && && && = \int_{V_P} S d V &&\qquad\text{(Producción neta de energía en volumen P)}
\end{alignat}$$

Un paso fundamental del método de volumenes finitos  es convertir las integrales volumétricas que aparecen en nuestra aproximación a integrales de superficie en los volumnes de control. Para esto se utiliza el teorema de la divergencia o teorema de Gauss, el que expresa que el flujo saliente de un campo vectorial a través de una superficie cerrada es igual a la integral de volumen de la divergencia sobre la región dentro de esta misma superficie. El teorema de la divergencia en su forma general para multiple dimensiones se define como:

$$ \int_{V} \left(\nabla\cdot\mathbf{F}\right)d V = \int_{\partial V} \left(\mathbf{F}\cdot\vec{n}\right)d S$$

En nuestro caso se trata de un problema unidimensional en la coordenada $x$, donde en $x_{i+1/2}$ se encuentra la forntera $e$ y en $x_{i-1/2}$ la frontera $w$. Aplicando teorema de Gauss al segundo y tercer término:

$$ \int_{V_P} \rho C_p v_0 \frac{\partial T}{\partial x} d V = {\left( \rho C_p v_0 T A\right)}_e - {\left(\rho C_p v_0 T A\right)}_w $$

$$ \int_{V_P} - k \frac{\partial^2 T}{\partial x^2} d V = {\left(- k A\frac{\partial T}{\partial x} \right)}_e - {\left(- k A\frac{\partial T}{\partial x} \right)}_w$$

$A$ es el área transversal de la frontera del volumne de control.

Definimos la cantidad promedio aproximada de nuestra variable desconocida, la temperatura $T$, dentro de nuestro volumen de control, como:

$$ T_P(t) = \frac{1}{\Delta V}\int_{V_P} T d V$$

y también el promedio local del término de producción en nuestro volumen de control, como:

$$ S_P(t) = \frac{1}{\Delta V}\int_{V_P} S d V$$

$\Delta V$ es el volumen del volumne de control P.

Necesitamos evaluar los valores de temperatura y de gradientes de temperatura en las fronteras del volumen de control ($e$ y $w$), para evaluar el flux de calor por convección y conducción. Para esto consideramos dos esquemas de interporlación, la interpolación Upwind y la interpolación lineal:

$$ \textrm{Upwind:}\quad T_e =\begin{cases}
T_P &\textrm{ if } (\mathbf{v}\cdot\vec{n})_e>0\\
T_E &\textrm{ if } (\mathbf{v}\cdot\vec{n})_e<0
\end{cases}$$

$$ \textrm{Lineal:}\quad T_e = T_E\lambda_e + T_P(1 - \lambda_e),\quad\textrm{where, }\lambda_e = \frac{x_e - x_P}{x_E - x_P}$$

Para el flux de calor por convección utilizamos interpolación lineal para evaluar el valor de la temperature, por ejemplo en la frontera $w$ ubicada en $x_{i-1/2}$:

$$ \begin{alignat}{2}
F^C_w = \left(\rho C_p v_0 T\right)_w = & \rho C_p v_0 \frac{\left(T_P + T_W\right)}{2} + O(\Delta x^2)\\
\approx & \rho C_p v_0 \frac{\left(T_P + T_W\right)}{2}
\end{alignat}$$

Realizamos una aproximación analoga para el flux por convección de calor que cruza la frontera $e$, $F^C_e$. 

Para el flux de conducción de calor utilizamos un esquema central de segundo order, por lo que aproximamos las primeras derivadas en la coordenada $x$. Por ejemplo, para el flux que cruza la frontera $w$ en $x_{i-1/2}$, como:

$$ \begin{alignat}{2}
F^D_w = \left(-k \frac{\partial T}{\partial x}\right)_w =& -k \frac{T_P - T_W}{\Delta x} + O(\Delta x^2)\\
\approx & -k \frac{T_P - T_W}{\Delta x}
\end{alignat}$$

Realizamos una aproximación análoga para el flux por conducción de calor que cruza la frontera $e$, $F^D_e$. 

Después de que hemos aproximado los flux de calor por conducción y convección, podemos escribir la forma semi-discreta de la ecuación en la que hemos discretizado todos los términos dependientes del espacio (en la coordenada $x$). Utilizamos las definiciones de cantidades promedio en el volumen de control para el término de acumulacion y el término de fuente homogéneo definidos mas arriba reordenamos los términos:

$$ \rho C_p \frac{\partial T_P}{\partial t} = - \frac{\rho C_p v_0}{2 \Delta x}\left(T_E-T_W\right) + \frac{k}{\Delta x^2}\left(T_E-2 T_P+T_W\right) - \frac{4 h(T_P-T_\text{aire})}{d_i}$$

Desde esta ecuación es posible agrupar los términos para cada variable de temperatura en la grilla ($T_{W},~T_{P},~T_{E}$) y resolver el problema utilizando un integrador para problemas a los valores iniciales (sistema de EDOs), como los disponibles en MATLAB (e.g., ode15s) or Python (e.g., solve_ivp) para problemas a los valores iniciales. Nos referimos a este método en el que sólo discretizamos los términos en el espacio de nuestro problema a los valores iniciales y de contorno como Método de Lineas (ML). En el ML, las ecuaciones diferenciales parciales se discretizan en todas excepto una de las dimensiones (usualmente el tiempo) para luego integrar el problema semi-discreto como un sistem de ecuaciones diferenciales ordinarias (EDO) o un sistema de ecuaciones diferenciales algebraicas (EDA).

En nuestra derivación, continuaremos por discretizar la derivada en el tiempo, para lo que integramos la ecuación para un paso de tiempo $\Delta t$:

$$ \int_t^{t+\Delta t} \rho C_p \frac{\partial T_P}{\partial t}d t = -\int_t^{t+\Delta t} \frac{\rho C_p v_0}{2 \Delta x}\left(T_E-T_W\right) d t + \int_t^{t+\Delta t} \frac{k}{\Delta x^2}\left(T_E-2 T_P+T_W\right) d t - \int_t^{t+\Delta t}\frac{4 h(T_P-T_\text{aire})}{d_i} dt$$

Evaluamos el término del lado izquierdo designando con $n$ el tiempo en $t$ y $n+1$ el tiempo en $t + \Delta t$: 

$$ \int_t^{t+\Delta t} \rho C_p \frac{\partial T_P}{\partial t}d t = \rho C_p (T_P^{n+1} - T_P^n)$$

Para evaluar el lado derecho de la ecuación, se utiliza una combinación de la temperatura en el tiempo $t$ y el tiempo $t + \Delta t$: 

$$ \int_t^{t+\Delta t} T_P dt = \left[\theta T_P^{n+1} + \left(1-\theta\right)T_P^n \right]\Delta t$$

Si el valor es $\theta = 0$ se utiliza la temperatura en el tiempo antiguo $t$ (n) lo que genera un esquema de discretización **explícito**.

Si el valor es $0<\theta <1$ se utiliza una combinación de la temperatura en los tiempos $t$ y $t+\Delta t$ (n+1) lo que genera un esquema de discretización **implicito**.

Si el valor es $\theta = 1$ se utiliza la temperatura en el tiempo nuevo $t+\Delta t$ (n+1) lo que genera un esquema de discretización **implicito completo**

Si $\theta = 1/2$ se utiliza el promedio de temperatura entre estos dos tiempos lo que genera un esquema de discretización **Crank-Nicolson**.

Para nuestro ejemplo utilizaremos un esquema explicito Euler hacia delante ($\theta=0$):

$$ \rho C_p \frac{T_P^{n+1} - T_P^n}{\Delta t} = - \frac{\rho C_p v_0}{2 \Delta x}\left(T_E^n-T_W^n\right) + \frac{k}{\Delta x^2}\left(T_E^n-2 T_P^n+T_W^n\right) - \frac{4 h(T_P^n-T_\text{aire})}{d_i}$$

$$ \frac{\rho C_p \Delta x}{\Delta t} T_P^{n+1} = \left(-\frac{\rho C_p v_0}{2} + \frac{k}{\Delta x}\right)T_E^n + \left(\frac{\rho C_p v_0}{2} + \frac{k}{\Delta x}\right)T_W^n + \left(\frac{\rho C_p \Delta x}{\Delta t} -2\frac{k}{\Delta x} - \frac{4 h \Delta x}{d_i}\right)T_P^n + \frac{4 h\Delta x}{d_i}T_\text{aire}$$

Podemos definir los siguientes coeficientes:

$$ a_P T_P^{n+1} = a_E T_E^n + a_W T_W^n + a_P' T_P^n + S_u$$

$$ a_P = \frac{\rho C_p \Delta x}{\Delta t}$$

$$ a_E = -\frac{\rho C_p v_0}{2} + \frac{k}{\Delta x}$$

$$ a_W = \frac{\rho C_p v_0}{2} + \frac{k}{\Delta x}$$

$$ S_p = - \frac{4 h \Delta x}{d_i}$$

$$ a_P' = a_P - (a_E + a_W) + S_p$$

$$ S_u = \frac{4 h \Delta x}{d_i}T_\text{aire}$$

Esta ecuación puede expresarse el forma matricial:

$$ a_P \mathbf{T}^{n+1} = \mathbf{A}\mathbf{T}^n = \mathbf{b}$$

Esta ecuación utiliza una discretización hacia adelante en el tiempo y un esquema de diferencias centrales en el espacio (FTCS en inglés) y produce oscilaciones en problemas que combinan difusión y convección. Es posible reducir el espaciado ($\Delta x$) para obtener una solución sin oscilaciones, pero puede requerirse un número no práctico de celdas en la grilla. 

Existen propiedades del esquema de discretización que deben cumplirse para obtener resultados fisicamente realistas para una grilla dada:
- Conservativeness: Consistencia del flux dejando un volumen de control a través de una frontera y entrando al volumen de control vecino por la misma frontera. Esto esta definido por en método de sicretización implementado.
- Boundedness: Scarborough criterion es condición suficiente para la convergencia de un método iterativo ya que produce matrices con diagonales dominantes. 

$$ \frac{\sum |a_{nb}|}{|a_P'|} ~\leq 1 \text{ en todos los nodos};~< 1 \text{ en un nodo al menos}$$

Además, otro requisito necesario para boundedness es que todos los coeficientes de la ecuación discretizada tengan el mismo signo (en general positivos). Lo que fisicamente producirá que el aumento de la variable en un volumen de control genere su aumento en los volumen de control vecinos. 

- Transportivess: Se considera la dirección de flujo y la magnitud del número de celda Peclet utilizando como largo característico $\Delta x$:

$$ Pe = \frac{\text{velocidad de transporte por convección}}{\text{velocidad de transporte por difusión}} = \frac{\rho u}{(\rho \alpha)/\Delta x}$$

En la discretisación FTCS, si se utiliza 100 volúmenes de control y los parametros del problema a resolver obtenemos valores de $Pe \approx 10557$ y valores en los volúmenes de control internos de $a_E = -84436.8$, $a_W = 84468.8$ y $a_P' = 422212.4$. Por lo tanto esperamos que este esquema de discretización produzca oscilaciones. Se observa que para que se cumplan las condiciones necesarias de todos los coeficientes positivos se requiere que $Pe < 2$, lo que sólo puede cumplirse para este fluido si disminuye la velocidad o el espaciado de la grilla de manera significativa. 

Existen otros esquemas de discretización que generan propiedades más favorables, aquí utilizaremos un esquema Upwind. Para lo que discretizamos el término de transport de calor por convección nuevamente en la frontera $w$ y $e$ ubicada en $x_{i-1/2}$ y $x_{i+1/2}$ para el caso de $u_0 > 0$:

$$ \begin{alignat}{2}
F^C_w = \left(\rho C_p v_0 T\right)_w = & \rho C_p v_0 T_W + O(\Delta x)\\
\approx & \rho C_p v_0 T_W
\end{alignat}$$

$$ \begin{alignat}{2}
F^C_e = \left(\rho C_p v_0 T\right)_e = & \rho C_p v_0 T_P + O(\Delta x)\\
\approx & \rho C_p v_0 T_P
\end{alignat}$$

Mientras que mantenemos un esquema central para el transporte de calor por conducción. Re construyendo la ecuación discretizada y utilizando nuevamente un esquema explicito Euler hacia delante ($\theta=0$) para el tiempo, tenemos:

$$ \rho C_p \frac{T_P^{n+1} - T_P^n}{\Delta t} = - \frac{\rho C_p v_0}{\Delta x}\left(T_P^n-T_W^n\right) + \frac{k}{\Delta x^2}\left(T_E^n-2 T_P^n+T_W^n\right) - \frac{4 h(T_P^n-T_\text{aire})}{d_i}$$

$$ \frac{\rho C_p \Delta x}{\Delta t} T_P^{n+1} = \left(\frac{k}{\Delta x}\right)T_E^n + \left(\rho C_p v_0 + \frac{k}{\Delta x}\right)T_W^n + \left(\frac{\rho C_p \Delta x}{\Delta t} -\rho C_p v_0 -2\frac{k}{\Delta x} - \frac{4 h \Delta x}{d_i}\right)T_P^n + \frac{4 h\Delta x}{d_i}T_\text{aire}$$

Podemos definir los siquientes coeficientes:

$$ a_P T_P^{n+1} = a_E T_E^n + a_W T_W^n + a_P' T_P^n + S_u$$

$$ a_P = \frac{\rho C_p \Delta x}{\Delta t}$$

$$ a_E = \frac{k}{\Delta x}$$

$$ a_W = \rho C_p v_0 + \frac{k}{\Delta x}$$

$$ S_p = - \frac{4 h \Delta x}{d_i}$$

$$ a_P' = a_P - (a_E + a_W) + S_p$$

$$ S_u = \frac{4 h \Delta x}{d_i}T_\text{aire}$$

Por último discretizamos las condiciones de borde, que estan definidas por:

- CB1 (volumen de control 1):

$$T(x=0,t) = T_{in} \rightarrow T_1^n = T_{in}$$

Sustituyendo en la ecuación discretizada:

$$ \rho C_p \frac{T_1^{n+1} - T_1^n}{\Delta t} = - \frac{\rho C_p v_0}{\Delta x}\left(T_1^n-T_{in}\right) + \frac{1}{\Delta x}\left(k\left(\frac{T_2^n-T_1^n}{\Delta x}\right) - k\left(\frac{T_1^n - T_{in}}{\Delta x/2}\right)\right) - \frac{4 h(T_1^n-T_\text{aire})}{d_i}$$

Reordenando términos:

$$\frac{\rho C_p\Delta x}{\Delta t} T_1^{n+1} = \left(\frac{k}{\Delta x}\right)T_2^n + \left(\frac{\rho C_p\Delta x}{\Delta t} - \rho C_p v_0-\frac{3 k}{\Delta x} -\frac{4 h\Delta x}{d_i}\right)T_1^n + \left(\rho C_p v_0 + \frac{2 k}{\Delta x}\right)T_{in} + \frac{4 h \Delta x}{d_i}T_{aire}$$

$$ a_P = \frac{\rho C_p \Delta x}{\Delta t}$$

$$ a_E = \frac{k}{\Delta x}$$

$$ a_W = 0$$

$$ S_p = - \rho C_p v_0 -\frac{2 k}{\Delta x} - \frac{4 h \Delta x}{d_i}$$

$$ a_P' = a_P - (a_E + a_W) + S_p $$

$$ S_u = \left(\rho C_p v_0 + \frac{2 k}{\Delta x}\right)T_{in} + \frac{4 h \Delta x}{d_i}T_{aire}$$

- CB2 (volumen de control N):

$$\frac{d T}{d x}(x=L,t) = 0 \rightarrow \frac{T_{N+1/2} - T_{N}}{\Delta x/2} = 0 \rightarrow T_{N+1/2}^n = T_N^n$$

Sustituyendo en la ecuación discretizada:

$$ \rho C_p \frac{T_N^{n+1} - T_N^n}{\Delta t} = - \frac{\rho C_p v_0}{\Delta x}\left(T_N^n-T_{N-1}^n\right) + \frac{1}{\Delta x}\left(k\left(\frac{T_{N+1/2}^n-T_N^n}{\Delta x/2}\right) - k\left(\frac{T_N^n - T_{N-1}^n}{\Delta x}\right)\right) - \frac{4 h(T_N^n-T_\text{aire})}{d_i}$$

$$ \rho C_p \frac{T_N^{n+1} - T_N^n}{\Delta t} = - \frac{\rho C_p v_0}{\Delta x}\left(T_N^n-T_{N-1}^n\right) + \frac{1}{\Delta x}\left(0 - k\left(\frac{T_N^n - T_{N-1}^n}{\Delta x}\right)\right) - \frac{4 h(T_N^n-T_\text{aire})}{d_i}$$

Reordenando términos:

$$\frac{\rho C_p\Delta x}{\Delta t} T_N^{n+1} = \left(\frac{\rho C_p\Delta x}{\Delta t} - \rho C_p v_0 -\frac{k}{\Delta x} -\frac{4 h\Delta x}{d_i}\right)T_N^n + \left(\rho C_p v_0 + \frac{k}{\Delta x}\right)T_{N-1}^n + \frac{4 h \Delta x}{d_i}T_{aire}$$

$$ a_P = \frac{\rho C_p \Delta x}{\Delta t}$$

$$ a_E = 0$$

$$ a_W = \rho C_p v_0 + \frac{k}{\Delta x}$$

$$ S_p = - \frac{4 h \Delta x}{d_i}$$

$$ a_P' = a_P - (a_E + a_W) + S_p $$

$$ S_u = \frac{4 h \Delta x}{d_i}T_{aire}$$

### Implementación

Ambos esquemas se discretizan e implementan en Python utilizando la aplicación en línea Jupyter Notebook.

La resolución de este problema de convección de calor forazada 1-D no estacionaria con un esquema de discretización de diferencias centrales se encuentra [aquí](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/notebooks/tuberia_conveccion_1D_FVM_Central.ipynb). Puedes verificar que el resultado produce oscilaciones, como también modificar los valores de la velocidad y del espaciado de la grilla para obtener una solución sin oscilaciones.

La resolución de este problema utilizando un esquema de discretización de diferencias centrales para el término de conducción y un esquema de discretización Upwind para el término de convección se encuentra [aquí](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/notebooks/tuberia_conveccion_1D_FVM_Upwind.ipynb). Con este ejemplo seguiremos trabajando para visualizar la solución del perfil de temperatura a lo largo de la tubería y calcular cantidades de interés ingenieril en Jupyter Notebook.

#### Referencias:

Bird, R. Byron, Stewart, Warren E., and Lightfoot, Edwin N. Transport Phenomena. John Wiley & Sons Inc., 2006, Revised 2nd Edition.

Ferziger, Joel H., Milovan Perić, and Robert L. Street. Computational methods for fluid dynamics. Springer, 2019.

Versteeg, H K, and Malalasekera, W, An Introduction to Computational Fluid Dynamics - The Finite Volume Method. Pearson Prentice Hall, 2007, 2nd edition.