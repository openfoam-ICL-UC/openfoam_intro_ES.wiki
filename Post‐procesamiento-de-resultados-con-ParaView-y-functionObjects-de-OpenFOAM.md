## Tutorial: Post-procesamiento de resultados con ParaView y functionObjects

En este tutorial, usted aprenderá a utilizar ParaView para post-procesar resultados de simulaciones obtenidas con OpenFOAM. Estos conocimientos serán transferibles a cualquier objeto que pueda guarderse en formato .VTK. Además, usted aprenderá principios básicos que mejorarán la calidad de sus ilustraciones. Para poder post-procesar un caso de simulación, es necesario contar con resultados para post-procesar. Estos resultados serán los obtenidos durante el día 1 para la Convección de calor 3-D en estado no estacionario en una tubería circular.


#### 1. Ejecutar el caso tuboConv_grande

En primer lugar, usted debe asegurarse de que cuenta con el repositorio en su sistema Linux, Windows Subsystem for Linux o Docker. Para ello:

* Si usted tiene GitHub, simplemente dirígase a la página inicial del repositorio, haga clic en el botón verde "code" y clone el repositorio con el comando git clone [link dek repositorio]
* Si usted no tiene GitHub, dirígase a la misma página, haga clic en el botón verde y luego seleccione "Descargar como .zip". Esto descargará un archivo comprimido con los contenidos del repositorio. Una vez que la descarga finalice, extraiga los contenidos del repositorio, lo que probablemente generará una carpeta. Dentro de esa carpeta, usted encontrará otra carpeta con el contenido del repositorio. Ahora usted debe mover el contenido de esa carpeta al directorio por defecto que se abre en Windows Subsystem for Linux.
* Para encontrar el directorio por defecto, abra WSL y escriba `pwd`. Esto imprimirá la ruta de su carpeta por defecto en Linux.
* Mueva la carpeta del repositorio hacia la carpeta por defecto de Linux. Para esto, haga clic en el explorador de archivos, luego haga clic en la unidad "Linux" o "Ubuntu" en el menú lateral izquierdo, que debería aparecer con el ícono de un pingüino. Esto abrirá la carpeta raíz de Linux, y desde esta carpeta usted podrá navegar a la carpeta por defecto de Linux. Una vez que encuentre se ubique en esa carpeta, copie y pegue la carpeta del repositorio.

Si usted participó de la sesión 1.2 del workshop, probablemente usted ya haya realizado los pasos antes descritos.

Para verificar que la copia del repositorio fue satisfactoria, abra WSL e ingrese el comando `ls`. La carpeta `openfoam_intro_ES-main` o `openfoam_intro_ES` debería aparecer. Dirígase a ese directorio utilizando el comando `cd`, que permite cambiar de directorio:

`cd openfoam_intro_ES-main`

Una vez en el directorio, acceda al espacio de trabajo de openfoam, dirígase al directorio tubeConv_grande y genere la malla utilizando los siguientes comandos:

```
openfoam2306
cd tubeConv_grande
blockMesh
```

Para ejecutar la simulación, usted tiene dos opciones. La primera es ejecutar el solver y guardar el texto de salida de simulación con el siguiente código

`buoyantBoussinesqPimpleFoam > b.log &`

La segunda opción consiste en la forma "estándar" de ejecutar casos de OpenFOAM. Esta consiste en convertir el archivo Allrun en un ejecutable, y luego ejecutarlo. Un archivo será ejecutable si al momento de escribir `ls` aparece en verde. En caso de que aparezca en blanco o usted tenga dudas, puede convertir el archivo `Allrun` en ejecutable, y ejecutarlo, con los siguientes comandos 
 
```
chmod +x Allrun
./Allrun
```

La simulación ejecutará 12 segundos. Una vez terminada la simulación, aparecerá la solución almacenada en 120 pasos de tiempo, entre 0.1 y 12 segundos espaciados por 0.1 segundos. Para poder post-procesar la solución, usted debe crear un archivo vacío `foam.foam`

```
touch foam.foam
```

¡Felicitaciones! usted ha terminado los pasos previos del post-procesamiento

### 2. Post-procesamiento en ParaView

Abra el archivo foam.foam con ParaView desde la línea de comandos

```
paraview foam.foam
```

Se abrirá ParaView y en el menú de navegación a la izquierda aparecerá un archivo con los resultados de su simulación. Haga clic en el botón "Apply".

![fig1_pv_interfaz](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/a09bce04-6ddc-4397-bddf-0846d21329bf)

Al hacer clic en el botón "Apply", aparecerá un pequeño "círculo". Este corresponde a la vista frontal del cilindro sobre el cual se resolvió la convección natural y forzada. Los colores muestran los valores de la presión dinámica en esta frontera, $p' = p\rho$, ya que provienen de un `solver` para fluido incompresible en OpenFOAM.

![fig2-cilindro](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/a6dfa0ee-73b4-4d37-a466-1ca3280337a5)

La interfaz de usuario cuenta con una serie de botones que permiten controlar la visualización. Del menú en la barra superior, utilizaremos principalmente los menús `File`, `View` y `Filters`.

### 2.1 Examinar perfiles de propiedades escalares y vectoriales.

En la tercera barra de abajo hacia arriba, encontrará un menú desplegable para acceder a los campos escalares y vectoriales en el dominio de solución.

![fig3-pv-campos](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/a00aec0a-5af2-4d8f-9cb2-9848acdf335c)

#### Perfiles "punto" y "cubo"

Al hacer clic el menú desplegable, aparecerá una lista con los campos repetidos dos veces: primero con un ícono de "punto" y luego con un ícono de "cubo". La opción "punto" muestra el valor de los campos interpolados en las caras del volumen de control. Esta opción suele ser estéticamente más atractiva, no obstante, implica una transformación de los resultados originales que se obtienen en OpenFOAM. Por otra parte, la opción "cubo" muestra el valor del campo de interés en el punto central del volumen de control. Estos valores son los que se almacenan de manera directa en OpenFOAM.

![fig4-T](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/8590096b-1643-4c9e-bef6-bf2bd2f16698)


####
![fig4.1-T](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/9cfb093b-88d5-47e7-8e0f-c45579695e05)


## Códigos functionObject para calcular cantidades de interés ingenieril en OpenFOAM


### Cálculo de flujo de calor a través de las paredes

El flujo de calor que ingresa a través de las paredes de la tubería se define como

$$ \dot{Q_w} = \int_S - (\hat{\mathbf{n}} \cdot \mathbf{q}) dS = \int_S  (\mathbf{n} \cdot k \nabla T) dS $$

Donde $k$ es la conductividad térmica del fluido que circula por dentro de la pared.

El cálculo de flujo de calor se puede realizar en tres grandes pasos:

1. Calcular el gradiente de temperatura en la pared con un functionObject en el diccionario system/controldict
2. Integrar el producto punto entre el gradiente de temperatura y el vector normal en la superficie



$$ $$


3. Multiplicar el

