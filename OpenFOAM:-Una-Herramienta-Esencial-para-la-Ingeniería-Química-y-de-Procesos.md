# OpenFOAM: Una Herramienta Esencial para la Ingeniería Química y de Procesos

## ¿Qué es OpenFOAM?

OpenFOAM significa manipulación y operación de campos de código abierto o bien "_Open-source Field Operation And Manipulation_" por sus siglas en inglés.
OpenFOAM es una caja de herramientas C++ para el desarrollo de programas personalizados para la resolución numérica de problemas de mecánica de los medios continuos, incluyendo de manera prominente la dinámica de fluidos computacional (CFD)³. Además, OpenFOAM cuenta con utilidades de preprocesamiento (o _pre-processing_) y postprocesamiento (o _post-processing_).

OpenFOAM es un software gratuito y de código abierto desarrollado principalmente por OpenCFD Ltd desde 2004¹. Tiene una amplia base de usuarios en la mayoría de las áreas de ciencias e ingeniería, tanto en organizaciones comerciales como académicas¹.

## ¿Por qué es relevante para la Ingeniería Química y de Procesos?

OpenFOAM es relevante para la ingeniería química y de procesos debido a su amplia gama de características que pueden resolver desde flujos de fluidos complejos que involucran reacciones químicas, turbulencia y transferencia de calor, hasta acústica, mecánica sólida y electromagnetismo¹.

En el campo específico de la ingeniería química y de procesos, OpenFOAM ofrece funcionalidades para una variedad de aplicaciones⁴. Estas incluyen:

- **Flujos multifásicos segregados**: Representación mediante el método volumen del fluido (VoF, _Volume of Fluid_) de múltiples fluidos inmiscibles, simulando el movimiento de la interfaz, la ruptura, las fuerzas viscosas e inerciales.
- **Flujos multifásicos dispersos**: Simulación de tipo Euler-Euler de fases dispersas, con modelado de interfaz a escala sub-grilla, transferencia de calor y masa. Adecuado para flujos de burbujas, inyección de vapor y lechos de partículas fluidizadas, etc.
- **Partículas**: Modelamiento Lagrangiano totalmente acoplado tanto para flujos de partículas dispersas como densas. Simulación de combustión o enfriamiento por pulverización, fluidización densa, dispositivos de separación y filtración, etc.
- **Modelamiento Termodinámico**: Varios modelos termodinámicos y de transporte, incluyendo efectos del gas real, propiedades líquidas y sólidas.
- **Turbulencia**: Ecuaciones de Navier-Stokes promediadas por Reynolds (_RANS, Reynolds-averaged Navier-Stokes equations_), cierres por esfuerzos, simulación de remolinos a gran escala (_LES, Large eddy simulations_), modelos multifásicos y modelos extensivos para fronteras.
- **Transferencia de Calor**: Simulación conjugada de transferencia de calor en múltiples regiones fluido/sólido. Convección natural. Acoplamiento y modelado en fronteras.
- **Reacciones**: Simulación de flujos reactivos turbulentos simples y en una fase y en múltiples fases. Esto entrega una variedad de enfoques para el modelamiento de lacombustión.

Estas características hacen que OpenFOAM sea una herramienta valiosa para los ingenieros químicos y de procesos que buscan realizar simulaciones detalladas y precisas en su trabajo⁴. 

## OpenFOAM nos permite contribuir al desarrollo científico y tecnológico del mundo desde el análisis de los fenómenos de transporte

En la mayoría de los programas de estudio de Ingeniería Química, la dinámica de fluidos computacional (CFD, por sus siglas en inglés) está ausente. No obstante, como ingenieras e ingenieros químicos nos encontramos resolviendo fenómenos de transporte de calor, masa y momentum todo el tiempo. Uno de los motivos de la ausencia de CFD es que es una habilidad muy difícil de enseñar y desarrollar. Esta requiere un conocimiento profundo de mecánica de fluidos y de métodos numéricos. Sin embargo, en muchas aplicaciones científicas y tecnológicas es posible notar que si bien existen muchas soluciones numéricas a problemas complejos de fenómenos de transporte, su análisis está ausente. Es justamente esta brecha la que tenemos que llenar, y lo podemos hacer con la ayuda de OpenFOAM. 

#### Aplicaciones en la Industria
OpenFOAM tiene programada una enorme serie de códigos para resolver las ecuaciones de conservación de momentum y continuidad en la mayoría de los casos de interés para la Ingeniería Química de manera eficiente. En la práctica, muchos de los problemas del día a día se pueden configurar como casos de OpenFOAM. Si bien esto requiere cautela, no es necesario conocer los detalles de la implementación numérica de los algoritmos de resolución de los sistemas lineales resultantes de la discretización por volúmenes finitos de las ecuaciones gobernantes. Uno de los objetivos de este taller es romper la barrera de uso de OpenFOAM y guiar el aprendizaje autónomo de este software.

#### Aplicaciones en la investigación
Las investigaciones novedosas típicamente requieren modelar un problema nunca antes resuelto. En este dominio, OpenFOAM también puede ayudar ya que permite reducir el esfuerzo de desarrollo. En concreto, no es necesario desarrollar un resolvedor o _solver_ de CFD para un problema nuevo, sino que se puede seleccionar un _solver_ existente como punto de partida y desarrollar un subconjunto de rutinas sobre este.

Un ejemplo de esto es nuestro último artículo [CFD Modelling of the non-isobaric evaporation of cryogenic liquids in storage tanks](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4482196) en que además hemos hecho el código publicamente disponible en [Zenodo](https://zenodo.org/record/8003399)

Fuentes:
1. [OpenFOAM - Wikipedia](https://en.wikipedia.org/wiki/OpenFOAM).
2. [OpenFOAM.com](https://www.openfoam.com/)
3. [Chemical and Process Engineering | The OpenFOAM Foundation](https://openfoam.org/chemical-process-engineering/)
4. [The OpenFOAM Foundation](https://openfoam.org/)
5. [OpenFOAM- Features, Application, Working and Career Scope](https://yourengineer.in/knowledge-hub/openfoam-features-application-working-and-career-scope/)