En esta sección aplicaremos el método de volumenes finitos a un problema de contorno unidimensional que describe tranferencia de calor por conducción y convección.
 
Consideramos una tubería circular de largo $L$ y diámetro interno $d_i$ en la cual se transporta un fluido caliente. La tubería tiene un ancho de pared muy delgado, por lo cual se considera que el diámetro externo e interno son aproximadamente iguales. El fluido entra a la tubería en $x=0$ a una temperature $T_{in}$ y se enfría por convección natural a medida que se tranporta por la tubería. 

<p align="center"> 
<img width="600" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_1_Seccion_1.1_c.png"/>
</p>

[Explicacion de ecuacion diferencial de calor y reducccion a ecuacion final a usar]

$$\rho \hat{C}_p\frac{\partial T}{\partial t} = k \frac{\partial^2 T}{\partial x^2} - \rho \hat{C}_p v_0 \frac{\partial T}{\partial x} + S$$

[Aplicar FVM steps to equation]

$$ S = \int_V -h(T-T_\text{aire}) dV$$

Consideramos una grilla unidimensional (1-D) como se muestra en la Figura 2.

<p align="center">
<img src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_2_Seccion_1.1_c.png">
</p>

[Flujos en cada cara del volumne]

