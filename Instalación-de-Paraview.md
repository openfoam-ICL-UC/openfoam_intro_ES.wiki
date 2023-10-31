Para instalar Paraview, se recomienda descargar el software pre-compilado desde el sitio web oficial de Paraview y luego exportar la dirección del archivo ejecutable.

1. Descargar el archivo con wget

2. Extraer el contenido del archivo comprimido con extensión `tar.gz` a un directorio paraview

tar - xvf [nombre del archivo].tar.gz

Se generará un directorio con el mismo nombre del archivo descargado antes de la extensión.tar.gz. Ahora, proceda a navegar a la subcarpeta bin dentro del nuevo directorio de paraview utilizando el comando "cd"

cd [nombre de la carpeta]/bin

Al escribir el comando pwd, usted recibirá el PATH o dirección de donde están almacenados los ejecutables de paraview.

pwd

Seleccione la dirección arrastrando su mouse, presionando control y luego Ctrl+C

Ahora, utilice vim para abrir su archivo .bashrc utilizando el siguiente código

vim $HOME/.bashrc

Presione Ctrl+G para navegar hacia el final del documento, y luego presione la tecla "i" dentro de vim para insertar líneas. * * Navegue con las flechas del teclado hasta el final de la última línea, y luego presione enter.

Finalmente, exporte la ruta donde están los ejecutables de paraview con el comando

export PATH$PATH:[ruta a la carpeta donde esta instalado paraview]/:bin

Salga del modo insert presionando Esc, y luego salga de vim escribiendo el siguiente c[odigo
:wq!

Actualización de drivers NVIDIA o similar

Recientemente, Microsoft hizo posible ejecutar aplicaciones con interfaz gráfica de Linux y mostrar la interfaz gráfica en Windows. Para esto, es importante actualizar el driver de Nvidia a su última versión, ya que versiones del 2022 o anteriores probablemente no tengan esta capacidad habilitada, llevando a errores al momento de ejecutar programas como Paraview.  

https://learn.microsoft.com/en-us/windows/ai/directml/gpu-cuda-in-wsl#install-the-gpu-driver

