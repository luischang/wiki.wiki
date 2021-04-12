The service is starting or stopping.  Please try again later.

Este problema se puede solucionar con lo siguiente.

En windows, ingresa al CMD y ejecuta

`netsh interface ipv4 show excludedportrange protocol=tcp`

![Imagen](https://user-images.githubusercontent.com/29695319/114423259-a156c380-9b7c-11eb-957e-5a6333a151af.png)

Ahora que visualizas el rango de puertos, elige uno que NO se encuentre dentro de ese rango.

Por ejemplo: Estaría libre el 58242, 58243 y 58242.

Elige por ejemplo el 58242, luego cambialo en tu proyecto de Visual Studio. Click derecho al proyecto-->propiedades-->Web-->Servidores-->URL del proyecto. Cambia el puerto aquí.

![Imagen](https://user-images.githubusercontent.com/29695319/114424109-6e60ff80-9b7d-11eb-94c8-c551fb0b54f6.png)

Luego graba los cambios, de preferencia cierra y vuelve abrir Visual Studio. Luego ejecuta tu proyecto.


