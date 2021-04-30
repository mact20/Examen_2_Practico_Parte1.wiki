Marco Aurelio Cepeda Treviño         A00824947  
Carlos Madruga Coronado		     A01283205  
José Miguel Carrillo Hernández       A01197266  
  
# Introducción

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