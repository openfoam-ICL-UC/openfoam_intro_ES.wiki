## Tutorial: Aplicación de flujo de trabajo en OpenFOAM para caso de evaporación multicomponente

En este tutorial, usted aplicará el flujo de trabajo en OpenFOAM que fue visto en la sesiones 1.2 y 2.1 a un nuevo caso, partiendo con un tutorial disponible en OpenFOAM de un problema en dos dimensiones (2-D). Además, usted conocerá un nuevo solver disponible en OpenFOAM, icoReactingMultiphaseInterFoam, y de su utilidad para resolver problemas incompresibles de N especies con cambio de phase. Por último, usted pondrá en práctica los conceptos revisados durante el Workshop, como lo son el uso de comandos básicos del terminal y uso de comandos OpenFOAM para la utilización de aplicaciones disponibles en la librería.

1. Modelo físico y matemático para el problema de evaporación multicomponente

El problema físico considerar agua 

[agregar figura]

El problema matemático describiendo este sistema físico considera la conservación de masa, energía y momentum. La ecuación de continuidad para la fase gas y la fase líquida esta dada por:

$$\frac{\partial \rho_g \alpha_g}{\partial t} + \nabla\cdot\rho_g \alpha_g \mathbf{v} = \Gamma_{lg}$$

$$\frac{\partial \rho_l \alpha_l}{\partial t} + \nabla\cdot\rho_l \alpha_l \mathbf{v} = -\Gamma_{lg}$$

Aquí, $\alpha$ es la fracción volumétrica de una fase y $l$ y $g$ son sub-índices refiriéndose a la fase líquida y gas, respectivamente. La suma de la fracción volumétricas de todas las fase es igual a 1 ($\sum_\varphi \alpha_\varphi = 1$). Además, $\rho$ es la densidad, $\mathbf{v}$ la velocidad y el término $\Gamma_{lg}$ representa la transferencia de masa entre fases debido al cambio de fase del agua, de agua líquida a agua vapor o viceversa. Para describir el cambio de fase de agua se utiliza el modelo:

$$\Gamma_{lg} = \alpha_l C \left(T - T_{sat}\right),\quad\text{si}\quad T > T_{sat}$$

$$\Gamma_{lg} = \alpha_v C \left(T - T_{sat}\right),\quad\text{si}\quad T < T_{sat}$$

en el que si la temperature de la mezcla en mayor a la temperatura de saturación ($T_{sat}$), agua se evapora, y si la temperatura de la mezcla es menor a la temepratura de saturación, agua condensa.

La ecuación de conservación de especies en cada fase ($\varphi$) esta dada por:

$$\frac{\partial \rho_\varphi \alpha_\varphi Y_i^\varphi}{\partial t} + \nabla\cdot\left(\rho_\varphi \alpha_\varphi Y_i^\varphi \mathbf{v}\right) - \nabla \rho_\varphi \alpha_\varphi D_{i,\varphi} \nabla Y_i^\varphi = \frac{d m_i}{dt}$$

donde $Y_i^\varphi$ es la fracción másica de la especies i en la fase $\varphi$, $D_{i,\varphi}$ es el coeficiente de difusión de la especie i en la fase $\varphi$ y $\frac{d m_i}{d t}$ es el término fuente de masa por especie debido al cambio de fase.

La ecuación de conservación de energía global esta dada por:

$$\frac{D\left(\rho_m C_{p,m} T\right)}{D t} - k_{eff}\nabla^2 T = S_{lg}$$

donde se utiliza la derivada sustancial, que esta difinida por:
$$\frac{D\left(\rho_m C_{p,m} T\right)}{D t} = \left(\frac{\partial}{\partial t} + \mathbf{v}\cdot\nabla\right)\left(\rho_m C_{p,m} T\right)$$

$\rho_m$ es la densidad de la mezcla, $C_{p,m}$ es la capacidad calorífica de la mezcla, $T$ es la temperatura de la mezcla, $k_{eff}$ es la conductividad térmica efectiva, y $S_{lg}$ representa el término fuente de transferencia de energía en la interface líquido/gas. 

La ecuación de conservación de momentum global está dada por:

$$\frac{\partial\rho_m \mathbf{v}}{\partial t} + \nabla\cdot\left(\rho_m\mathbf{v}\mathbf{v}\right) = -\nabla P_{rgh} + \mu_{eff}\nabla^2\mathbf{v} + M_{lg}$$

donde $P_{rgh} = p - \rho_m \mathbf{g} h$ es la presión menos la presión hidroestática, $\mu_{eff}$ es la viscosidad dinámica efectiva y $M_{lg}$ es término fuente de transferencia de momentum en la interface líquido/gas.  

En este problema resolvemos para una temperatura y una velocidad, ambas de la mezcla líquido-gas, además de las fracciones volumétricas de cada fase y las fracciones másicas por especie. Este problema se encuentra implementado en OpenFOAM por medio del método *Volume Of Fluid* (VOF) y podemos utilizar el *solver* **icoReactingMultiphaseInterFoam** el que permite resolver problemas de N fluidos inmiscibles, incompresibles, no-isotérmicos con cambio de fase y utiliza el método VOF basado en las fracciones volumétricas de las fases.

2. Acceder a shell OpenFOAM

Para poder acceder a las funcionalidades (aplicaciones) de OpenFOAM desde el terminal, debe acceder al *shell* de OpenFOAM, lo que se debe realizar cada vez que se abra un terminal

- Si usted esta trabajando en WSL, abra su terminal y cambie de directorio a su directorio de trabajo de OpenFOAM, en general:

`cd ~/home/"nombre de usuario"/`

Luego, inicie el shell OpenFOAM con el comando:

`openfoa2306`

Si usted es capaz de ejecutar este comando, observará un mensaje que dice:

`OpenFOAM shell session - use 'exit' to quit'`

- Si usted esta trabajando en docker en masOS, abra su terminal y diríjase al directorio que contiene la imagen de OpenFOAM, en general:

`cd ~/docker-OpenFOAM/`

Luego, inicie el *shell* OpenFOAM con el comando:

`openfoam2306-run`

Si usted es capaz de ejecutar este comando, observará un mensaje que dice:

<img width="539" alt="image" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/24412568/dfde935f-de76-4bb9-9906-d911441f4ab9">

y el *prompt* de su terminal cambiará a "opemfoam$".

3. Copiar tutorial de OpenFOAM a su directorio de trabajo.

En el terminal realice la copia recursiva del directorio que contiene el caso "evaporationMultiComponent" y agregue "-coarse" al final del nombre del directorio del caso para identificarlo:

`cp -r $FOAM_TUTORIALS/multiphase/icoReactingMultiphaseInterFoam/evaporationMultiComponent ./evaporationMultiComponent-coarse`

Al ejecutar este comando es importante dejar un espacio en blanco entre el *path* del tutorial y el nuevo nombre del directorio.

También es posible descargar casos tutoriales de OpenFOAM desde la página de [repositorios OpenFOAM](https://develop.openfoam.com/Development/openfoam). Si utiliza esta forma, descargará el direcotrio "evaporationMultiComponent" en formato comprimido, y luego debe descomprimirlo y moverlo a su directorio de trabajo de OpenFOAM.

4. Entrar al directorio de caso e inspeccionar directorios y diccionarios

Una vez que haya copiado el caso tutorial, debe ingresar al directorio del caso desde el terminal con el comando:

`cd evaporationMultiComponent-coarse`

Puede desplegar el contenido del directorio en el terminal con el comando:

`tree -L 2`

Si no tiene `tree` instalado, puede instalarlo en Linux con `sudo apt install tree` o en macOS con `brew install tree`.
Una vez que ejecute el comando tree podrá ver una lista de los directorios y archivos, como lo muestra la siguiente imagen:

<img width="570" alt="image" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/24412568/5174b3ad-f075-4acf-8323-2551a7e93f06">

Observará que el directorio del caso contiene:
- un directorio "0.orig" en el cual se almacenan las condiciones iniciales y de borde originales para cada una de las variables del caso. Debes procurar no borrar el directorio "0.orig" para lo que modificaremos el archivo ejecutable "Allclean".
- el directorio "constant" que continen las propiedades termofísicas y de turbulencia del caso. En este ejemplo de evaporación multicomponente se incluye la descripción de las fases (phaseProperties) y las propiedades termifísicas de cada fase (thermophysicalProperties.gas y thermophysicalProperties.liquid).  
- el directorio "system" que contiene los diccionarios que controlan la construcción de la grilla (blockMeshDict), la configuración de los esquemas de discretización (fvSchemes), la configuración de los algoritmos de solución (fvSolution) y la configuración de los principales controles del caso (controlDict) incluyendo el paso de tiempo, opciones de escritura y librerías adicionales que se pueden cargar durante la ejecución.

También observamos que no aparece un directorio "0" en el directorio del caso. El directorio "0" es necesario para correr el caso por lo que más adelante será necesario generarlo. 

5. Modificar archivos ejecutables "Allrun" y "Allclean"

En el output del comando `tree` o si ejecuta en el terminal el comando `ls` para listar los archivos y directorios dentro del directorio de caso:

`ls`

observará que dos archivos "Allrun" y "Allclean" aparecen en verde, como lo muestra la figura: 

<img width="535" alt="image" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/24412568/fa437419-35ec-473c-99df-2f88ea46b571">

De forma alternativa, si abre su explorador de archivos en el directorio del caso puede observar que estos dos archivos tienen el logo "exec"

<img width="637" alt="image" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/24412568/83023c3d-bfac-4ca0-872f-da2e673a34d8"> 

Si los archivos "Allrun" y "Allclean" no aparecen como archivos ejecutables, debera ejecutar los siguientes comandos en el Terminal desde el directorio "evaporationMultiComponent-coarse" para convertirlos en archivos ejecutables:

`chmod +x Allrun`

`chmod +x Allclean` 

Luego de este paso verifique que los archivos se convirtieron en ejecutables con el comando `ls`.

En el archivo ejecutable "Allclean" agregramos las líneas de comando para remover de manera recursiva (`rm -r`) todos los directorios numéricos que se generarán cuando se ejecute el *solver*, todas los directorios asociados a la descomposición paralela y posprocesamiento, y todos los archivos de registros (*log*), porlo que el archivo "Allclean" incluye las siguientes líneas:

<img width="612" alt="image" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/24412568/4939185d-6ede-4efc-8587-67598ea16324">

Se puede ejecutar el archivo "Allclean" cada vez que queramos limpiar el caso por completo para correlo desde cro con el comando:

`./Allclean`

6. Abrir VSCode para facilitar la inspección y modificación de los diccionarios

Inicia VSCode en el terminal desde el directorio del caso con el comando:

`code .`

Esto abrirá VSCode y mostrará los diferentes directorios (0.orig, constant y system) y archivos ejecutables en nuestro directorio de caso.

<img width="1025" alt="image" src="https://github.com/openfoam-ICL-UC/openfoam_intro_ES/assets/24412568/12991c2e-931c-4034-899a-5db00c4973d4">

7. Configuración de la grilla 2-D

Abra el diccionario "blockMeshDict" de el directorio "system" en VSCode

8. Generacio4n de la grilla 2-D

`blockMesh`

Si desea generar un archivo *log* en el que se guarde el *output* de la aplicación puede utilizar el comando

`blockMesh | tee -a log.blockMesh`

El que guardará el *output* en un archivo de texto e imprimirá en pantalla también.

Inspeccionar directorio y verificar que se generó un nuevo directorio "polymesh"

9. Verificar que la malla se generó correctamente

`checkkMesh | tee -a log.checkMesh`

10. Crear archivo en blanco "foam.foam" para permitir visualización en Paraview

`touch foam.foam`

11. Inspeccionar grilla en ParaView

`paraview foam.foam`

12. Generar directorio "0"

`cp -r 0.orig/ 0/`

13. Inspeccionar condiciones iniciales y de borde en VSCode

[agregar imagenes]

14. Modificar condiciones iniciales con applicacion "setFields"

`setFields`

[agregar explicación]

15. Inspeccionar diccionario "controlDict" en VSCode

[agregar imagen y explicación]

16. Ejecutar solver

`icoReactingMultiphaseInterFoam | tee -a log.icoReactingMultiphaseInterFoam`

17. Una vez que el *solver* termine evise que se generaron directorios para almacenar la solucion desde el tiempo 0 al 0.5 s:

`ls`

18. Cargue en paraview la solución a lo largo del tiempo de este caso y observe el perfil de solución y su evolución para las distintas varibles

19. Cree una copia del caso "evaporationMultiComponent-coarse" con el nombre "evaporationMultiComponent-fine"

`cd ..`

`cp -r evaporationMultiComponent-coarse/ ./evaporationMultiComponent-fine/`

20. Limpie el caso y elimine directorio "0/" y genere una nueva copia del directorio original

`./Allclean`

`rm -r 0/`

`cp -r 0.orig/ 0/`

21. Mofifique el diccionario "blockMeshDict" para generar una grilla mas fina

22. Corra nuevamente el caso desde el comienzo

`blockMesh | tee -a log.blockMesh`

`checkMesh | tee -a log.checkMesh`

`setFields`

`icoReactingMultiphaseInterFoam | tee -a log.icoReactingMultiphaseInterFoam`

24. Genere un nuevo archivo en blanco con un identificador del caso

`rm foam.foam`

`touch foam.foam-fine`

23. En la misma ventana de ParaView que ya se encuentra abierta cargue la solución del nuevo caso

24. Traslade la solución del caso "evaporationMultiComponent-fine" para verlo al lado de la solucion del caso "evaporationMultiComponent-coarse"

[agregar imagenes de variales en tiempo 0.5 s]

25. Compare el perfil de solucion 1-D a la altura $y = 0.075$ con el filtro "PlotOverLine" de Paraview

[agregar imagen]

#### Ejercicios

Puedes practicar repitiendo este mismo procedimiento y generando un nuevo caso con el nombre 'evaporationMultiComponente-"caso"', donde identifiques el caso en el nombre del directorio. Puedes modificar la configuracion de la grilla o condiciones iniciales o de borde, por ejemplo:

a. Aumenta la temperatura de la pared izquierda

b. Aumenta o disminuye el nivel de líquido inicial 
