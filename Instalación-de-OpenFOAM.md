Windows

La forma más flexible y potente de instalar OpenFOAM en Windows es instalarlo directamente en una distribución de linux dentro de la máquina virtual "Windows Subsystem for Linux". Además, instalaremos la interfaz gráfica Windows Terminal para facilitar la interacción con la línea de comandos Unix de Linux.

### Instalación de Windows Subsystem for Linux (WSL)

Windows Subsystem for Linux (WSL) permite instalar distribuciones de Linux dentro de Windows como un ambiente de desarrollo. La siguiente página es el tutorial oficial de Microsoft para la instalación de Windows Subsystem for Linux. Estas instrucciones instalan la distribución por defecto, Ubuntu, que es adecuada para posteriormente instalar OpenFOAM.

[Instalación de Linux en Windows con WSL](https://learn.microsoft.com/es-es/windows/wsl/install)

Si usted nunca ha utilizado la línea de comando de Linux o quiere asegurarse que configurará bien su WSL, le recomendamos acceder al siguiente tutorial (30 min):

[Entrenamiento: Introducción a Subsistema de Windows para Linux](https://learn.microsoft.com/es-es/training/modules/wsl-introduction/?source=recommendations)

Si aún no lo ha hecho, la primera vez que abra Ubuntu en Windows Subsystem for Linux, deberá usted crear un usuario y contraseña. En caso de tener problemas, visite la siguiente página:
[Configuración de Ubuntu en WSL](https://learn.microsoft.com/es-es/windows/wsl/setup/environment#set-up-your-linux-username-and-password)

### Instalación de Visual Studio Code con la extensión WSL

Visual Studio Code es un ambiente de desarrollo de código que se puede utilizar para múltiples lenguajes. Está altamente optimizado y se ha convertido en el estándar en programación científica. Es posible aumentar las capacidades del editor con extensiones, entre las cuales la más importante es la "WSL" que permite conectar la interfaz gráfica del editor de Windows con el Subsistema de Windows para Linux. 

Siga las instrucciones de la siguiente página de Microsoft Learn para instalar Visual studio Code con la extensión WSL: [https://learn.microsoft.com/es-es/windows/wsl/tutorials/wsl-vscode](https://learn.microsoft.com/es-es/windows/wsl/tutorials/wsl-vscode)

#### Instalación de Terminal Windows

Además de Visual Studio Code, el Terminal Windows es una herramienta invaluable para gestionar su distribución del subsistema de Windows en Linux. Para ello, siga las instrucciones de la subsección opcional ["Instalación de Terminal Windows (opcional)](https://learn.microsoft.com/es-es/windows/wsl/tutorials/wsl-vscode#install-windows-terminal-optional)



### Instalación de pre-requisitos para la instalación de OpenFOAM


### Descargar el código de fuente de OpenFOAM y el software de terceros desde la página oficial de OpenFOAM


### Descomprimir los archivos

`tar -xvf OpenFOAM-v2306.tgz`
`tar -xvf ThirdParty-v2306.tgz`

### Pasos previos a la compilación


### Compilación de OpenFOAM


### Instalación de ParaView


### Test