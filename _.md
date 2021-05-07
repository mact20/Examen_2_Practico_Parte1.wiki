**Equipo GPU:**

Marco Aurelio Cepeda Treviño         A00824947  
Carlos Madruga Coronado		     A01283205  
José Miguel Carrillo Hernández       A01197266
  
## Introducción
En este proyecto vamos a hacer uso de la memoria 24LC256 mediante un código el cual va a realizar las siguientes instrucciones:  
1. Escribir 20 diferentes datos en las 20 primeras localidades de memoria de una 24LC256. Los datos serán ingresado por el usuario a través de la terminal.  

     a. Las localidades pares se suman y se almacena el resultado en la localidad 21.  

     b. Las localidades nones se restan y se almacena el resultado en la localidad 22.  

     c. Las localidades que son número primo se multiplican y se almacenan en la localidad 23.  

     d. Las localidades que son múltiplo de 3 se eleva cada valor al cuadrado y se suman y se almacena en la localidad 24.  

2. Al finalizar las operaciones, se muestran los datos usados en cada operación y el resultado de la misma en una pantalla OLED.  

3. Después de mostrar los resultados en la pantalla OLED se permite al usuario escribir en las localidades 21 a 24 con los valores que decida.  

4. Se toma el resultado de la suma de las localidades pares y se suman los valores recién agregados a las localidades 21 a 24. Se imprime el resultado en la pantalla OLED.  

El objetivo de este proyecto es hace énfasis en el uso de la memoria para escribir y leer datos.  

# Desarrollo
Para empezar con el código debemos crear una variable tipo bus al SMBUS(1)
```python
bus = smbus.SMBus(1) #creamos una variable bus a SMBus(1)
address = 0x50       #Direccion a la memoria en i2c
````
Vemos que también asignamos el valor del address que es 0x50 para la memoria conectada con i2c.

Para la realización de este proyecto se hizo uso de dos funciones las cuales nos va a permitir escribir y leer en la memoria.  
```python
def MemoryWrite(targetAddress, data):
    bus.write_i2c_block_data(address,0x00,[targetAddress,data])
    time.sleep(0.01)

def MemoryRead(targetAddress):
    time.sleep(0.01)
    bus.write_i2c_block_data(address,0x00,[targetAddress])
    time.sleep(0.01)
    return bus.read_byte(address)
````
Primero hacemos la escritura de los 20 numeros y los escribimos en sus respectivas localidades.  
```python
i,n = 0,20
while i < n:
   dataIn = input("Ingresa el numero " + str(i+1) + ": ")
   MemoryWrite(i,dataIn)
   i = i + 1
````

Se ve como implementamos un ciclo para guardar 20 números. Se guarda este dato en una variable, luego lo escribimos en la localidad de la memoria. Finalmente aumentamos el valor de la iteración a uno y repetimos.  

Ahora vamos a hacer las operaciones correspondiente a las localidades, se hace un ciclo donde checamos el numero de localidad en cualquiera de los cuatro casos, si se cumple tal condición se realiza la operación correspondiente.
```python
i,n,resP,resN,resPr,resM3 = 0,20,0x00,0x00,0x01,0x00

prcsP = ""
prcsN = ""
prcsPr = ""
prcsM3 = ""

while i < n:
    readVal = MemoryRead(i)

    #Sumar localidades pares y guardar en localidad 21
    if (i % 2) == 0:
        resP = resP + readVal
        prcsP = prcsP + str(readVal) + " + "
    #Restamos localidades nones y guardamos en localidad 22
    else:
        resN = resN - readVal
        prcsN = prcsN + str(readVal) + " - "

    #Multiplicamos las localidades primas y guardamos en localidad 23
    if esPrimo(i):
        resPr = resPr * readVal
        prcsPr = prcsPr + str(readVal) + " * "

    #Se elevan al cuadrado las localidades multiplo de 3 y se guardan en localidad 24
    if (i % 3) == 0:
        resM3 = resM3 + (readVal*readVal)
        prcsM3 = prcsM3 + str(readVal) + "^2 + "

    i = i + 1
````

Ya obtenido los 4 resultados los escribimos en sus respectivas localidades.
```python
MemoryWrite(21, resP)
MemoryWrite(22, resN)
MemoryWrite(23, resPr)
MemoryWrite(24, resM3)
````

Ya guardados estos datos ahora vamos a desplegarlos en la pantalla OLED.  
```python
#Escribir resultados en pantalla OLED
draw.text((x, top),       "Pares: " + str(MemoryRead(21)),   font=font, fill=255)
draw.text((x, top+8),     "Nones: " + str(MemoryRead(22)),   font=font, fill=255)
draw.text((x, top+16),    "Prims: " + str(MemoryRead(23)),   font=font, fill=255)
draw.text((x, top+25),    "Mult3: " + str(MemoryRead(24)),   font=font, fill=255)

disp.image(image)
disp.display()
````


Después de mostrar los resultados en la pantalla OLED se permite al usuario escribir en las localidades 21 a 24 con los valores que decida.
```python
i = 21
while i <= 24:
    dataIn = input("Ingresa un numero para la localidad " + str(i) + ": ")
    MemoryWrite(i,dataIn)
    i = i + 1
print("")
````  
Para esto, se le pide ingresar el numero al usuario con el que quiere escribir en las localidades establecidas (21-24), posteriormente, se escribe este valor en la localidad ya establecida.  
  
Al ya tener estos nuevos valores en las localidades, se toma el resultado de la suma de las localidades pares y se suman los valores recién agregados a las localidades 21 a 24 para posteriormente ser mostrados en la pantalla OLED.  
```python
#Limpiar display
draw.rectangle((0,0,width,height), outline=0, fill=0)

#imprimir resultado de localidades Pares + nuevos valores localidades 21-24
respNueva = resP + MemoryRead(21) + MemoryRead(22) + MemoryRead(23) + MemoryRead(24)

print("Resultado de suma final mostrado en OLED...")
draw.text((x, top),       "Suma Nueva: ",   font=font, fill=255)
draw.text((x, top+8),     str(respNueva),        font=font, fill=255)

disp.image(image)
disp.display()
````
Finalmente, para mostrar nuestro nuevo resultado, primero se hizo la limpieza del display, después la suma de los nuevos datos ingresados a las localidades 21-24 junto con la suma de las localidades pares calculada anteriormente, se guarda esa suma y se imprime el resultado en la pantalla OLED. 
## Video de Funcionalidad
[Video Demostrativo](https://youtu.be/YYFUjVp63RI)

## Conclusión
En esta practica aprendimos el uso de i2d con mas de un dispositivo, así mostrando mas su funcionalidad la cual permite conectarse a varios esclavos. También se entendió a detalle el uso de la memoria 24LC256 para guardar distinta información en sus localidades, muy útil para entender como funcionan las memorias en los distintos aparatos electrónicos. Con esto ya tenemos mas información sobre el funcionamiento de las computadoras y ponerlo a práctica ayuda a su entendimiento.
***


