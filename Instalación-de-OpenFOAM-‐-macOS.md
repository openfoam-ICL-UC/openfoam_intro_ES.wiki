## macOS

Instalaremos una versión pre-compilada de OpenFOAM en un contenedor Docker. En Mac, no se necesita instalar una interfaz gráfica de Terminal, ya que utilizas directamente el app Terminal de Mac.

#### Instalación previa

Abrir la app Terminal de Mac para instalar:

[Command line tools:](https://mac.install.guide/commandlinetools/4.html)

`xcode-select --install`

[Homebrew](https://brew.sh/):

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

### Instalación de Docker en macOS

Docker es similar a una maquina virtual, pero es mas rápido y liviano ya que no requiere la instalación de un OS completo dentro de una maquina virtual. Docker utiliza contenedores que se instalan sobre la OS actual a través del programa docker, el cual utiliza componentes del OS para correr el programa que se desea utilizar, en este caso OpenFOAM. 
Para saber más de Docker y como funciona puede revisar los tutoriales en las ["Get started Pages"](https://docs.docker.com/get-started/)

Además, este [tutorial](https://www.youtube.com/watch?v=xXdD-5xxXio) explica en más detalle los pasos descritos aquí para la instalación de OpenFOAM en Docker.

En la siguiente pagina se encuentran las instrucciones oficiales de Docker para su instalación en macOS. 

[Instalacion de Docker Desktop en MAC](https://docs.docker.com/desktop/install/mac-install/)

### Instalación de Visual Studio Code en macOS

Visual Studio Code es un ambiente de desarrollo de código que se puede utilizar para múltiples lenguajes. Está altamente optimizado y se ha convertido en el estándar en programación científica. Es posible aumentar las capacidades del editor con extensiones. 

La instalación de `Visual Studio Code` se realiza de manera directa escribiendo la siguiente línea en la app Terminal de Mac.

`brew install --cask visual-studio-code`

### Instalación de OpenFOAM Docker

OpenCFD Ltd. utiliza [Docker Hub](https://hub.docker.com/u/opencfd) para distribuir contenedores con versiones pre-empacadas, pre-compiladas de OpenFOAM para Linux, macOS y Windows. Estos contenedores permiten que binarios compilados en un OS corran en otro OS sin perdida de desempeño significativa. La imagen disponible de OpenFOAM utiliza la última version de Ubuntu LTS. 

[Instalación de OpenFOAM Docker](https://develop.openfoam.com/Development/openfoam/-/wikis/precompiled/docker)

### Instalación de ParaView

ParaView es un software de visualización de resultados de simulación de mecánica computacional. Este software no viene instalado por defecto en OpenFOAM, y es necesario para poder visualizar y analizar los resultados. 

La instalación de `paraview` se realiza de manera directa escribiendo la siguiente línea en la app Terminal de Mac.

`brew install --cask paraview`

## Uso de OpenFOAM y test de instalación OpenFOAM + ParaView

1. Para poder acceder a las funcionalidades de OpenFOAM desde el terminal, debe comenzar la imagen con el ambiente OpenFOAM.

Primero, abrir Docker desde la carpeta de Applicaciones.

Luego, abrir el app Terminal.

`cd "directorio donde se encuentra openfoam-docker"`

`./openfoam2306-run`

Si usted es capaz de ejecutar este comando, se abrirá un `shell` interactivo con el ambiente OpenFOAM y su terminal cambiará a `openfoam$`.

2. Desde la página de OpenFOAM, dirígase a la carpeta de [tutorial pitzDaily de pimpleFoam](https://develop.openfoam.com/Development/openfoam/-/tree/master/tutorials/incompressible/pimpleFoam/RAS/pitzDaily?ref_type=heads) y descargue el tutorial al directorio de openfoam-docker.

Luego, en el app Terminal cambie el directorio. 

`cd openfoam-master-tutorials-incompressible-pimpleFoam-RAS-pitzDaily/tutorials/incompressible/pimpleFoam/RAS/pitzDaily/`

3. Genere la grilla computacional

`blockMesh`

4. Ejecute el solver `pimpleFoam` para flujo incompresible en estado no estacionario.

`pimpleFoam`

Aparecerán en el terminal muchos números, que representan información de cada iteración del algoritmo. Espere entre 30 segundos y 2 minutos hasta que el algoritmo termine. Notará que aparece el mensaje "End". Si usted escribe el comando

`ls`

Se mostrará una lista de archivos en el directorio, y notará que aparecerán 31 una serie de carpetas entre 0.01 hasta 0.3. Estas carpetas contienen los resultados de la simulación, es decir, la presión y velocidad en función del espacio para cada espaciado de tiempo en donde se guardó la solución. Para visualizar estos resultados, se utiliza ParaView. 

5. Se utiliza ParaView nativamente en macOS para conectarse con las carpetas que contienen la solución del caso. Primero, utilizamos una función de OpenFOAM que permite convertir los archivos de solución a formato VTK. 

`foamToVTK`

Esto genera una nueva carpeta en el directorio del caso con el nombre "VTK" en la cual se encuentran una serie de archivos en formato VTK (.vtm, .vtu, .vtp) para cada tiempo almacenado de la solución.

O alternativamente, se puede crea un archivo en blanco para que permitirá a ParaView conectarse con las carpetas que contienen la solución del caso

`touch foam.foam`

Luego, abrir el app ParaView y cargar los archivos VTK (o archivo en blanco foam.foam) desde la carpeta del caso.

6. En ParaView, se abrirá una ventana de ParaView en que no se mostrará nada inicialmente. 

![Vista de Paraview al momento de abrirse](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/paraview_1.png)

Para mostrar la solución, haga clic en el botón "Apply". En caso de que la simulación se haya ejecutado de manera correcta, usted podrá ver el siguiente perfil de presiones en una malla 2-D. Este perfil representa la presión después de 0.01 segundos iniciada la simulación.

![Perfil de presión después de 0.1 s de simulación para el caso pitzDaily](https://github.com/openfoam-ICL-UC/openfoam_intro_ES/blob/main/Documentacion/Figuras/paraview_2.png)

**¡Felicitaciones!** Usted ha completado de manera exitosa su instalación de OpenFOAM.