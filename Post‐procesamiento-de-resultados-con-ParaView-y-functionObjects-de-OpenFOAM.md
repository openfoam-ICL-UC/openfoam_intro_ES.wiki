## Post-procesamiento de resultados con ParaView y functionObjects de OpenFOAM

### Cálculo de flujo de calor a través de las paredes

El flujo de calor que ingresa a través de las paredes de la tubería se define como

$$ \dot{Q_w} = \int_S - (\hat{\mathbf{n}} \cdot \mathbf{q}) dS = \int_S  (\mathbf{n} \cdot k \nabla T) dS $$

Donde $k$ es la conductividad térmica del fluido que circula por dentro de la pared.

El cálculo de flujo de calor se puede realizar en tres grandes pasos:

1. Calcular el gradiente de temperatura en la pared con un functionObject en el diccionario system/controldict
2. Integrar el producto punto entre el gradiente de temperatura y el vector normal en la superficie

$$ $$


3. Multiplicar el

