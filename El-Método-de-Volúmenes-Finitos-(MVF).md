# Pre-requisitos:
En esta sección introduciremos el método de volúmenes finitos. Para comprender a cabalidad esta sección, es deseable tener un conocimiento básico de métodos numéricos y la habilidad de aplicar el método de diferencias finitas para resolver ecuaciones diferenciales ordinarias y parciales. Si usted carece de estos requisitos, ´lo invitamos a desarrollar en el MOOC gratuito [Transferencia de momentum, calor y masa computacional](https://www.coursera.org/teach/transferencia-de-momentum-calor-y-masa-computacional/course/overview).

# Introducción al método de volúmenes finitos

El método de volúmenes finitos es un métódo numérico para resolver ecuaciones diferenciales parciales que describen fenómenos de transporte. El punto de partida de este método es la forma integral de las ecuaciones de conservación. Esto diferencia al método del método de diferencias finitas o elementos finitos, en que se resuelve la forma diferencial de las ecuaciones de conservación. El método consiste en dividir el dominio espacial en un conjunto de volúmenes de control finitos computacionales, sobre los cuales se aplica la ecuación de conservación de la cantidad física que se transporta. Las variables computacionales se almacenan en el centro de cada uno de los volúmenes, y los valores de las variables en las caras del volumen se obtienen mediante interpolación. Luego, se obtiene un sistema de ecuaciones algebraicas que se resuelve para obtener la solución aproximada en cada volumen de control. El método de volúmenes finitos es muy flexible y puede adaptarse a geometrías complejas y condiciones de borde variadas. Además, el método garantiza la conservación global y local de la cantidad física que se transporta. El método de volúmenes finitos se ha aplicado exitosamente a problemas de transferencia de calor por conducción, convección y radiación, tanto en medios homogéneos como heterogéneos, y en diferentes regímenes térmicos.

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

## El método de volúmenes finitos
1. El primer paso consiste en definir volúmenes de control (VC) en una grilla adecuada y se asigna el nodo computacional en su centro. Luego, se asigna Alternativamente, se definen las ubicaciones de los nodos y construir volúmenes de control alrededor de ellos. Esto produce que las caras de los volúmenes de control se encuentren entre medio de dos nodos. En cualquiera de los dos casos, es importante que los VC no se traslapen para garantizar la conservación global. En este curso se favorecerá el primer método. A modo de introducción, se asumirá que el vector velocidad $\mathbf{v}$ y las propiedades termofísicas son conocidas. Para obtener un sistema de ecuaciones algebraicas a partir de la forma integral de las ecuaciones de conservación, se deben aproximar las integrales utilizando diversas fórmulas de cuadratura.

## Fórmulas de cuadratura para aproximar integrales de superficie
El método de volúmenes finitos es aplicable a sistemas 1-D, 2-D y 3-D. La superficie del volumen de control consiste de dos (1-D), cuatro (2-D) o seis (3-D) caras planas. El flux neto a través de un volumen de control es la suma de las integrales sobre todas las caras:

$$ \int_S f dS = \sum_k \int_{S_k} f dS $$

donde $f$ es el componente del flux convectivo ($\rho \phi \mathbf{v} \cdot n$) o difusivo ($\Gamma \nabla \phi \cdot \mathbf{n}$) en la dirección normal a la cara del volumen de control. A modo de ilustración, se aplicará el método a un dominio 2-D. Cada nodo tiene cuatro vecinos: a la derecha o este (E), a la izquierda u oeste (W), hacia adelante o hacia el norte (N) y hacia atrás o sur (S), como se muestra en la Figura 1. 

![2-D-grid-ferziger](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/cc0e3b0e-8daf-4a43-893d-44e38338453e)

Figura 1: Ilustración de un volúmen de control (VC) en una grilla cartesiana 2-D. _Reimpreso de Ferziger et al. Computational methods for fluid dynamics. Springer, 2019._

Nótese que en estricto rigor, para cada cara es necesario conocer el valor de $f$ en cada punto de la cara. Esta información no está disponible directamente, ya que la en la grilla se almacenan únicamente los valores de la variable $\phi$ en los centros de las caras. Por lo tanto, es necesario aplicar una aproximación en dos niveles:

* La integral de aproxima en términos de los valores de las variables en uno o más puntos de cada cara
* Los valores de $f$ en toda la cara se aproximan a los valores nodales o del centro del VC.

### Regla del punto medio
La aproximación más simple es la regla del punto medio, en donde la integral se aproxima por el producto el integrando evaluado al centro de la cara por el área de la cara. Sin perder generalidad, se ejemplificarán las fórmulas de discretización para la cara hacia la derecha del nodo, $e$. Estas fórmulas son válidas para todas las caras del VC. El flujo que sale por la cara hacia el este, denominada $e$, por el mecanismo $f$ es

$$F_e = \int_{S_e} f dS = \bar{f_e} S_e \approx f_e S_e $$

Donde $S_e$ es el área de la cara este del VC y $f_e$ es el valor de $f$ en el centro de la cara, que a su vez es una aproximación del promedio de $f$ sobre la cara $e$. Esta aproximación de la integral tiene una precisión de segundo orden, siempre que se conozcan $f_e$. Dado que esto no es así, $f_e$ se debe aproximar y para mantener la precisión de segundo orden de la integral, la aproximación de $f_e$ también debe ser de segundo orden.

### Regla trapezoidal
Se requiere el valor de f en las esquinas nor-este (ne) y sureste (se) de la cara de interés. Este método es de segundo orden de precisión

$$ F_e = \int_{S_e} f dS = \bar{f_e} \frac{S_e}{2} (f_{ne} + f_{se})$$

### Regla de Simpson
Se requiere el valor de f en tres puntos: las esquinas nor-este (ne), sureste (se) y en el centro de la cara de interés. Este método es de cuarto orden de precisión. Para que la solución del sistema mantenga el mismo orden de precisión, se requiere aproximar los valores de $f$ con una aproximación de al menos el mismo orden de precisión que la regla de Simpson. Esto se puede lograr ajustando polinomios cúbicos.

$$ F_e = \int_{S_e} f dS = \bar{f_e} \frac{S_e}{6} (f_{ne} + 4f_e f_{se})$$

#### Referencias:

Ferziger, Joel H., Milovan Perić, and Robert L. Street. Computational methods for fluid dynamics. Springer, 2019. Chapters 1 and 4.
