# Pre-requisitos:
En esta sección introduciremos el método de volúmenes finitos. Para comprender a cabalidad esta sección, es deseable tener un conocimiento básico de métodos numéricos y la habilidad de aplicar el método de diferencias finitas para resolver ecuaciones diferenciales ordinarias y parciales. Si usted carece de estos requisitos, ´lo invitamos a desarrollar en el MOOC gratuito [Transferencia de momentum, calor y masa computacional](https://www.coursera.org/teach/transferencia-de-momentum-calor-y-masa-computacional/course/overview).

# Introducción al método de volúmenes finitos

El método de volúmenes finitos es una métódo numérico para resolver ecuaciones diferenciales parciales que describen fenómenos de transporte. El punto de partida de este método es la forma integral de las ecuaciones de conservación. Esto diferencia al método del método de diferencias finitas o elementos finitos, en que se resuelve la forma diferencial de las ecuaciones de conservación. El método consiste en dividir el dominio espacial en un conjunto de volúmenes de control finitos computacionales, sobre los cuales se aplica la ecuación de conservación de la cantidad física que se transporta. Luego, se obtiene un sistema de ecuaciones algebraicas que se resuelve para obtener la solución aproximada en cada volumen de control. El método de volúmenes finitos es muy flexible y puede adaptarse a geometrías complejas y condiciones de borde variadas. Además, el método garantiza la conservación global y local de la cantidad física que se transporta. El método de volúmenes finitos se ha aplicado exitosamente a problemas de transferencia de calor por conducción, convección y radiación, tanto en medios homogéneos como heterogéneos, y en diferentes regímenes térmicos.

## La forma integral de la ecuación de conservación de una cantidad escalar
Antes de introducir el método, es conveniente recordar la forma integral de la ecuación de conservación de una cantidad escalar, tal como la energía o la masa, en un volumen de control $V$:

$$\frac{\partial}{\partial t} \int_V \rho \phi dV + \int_S \rho \phi \mathbf{v} \cdot \mathbf{n} dS = \sum_{k} f_{\phi} $$

Donde el primer término a la izquierda representa la acumulación de la cantidad $\phi$ en el volumen de control y el segundo término representa el transporte neto de $\phi$ por convección. El término del lado derecho representa la suma de todos los mecanismos de transporte diferentes a la convección, más todos los términos de generación y consumo de la cantidad $\phi$. A diferencia del método de diferencias finitas o elementos finitos, el método de volúmenes finitos es un método conservativo. Esto quiere decir que al realizar un balance global de propiedad en todo el dominio computacional, la cantidad se conserva de manera exacta. Esta propiedad es muy útil en Ingeniería de Procesos e Ingeniería Química, particularmente el problemas de flujo compresible donde los perfiles de densidad, temperatura y presión están acoplados.

### Conservación de calor y masa

Para el caso de transferencia de calor o transferencia de masa, siempre existe un término de transporte molecular como sumando en el lado derecho de la ecuación. Para la transferencia de masa, $\phi = c$ y el flux de la especie $A$ está gobernado por la Ley de Fick para transferencia de masa,

$$f_{c} = - \mathfrak{D}_{AB} \nabla c_A$$

donde $\mathfrak{D}_{AB}$ es la difusividad de la especie A en el medio B en una mezcla binaria, y $c_A$ es la concentración de la especie A. Recordemos que el flux de una propiedad es la cantidad de propiedad que fluye por un punto específico del espacio, por unidad de superficie por unidad de tiempo.

Para la conservación de energía, $\phi = \hat{e}$ y la Ley de Fourier gobierna la transferencia de calor por conducción térmica

$$ f_{e} = - k \nabla T $$

## Ecuación de conservación de energía unidimensional en estado estacionario

Ilustraremos el método de volúmenes finitos con un ejemplo sencillo que contiene la mayoría de las técnicas de discretización relevantes en coordenadas cartesianas.

Consideremos el caso de conducción de calor unidireccional en un fluido que circula con una velocidad conocida $v_z \mathbf{\hat{z}}$. El perfil de velocidad se puede asumir como flujo pistón, y la velocidad es suficientemente alta para poder asumir que existe régimen turbulento. Por lo tanto, se asumirá que la temperatura no varía a través de cualquier sección transversal del sistema. A medida que el fluido circula, el fluido se calienta debido a la presencia de calentadores eléctricos en las paredes del conducto. Estas paredes emiten un flux de energía $f_{e, elec}$ que se puede modelar 




