En esta sección aplicaremos el método de volumenes finitos a un problema a los valores iniciales y de contorno unidimensional que describe tranferencia de calor por conducción y convección de un fluido y su enfriamieno por coveccion natural.

Consideramos una tubería circular de largo $L$ y diámetro interno $d_i$ en la cual se transporta un fluido caliente. La tubería tiene un ancho de pared muy delgado, por lo cual se considera que el diámetro externo e interno son aproximadamente iguales. El fluido entra a la tubería en $x=0$ a una temperature $T_{in}$ y se enfría por convección natural a medida que se tranporta por la tubería ya que la temepratura de los alrededores $T_{aire}$ es menor a la temperatura del fluido. El perfil de velocidad del fuido dentro de la tuberia alcanza un perfil de velocidad estacionario. Por simplicidad, asumiremos que podemos describir el perfil de velocidad como flujo piston, es decir, que es independiente de la coordenada axial y radial y con un valor fijo de $v_0$.

<p align="center"> 
<img width="600" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_1_Seccion_1.1_c.png"/>
</p>

### Ecuacion diferencial y condiciones de borde

[Explicar reduccion de balance de energia micro a esta ecuacion]

$$\rho C_p \frac{\partial T}{\partial t} = k \frac{\partial^2 T}{\partial x^2} - \rho C_p v_0 \frac{\partial T}{\partial x} + S$$

[Aplicar FVM steps to equation]

$$ S = \int_A -h(T-T_\text{aire}) dA$$

### Grilla

Generamos una grilla regular unidimensional (1-D) como se muestra en la Figura 2, creando $N$ puntos a lo largo de la tuberia que representan los centros de $N$ volumenes. La distancia entre los puntos es $\delta x$, la cual es tambien el ancho de cada volumen. La distancia entre el centro del volumen inicial y final y el borde de la tuberia es de $\delta x/2$, la cual es la mitad del ancho de un volumen.

<p align="center">
<img src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_2_Seccion_1.1_c.png">
</p>

En la Figura 2 hemos resaltado un volumen de interes, cuyo centro hemos designado con la letra $P$, y el cual representa a cualquier volumen interno en nuestra grilla. Tambien deginamos los centros de los volumenes vecinos con las letras $W$ and $E$ (west and east, en ingles) y definimos las fronteras o planos que dividen dos volumenes vecinos, ubicadas en puntos intermedios entre $WP$ y $PE$ identificados con las letras minusculas $w$ y $e$, respectivamente. 

### Discretización

Discretizamos la ecuacion dieferencial utilizando el metodo de volumenes finitos. Comenzamos por integrar la equation diferencial en el volumen de control $P$:

$$ \begin{alignat}{5}
&\int_{V_P} \rho C_p \frac{\partial T}{\partial t} d V && && && &&\qquad\text{(Acumulacion de energia en volumne P)}\\
& &&+ \int_{V_P} \rho C_p v_0 \frac{\partial T}{\partial x} d V && && &&\qquad\text{(Transport neto de energia por conveccion)}\\
& && && - \int_{V_P} k \frac{\partial^2 T}{\partial x^2} d V && &&\qquad\text{(Transporte neto de energia por conduccion)}\\
& && && && = \int_{V_P} S d V &&\qquad\text{(Produccion neta de energia en volumen P)}
\end{alignat}$$

Aplicamos el teormera de la divergencia o teorema e Gauss para convertir las integrales volumetricas que representas el transporte de energia en integrales de superficie en nuestro volumne de control P. Esto es al segundo y tercer termino del lado izquierdo de la ecuacion:

$$ \int_{V_P} \rho C_p \frac{\partial T}{\partial t} d V + \int_{\partial V_P} \left(\rho C_p v_0  T\cdot\vec{n}\right)d S - \int_{\partial V_P} \left(k \frac{\partial T}{\partial x}\cdot\vec{n}\right)d S = \int_{V_P} S d V $$

[Continua...]

### Solucion de problema 1-D in Python

[Comentar que en section f se implementa en 3-D en OF el mismo problema]
