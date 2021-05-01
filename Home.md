**Equipo GPU:**

Marco Aurelio Cepeda Treviño         A00824947  
Carlos Madruga Coronado		     A01283205  
José Miguel Carrillo Hernández       A01197266
  
# Introducción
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

## Desarrollo
Para empezar con el código debemos crear una variable tipo bus al SMBUS(1)
````
bus = smbus.SMBus(1) #creamos una variable bus a SMBus(1)
address = 0x50       #Direccion a la memoria en i2c
````
Vemos que también asignamos el valor del address que es 0x50 para el i2c y el bit del registro que va a empezar en 0x00.  

Para la realización de este proyecto se hizo uso de dos funciones las cuales nos va a permitir escribir y leer en la memoria.  
````
def MemoryWrite(targetAddress, data):
    bus.write_i2c_block_data(address,0x00,[targetAddress,data])
    time.sleep(0.01)

def MemoryRead(targetAddress):
    time.sleep(0.01)
    bus.write_i2c_block_data(address,0x00,[targetAddress])
    time.sleep(0.01)
    return bus.read_byte(address)
````

Se ve como implementamos un ciclo para guardar 20 números. Se guarda este dato en variable, luego lo escribimos en la localidad de la memoria. Finalmente aumentamos el valor de la localidad y la iteración a uno y repetimos.  

Ahora vamos a hacer las operaciones correspondiente a las localidades, se hace un ciclo donde checamos el numero de localidad en cualquiera de los cuatro casos, si se cumple tal condición se realiza la operación correspondiente.
````
i,n,resP,resN,resPr,resM3 = 0,20,0x00,0x00,0x01,0x00
regmsbyte = 0x00
while i < n:
  readVal = bus.read_i2c_block_data(address,regmsbyte, 1)
  print(readVal[0])
  #Sumar localidades pares y guardar en localidad 21
  if (i % 2) == 0:
    resP = resP + readVal[0]
  #Restamos localidades nones y guardamos en localidad 22
  else:
    resN = resN - readVal[0]
  
  #Multiplicamos las localidades primas y guardamos en localidad 23
  if i>=2:
    if esPrimo(i):
      resPr = resPr * readVal[0]
  
  #Se elevan al cuadrado las localidades multiplo de 3 y se guardan en localidad 24
  if (i % 3) == 0:
    resM3 = resM3 + (readVal[0]*readVal[0])
  
  #Se suma 1 al registro a leer
  regmsbyte = regmsbyte + 0x01
  i = i + 1
````i,n,resP,resN,resPr,resM3 = 0,20,0x00,0x00,0x01,0x00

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

Ya obtenido los 4 resultados los escribimos en sus respectivas localidades.
````
bus.write_i2c_block_data(address, 0x21, [resP])
bus.write_i2c_block_data(address, 0x22, [resN])
bus.write_i2c_block_data(address, 0x23, [resPr])
bus.write_i2c_block_data(address, 0x24, [resM3])
````


Después de mostrar los resultados en la pantalla OLED se permite al usuario escribir en las localidades 21 a 24 con los valores que decida.
```` 
nuevo21 = input("Ingresa un numero para la localidad 21: ")
bus.write_i2c_block_data(address, 0x21, [nuevo21])
nuevo22 = input("Ingresa un numero para la localidad 22: ")
bus.write_i2c_block_data(address, 0x22, [nuevo22])
nuevo23 = input("Ingresa un numero para la localidad 23: ")
bus.write_i2c_block_data(address, 0x23, [nuevo23])
nuevo24 = input("Ingresa un numero para la localidad 24: ")
bus.write_i2c_block_data(address, 0x24, [nuevo24])
````  
Para esto, se le pide ingresar el numero al usuario con el que quiere escribir en las localidades establecidas (21-24), posteriormente, se escribe este valor en la localidad ya establecida.  
  
Al ya tener estos nuevos valores en las localidades, se toma el resultado de la suma de las localidades pares y se suman los valores recién agregados a las localidades 21 a 24 para posteriormente ser mostrados en la pantalla OLED.  
```` 
disp.clear()
disp.display()
width = disp.width
height = disp.height
image = Image.new('1', (width, height))
draw = ImageDraw.Draw(image)
draw.rectangle((0,0,width,height), outline=0, fill=0)
````
Primero lo que se hizo fue borrar los datos que se mostraban previamente en la pantalla, se creo una "imagen" de un rectángulo negro para poder sobreponer lo que se mostraba previamente y poner la pantalla en negro, lista para imprimir nuestro nuevo resultado.  
````
respNueva = resP + nuevo21 + nuevo22 + nuevo23 + nuevo24
draw.text((x, top),       "RespNueva: " + str(resP),   font=font, fill=255)
disp.clear()
disp.image(image)
disp.display()
````
Finalmente, para mostrar nuestro nuevo resultado, primero se hizo la suma, de los nuevos datos ingresados a las localidades 21-24 junto con la suma de las localidades pares calculada anteriormente, se guarda esa suma y se imprime el resultado en la pantalla OLED. 