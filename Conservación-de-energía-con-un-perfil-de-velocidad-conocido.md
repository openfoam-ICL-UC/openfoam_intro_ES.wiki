[Intro al problema]

<p align="center"> 
<img width="600" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_1_Seccion_1.1_c.png"> 
</p>
<p align="center"> Figure 1 </p>

<figure>
  <img width="600" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_1_Seccion_1.1_c.png"/>
  <figcaption>This is my caption text.</figcaption>
</figure>


[Explicacion de ecuacion diferencial de calor y reducccion a ecuacion final a usar]

$$\rho \hat{C}_p\frac{\partial T}{\partial t} = k \frac{\partial^2 T}{\partial x^2} - \rho \hat{C}_p v_0 \frac{\partial T}{\partial x} + S$$

$$ S = \int_V -h(T-T_\text{aire}) dV$$

Consideramos una grilla unidimensional

<p align="center">
<img src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/Fig_2_Seccion_1.1_c.png">
</p>
<p align="center"> Figure 2 </p>
