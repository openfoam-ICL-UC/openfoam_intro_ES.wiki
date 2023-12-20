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

![fig4.1-T](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/9cfb093b-88d5-47e7-8e0f-c45579695e05)

### 2.2 Filtros

#### 2.2.1 Calculator: cálculo de propiedades aritméticas a partir de los campos disponibles

En muchas oportunidades, la imagen por defecto no entrega mucha información útil o de interés directamente. Para esto, es posible aplicar filtros a la imagen para calcular distintos tipos de cantidades de interés ingenieril. Por ejemplo, imaginemos que queremos calcular el flux de energía térmica transportado por convección

$$ F_{conv} = \rho \hat{c}_p T \mathbf{v} $$

Para esto, podemos utilizar el filtro Calculator, llamar a la cantidad "F_e" 

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/455679fe-390f-4ca8-98ac-cb9f51782e79)

Es posible aplicar nuevos filtros sobre filtros anteriores, o aplicar filtros desde los resultados originales. Para esto último, se debe seleccionar el archivo "foam.foam" una vez más desde Pipeline Browser, y además presionar el "ojo" cerca de Calculator1 para dejar de mostrar los resultados del cálculo de flux de energía térmica por convección. 

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/c7ca0b9e-341f-499e-8a7c-e2445f1f8f63)

#### 2.2.2 Contour: gráfico de curvas de nivel

El filtro Contour permite graficar curvas de nivel y como estas cambian con el tiempo. Esto genera "iso-superficies" que muestran la región del dominio que se encuentra a una temperatura específica a largo del tiempo. Podemos aplicar el filtro Contour para examinar cómo la temperatura del tubo va evolucionando de manera radial. 

* Hacemos clic en foam.foam
* Seleccionamos el campo de temperatura, "T", para visualizar la temperatura.
* Hacemos clic en `Filters > Common > Contour`
* Seleccionamos `Contour By` **T** y eliminamos el valor por defecto en las `Isosurfaces¬
* Agregamos los siguientes valores a las `Isosurfaces`:
![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/02080132-bfe9-4e3a-8ee6-f5a72acf2cd1)
* Hacemos clic en "Apply" y apareceran varias capas cerca de las paredes para el tiempo "Time 0.1".
* Presionamos el botón "Play" para ver como las superficies se van moviendo hacia adentro y hacia la entrada.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/590adaa0-2697-496f-a395-ed069a467bab)

La siguiente figura muestra los gráficos de contorno o iso-superficies de la temperatura luego de 6 segundos comenzada la simulación. Los resultados clarifican la evolución espacial del perfil de temperatura con el tiempo.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/fd91fd75-4b0a-45ae-9def-c7f3c19485ea)

#### 2.2.3 Clip: definir subconjuntos del dominio 

El filtro Clip permite recortar los resultados a una región de interés delimitada por el final o comienzo (opción Invert) del sistema de coordenadas. Por ejemplo, si deseáramos graficar la sección de la tubería dentro de la primera mitad del largo de entrada, $0 \leq z \leq 5D$:

* Hacemos clic en foam.foam
* Hacemos clic en `Filters > Common > Clip`
* Hacemos clic en el botón "Z Normal" de la carpeta properties para generar un plano normal al eje axial de la tubería.
* Especificamos el origen del vector normal en el punto $(x, y, z) = (0, 0, 0.25)$
* Hacemos clic en la opción "Invert" para seleccionar el intervalo entre el origen del sistema de coordenadas y el origen del vector normal.
* Hacemos clic en el botón Apply para aplicar el filtro
* De-seleccionamos la casilla "Show Plane" de Plane Parameters para dejar de mostrar el plano.
* Hacemos clic en el botón Reset, con dos flechas diagonales cruzadas, para ajustar la visualización 

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/f40c207c-e6c5-4052-9578-f1268b6522ce)

* Navegamos en el menú de Properties hasta seleccionar el botón "Data Axes Grid" para mostrar las coordenadas del paralelepípedo que contiene al dominio recortado.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/3e832d78-bd48-4317-b919-ae95f47ce8bc)

#### 2.2.4 Slice: definir subconjuntos del dominio 

El filtro Slice permite reducir la dimensionalidad de la visualización mediante la intersección de un plano con el dominio. Esto es muy útil para poder visualizar perfiles con algún tipo de simetría. Asumiendo que existe simetría angular en la convección de calor en una tubería 3-D, es interesante explorar el perfil de temperatura y velocidades en dos planos. 

Primero, cortaremos la tubería con un plano para un ángulo fijo. Como Paraview tiene un sistema de coordenadas cartesianas por defecto, esto quedará representado como un plano normal a la coordenada $x$ o a la coordenada $y$. Si existe simetría angular, cualquiera de estos planos dará un perfil equivalente. Cortaremos la tubería con un plano normal al eje $x$:

* Eliminar de Pipeline Browser otros filtros existentes, excepto foam.foam
* Hacer clic en foam.foam, seleccione en Mesh Regiones `internalMesh` y en Cell Arrays, todas las variables. Luego haga clic en el menú del extremo superior de la pantalla: Filters > Common > Slice.slic
* El plano por defecto será normal al eje $x$. Esto se puede ver en el menú Properties, que tiene un vector normal $\hat{n} = (1, 0 ,0)$.
* De-seleccione la casilla "Show Plane" y luego haga clic en Apply.
* Para obtener una vista entendible del sistema, haga clic en el botón +X del tercer menú, y luego rote el dominio 90 grados a la derecha:

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/2049aec8-7828-4014-840b-872bd77e86dd)

Usted visualizará la geometría de la tubería y el perfil de temperatura en colores. 

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/e452e50d-0a11-4b93-b550-9c8f9b39a6e2)

Si hace clic en "Play" podrá visualizar la evolución de temperatura dentro de la tubería. Al final de la simulación, se observa que cerca de la entrada la temperatura es mínima, y a medida que el flujo circula se desarrolla la capa límite de temperatura.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/b598e9fe-874a-4a9b-9d5e-c8268799cb1f)

Dado que la temperatura de las paredes es sustancialmente más alta que en el resto del dominio, la escala de temperatura oscurece el incremento de temperatura en el eje $z$. Para poder corregir esto, buscamos en el menú Properties la sección **Coloring**, y luego hacemos clic en el botón "c" con dos flechas. Esto permite ingresar un rango de temperatura personalizado. Escogemos 70-72 como rango personalizado, y luego observamos como cambia el perfil.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/7ed111a2-be12-4122-9f5c-3d0c450a7850)

El perfil obtenido es visualmente más atractivo y permite observar con mayor claridad la evolución axial de la temperatura. No obstante, no entrega el valor real de la temperatura de la pared.

#### 2.2.7 Glyph: gráfico de perfiles de velocidad

Esta vista es muy útil para visualizar perfiles de velocidad. Para esto, utilizaremos el filtro **Glyph** sobre el filtro **Slice**.

* Hacemos clic en Pipeline Browser > Slice1
* Hacemos clic en Filters > Common > Glyph
* En Properties, seleccionamos Orientation Array > U. Esto generará flechas que representan el vector velocidad en cada punto.
* Opcionalmente, puede seleccionar en **Scale Array** el campo U, y luego Scale by Magnitude.
* Si lo desea, "de-seleccione" de Pipeline Browser" la vista del Slice para dejar de ver el perfil de temperatura.
* Haga zoom a la región de entrada, y encontrará un perfil de flujo pistón.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/25580ceb-73e0-4e8a-9a25-5f3364ea92a8)

* Muévase a la salida de la tubería arrastrando la imagen hacia la derecha con el mouse, para visualizar cómo se va desarrollando un perfil turbulento [que pareciera seguir la ley 1/7](https://www.sciencedirect.com/science/article/pii/S0096300304000050).

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/6c5369a0-8283-43aa-a079-31abdaeb5ac3)

#### 2.2.8 Plot over line: definir subconjuntos del dominio 

Imaginemos que efectivamente queremos verificar la velocidad axial en función del radio para distintos puntos en la tubería: en una región a la entrada $z_1 = 0.25 m$, y a la salida de la tubería, $z_2 = 1 m$. Comenzamos con $z_2$:

* Hacemos clic en Pipeline Browser > foam.foam.
* En Mesh Regions, seleccionamos únicamente patch/outlet
* Hacemos clic en Filters > Data Analysis > Plot Over Line
* En Line Parameters, Ingresamos las coordenadas de dos puntos de una recta que cruce desde $-r$ a $r$. Por ejemplo, 

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/c8ce49cf-8a98-485d-8fe8-1902d492f7c6)

* Hacemos clic en Apply
* Bajamos a Series Parameters, y solo seleccionamos la velocidad en axial, **U_Z**. En el eje $y$, se muestra la velocidad axial, y en el eje $z$ una coordenada que es $0$ en $r = -R$ y $2R$ en $r = R$.
* Notamos que emerge un perfil pseudo-parabólico, con un gradiente lineal cerca de las paredes mostrando el efecto de la capa límite.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/2d1f1799-24a1-4c5f-9e2e-19786a953ecf)

* Para encontrar el perfil en $z = 0.25m$, debemos primero hacer clic en Pipeline Browser > foam.foam, seleccionar en Mesh Regions la región **internalMesh** y hacer clic en Apply.
* Luego, hacemos clic en PlotOverLine1 de Pipeline Browser, modificamos la coordenada $z$ del vector normal a 0.25 y hacemos clic en Apply.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/9d570407-c9fc-491b-92e1-4d1f2ed9b414)

Aparecerá un perfil de velocidades muy similar a lo que se esperaría de un flujo turbulento que sigue la ley $1/7$, donde existe un gran gradiente de velocidad cerca de las paredes, y lejos un flujo con una velocidad aproximadamente constante.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/4620e083-641a-4b9c-8f77-95ace4abf874)

#### 2.2.9 Integrate Variables + PlotDataOverTime 

El primer filtro permite calcular propiedades promedio en volúmenes y superficies de interés. El segundo filtro permite calcular la evolución temporal de una variables. La combinación de ambos filtros permiten encontrar la evolución temporal de una cantidad promedio, que suele ser relevante para balances de propiedad macroscópicos.

Por ejemplo, si se desea calcular la temperatura promedio a la salida de la tubería en función del tiempo, realizamos lo siguiente:

* Clic en Pipeline Browser > foam.foam
* Seleccionamos en "Mesh Regions" exclusivamente `patch/outlet`, en Cell Arrays la temperatura `T` y hacemos clic en "Apply".

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/9f25a616-b167-4373-946e-2ebdab40f302)
* Clic en Pipeline Browser > foam.foam una vez más
* Clic en Filters > Data Analysis > IntegrateVariables.
* Marque la casilla "Divide Cell data By Volume" en Properties, y luego Apply.
* En la ventana de la derecha, seleccione el menú desplegable a la derecha de "Attribute" y cambie "Point" por "Cell".

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/8b133ed7-6108-4294-90fc-b38dbc3ea5a2)

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/f1e55a2b-0533-45e0-991d-67796679ca04)

* Haga clic en la celda donde aparece la temperatura arriba a la derecha.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/07598332-c2f1-4d85-b01e-a25e128f12bd)

* Haga clic en Filters > Data Analysis > Plot Data Over Time, luego en el menú desplegable Field Association marque Cells, y finalmente presione el botón Apply.

* Aparecerá a la derecha un gráfico en que no se ve muy bien la temperatura promedio. Vaya a Series Parameters y de-seleccione el cuadro cerca de la variable Area (stats). Esto mejorará la estética del gráfico de la evolución de la temperatura promedio a la salida del cilindro en función del tiempo.

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/a6abc5b5-bd1e-4d4b-bddb-ed5987c9c942)

## Códigos functionObject para calcular cantidades de interés ingenieril en OpenFOAM

### Cálculo de flujo de calor a través de las paredes

El flujo de calor que ingresa a través de las paredes de la tubería se define como

$$ \dot{Q_w} = \int_S - (\hat{\mathbf{n}} \cdot \mathbf{q}) dS = \int_S  (\mathbf{n} \cdot k \nabla T) dS $$

Donde $k$ es la conductividad térmica del fluido que circula por dentro de la pared.

El cálculo de flujo de calor se puede realizar en tres grandes pasos:

1. Calcular el gradiente de temperatura en la pared con un functionObject en el diccionario system/controldict
2. Integrar el producto punto entre el gradiente de temperatura y el vector normal en la superficie
3. Reconstruir el flujo de calor multiplicando el gradiente de temperatura por la conductividad térmica efectiva, $k_eff = k + k_t = 0.16 W/mK + 0.9 W/mK = 1.16 W/mK$.

Para realizar esto, se requiere incorporar dos `functionObjects` en el diccionario `functions` del archivo `system/controlDict`. El siguiente código muestra la implementación de los `functionObjects` de OpenFOAM

```c++
functions
{
    gradT
    {
        // Parámetros obligatorios

        // Nombre del objeto
        type            grad;
        libs            (fieldFunctionObjects);

        // Variable dependiente sobre la cual aplicar
        // el functionObject
        field           T;

        // Nombre del campo resultante al aplicar
        // el objeto
        result          gradT;

        // Establecer region0 por defecto
        region          region0;

        // Generar un campo gradT por cada temperatura
        writeControl    writeTime;
    }

    dTdn
    {
        // Nombre del objeto
        // surfaceFieldValue permite realizar operaciones
        // aritméticas con campos escalares
        type            surfaceFieldValue;
        
        // Estándar
        libs            (fieldFunctionObjects);

        // Escribir los resultados de la operación integral
        // por cada tiempo almacenado
        writeControl    writeTime;

        // Guardar los resultados en un archivo
        // dentro de la carpeta postProcessing
        log             yes;

        // No guardar los campos
        writeFields     no;

        // Tipo de región: en este caso,
        // es patch porque se opera la integral
        // sobre una frontera
    
        regionType      patch;

        // Nombre de la frontera: walls, representando
        // la pared de la tubería. Esto debe ser consistente
        // con los nombres en la carpeta
        // constant/polyMesh
        name            walls;

        // Esta operación, dentro de las surfaceFieldValue,
        // integra el producto punto entre el campo
        // vectorial y el vector normal de la superficie
        operation       areaNormalIntegrate;

        fields
        (
            // vector gradiente de temperatura
            gradT
        );
    }
}
```

Los archivos producidos por el primer functionObject, [grad](https://www.openfoam.com/documentation/guides/latest/doc/guide-fos-field-grad.html) es el nuevo campo escalar gradT, representando el gradiente de temperatura, en toda la grilla. Este valor se pueden examinar en los directorios donde se almacena la solución, desde el tiempo 0.1 en adelante. Por ejemplo,

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/1ff03313-3153-41a1-a759-885446633b75)

El archivo de salida del segundo `functionObject`, [surfaceFieldValue](https://www.openfoam.com/documentation/guides/latest/doc/guide-fos-field-surfaceFieldValue.html) se encuentra en la carpeta postProcessing/dTdn/surfaceFieldValue.dat

![image](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/33637198/675cb97e-79aa-40d9-8a46-9e06ade7eced)

#### Referencias

[Nilsson, Post-procesamiento con ParaView](https://www.tfd.chalmers.se/~hani/kurser/OS_CFD_2022/lectureNotes/03_paraFoamTutorial.pdf)

[OpenFOAM: User Guide: Function Objects](https://www.openfoam.com/documentation/guides/latest/doc/guide-function-objects.html#:~:text=Function%20objects%20are%20OpenFOAM%20utilities%20to%20ease%20workflow,screen%2C%20or%20generating%20text%2C%20image%20and%20field%20files.)