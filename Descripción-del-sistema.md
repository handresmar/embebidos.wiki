El sistema está compuesto por una tarjeta embebida que posee un procesador i.MX283, adicionalmente tiene incorporado un procesador ARM Cortex M3 encargado de la ejecución de tareas de bajo nivel. Los procesadores se encargan de realizar las tareas haciendo uso de los diferentes módulos responsables de la comunicación y senseo de las varibles externas, éstos se listan a continación:

## Módulo GPS

Es el encargado de recibir la posición satelital que permitirá al centro de control conocer la ubicación actual de la ruta, lo que permite verificar y vigilar continuidad en el recorrido.
![](https://pixabay.com/get/ec37b40c2cfd1c22d9584518a33219c8b66ae3d01bb6104192f1c078/map-525349_1920.png)
## Módulo SigFox

Es la plataforma que implementa red celular y permite enviar los datos desde el módulo en cada vehículo al servidor web que es monitoreado por el centro de control
![](https://logos-download.com/wp-content/uploads/2016/11/Sigfox_logo.png)
## Módulo Acelerómetro
Es el encargado de sensar las maniobras bruscas realizadas por el operador como frenadas y arrancones, si éstas llegan a ser ejecutadas durante el recorrido, el sistema enviará la información de las mismas, lo que alerta sobre las malas practicas de conducción por parte de alguno de los operadores
![](https://pixabay.com/get/ea31b30e2ef6043ed1534705fb0938c9bd22ffd41cb3164095f7c67da6/zone-30-3421625_1920.jpg)
## Servidor Web
Es la plataforma a donde llegan los datos captados desde la unidad movil, el servidor web es el encargado de mostrar el estado de los vehículos a lo largo de los recorridos, es la herramienta que le permite a los encargados del centro de control tomar las desiciones y vigilar el correcto funcionamiento de las rutas asi como velar por las frecuencias regulares y la oferta apropiada de buses para la ruta.

![](https://pixabay.com/get/ea31b1092ef6063ed1534705fb0938c9bd22ffd41cb3164095f8c579a1/cloud-3406627_1920.jpg)