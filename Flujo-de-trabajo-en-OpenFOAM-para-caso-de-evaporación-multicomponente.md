## Tutorial: Aplicación de flujo de trabajo en OpenFOAM para caso e evaporación multicomponente

En este tutorial, usted aplicará el flujo de trabajo en OpenFOAM que fue expuesto en la sesiones 1.2 y 2.1 a un nuevo caso, partiendo con un tutorial disponible en OpenFOAM para un problema en dos dimensiones. Además, usted conocerá un nuevo solver disponible en OpenFOAM, icoReactingMultiphaseInterFoam, y de su utilidad para resolver problemas incompresibles de N especies con cambio de phase. Por último, usted pondrá en practica los conceptos revisados durante el Workshop, como lo son el uso de comandos básicos del terminal y uso de comandos OpenFOAM para la utilización de aplicaciones disponibles en la librería.

1. Acceder a `shell` OpenFOAM

Para poder acceder a las funcionalidades (aplicaciones) de OpenFOAM desde el terminal, debe acceder al `shell` de OpenFOAM, lo que se debe realizar cada vez que se abra un terminal

- Si usted esta trabajando en WSL, abrá su terminal y cambie de directorio a su directorio de trabajo de OpenFOAM, en general:

`cd ~/home/"nombre de usuario"/`

Luego, inicie el `shell` OpenFOAM con el comando

`openfoa2306`

- Si usted esta trabajando en docker en masOS, abra su terminal y dirijase al directorio que contiene la imagen de OpenFOAM, en general:

`cd ~/docker-OpenFOAM/`

Luego, inicie el `shell` OpenFOAM con el comando

`openfoam2306-run`