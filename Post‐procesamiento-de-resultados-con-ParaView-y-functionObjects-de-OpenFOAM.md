## Tutorial: Post-procesamiento de resultados con ParaView y functionObjects

En este tutorial, usted aprenderá a utilizar ParaView para post-procesar resultados de simulaciones obtenidas con OpenFOAM. Estos conocimientos serán transferibles a cualquier objeto que pueda guarderse en formato .VTK. Además, usted aprenderá principios básicos que mejorarán la calidad de sus ilustraciones. Para poder post-procesar un caso de simulación, es necesario contar con resultados para post-procesar. Estos resultados serán los obtenidos durante el día 1 para la Convección de calor 3-D en estado no estacionario en una tubería circular.


#### 1. Ejecutar el caso tuboConv_grande

En primer lugar, usted debe asegurarse de que cuenta con el repositorio en su sistema Linux, Windows Subsystem for Linux o Docker. 
* Si usted tiene GitHub, simplemente dirígase a la página inicial del repositorio, haga clic en el código y clone el repositorio con el comando git clone [link dek repositorio]
* Si usted no tiene GitHub, dirígase a la misma página, haga clic en el botón verde y luego seleccione "Descargar como .zip". Esto descargará un archivo comprimido con los contenidos del repositorio. Una vez que la descarga finalice, extraiga los contenidos del repositorio, lo que probablemente generará una carpeta. Dentro de esa carpeta, usted encontrará otra carpeta con el contenido del repositorio.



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

