
# Problemas
## identificar VR o teclado
### Editor-WebGL

> tenemos el pequeño inconveniente de que en el editor el WebXrManager hereda de subsystem, esto no nos permite que tomemos un get de la variable XRState, lo cual arroja un error:
![image](https://user-images.githubusercontent.com/65679298/195456586-cb14a3e9-fdd8-41c5-ac49-55f34847660b.png) El Codigo:
![image](https://user-images.githubusercontent.com/65679298/195456395-960400d6-68e8-459a-a372-4152ff8d0900.png)
>>la solucion es ejecutar en web

### webgl chrome
> ya estando en web el movimiento del personaje no cuadra, puede quedarce dando circulos, sumado a eso cuando cambiamos a VR las camaras no cuadran, quedas viendo torcido