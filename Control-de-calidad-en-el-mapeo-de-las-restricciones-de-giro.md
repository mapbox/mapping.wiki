Durante el mapeo de restricciones de giro en varias ciudades, nos hemos encontrado ciertos casos especiales en los que debemos prestar más atención mientras mapeamos. Estos casos se indican aquí abajo para su referencia.

----

### Precaución con estas restricciones de giro 🚨 

**1. Restriciones en Rojo**

Tenga cuidado con la interpretación de señalización y siempre verificar la superposición de señalización de mapillary con la imagen y el tipo de restricción. La siguiente imagen muestra un signo de no girar a la derecha que mapillary interpretado como `no-right-turn`. Esto no es una restricción de giro. Si no está seguro, consulte a la comunidad antes de mapear.
<br><img width="232" alt="screenshot 2016-04-26 21 39 06" src="https://cloud.githubusercontent.com/assets/126868/14825399/67567b40-0bf7-11e6-9b61-dc875160ccc1.png">

Una restricción similar que se encuentra en Canadá muestra que la curva de la izquierda no se puede tomar cuando la señal es de color rojo, de lo contrario se le permite girar a la izquierda. No estamos añadiendo tales restricciones de giro.

![no_right_turn_on_red_sign](https://cloud.githubusercontent.com/assets/4470913/17021102/28acf658-4f63-11e6-8266-b380071706c4.jpeg)
_Imagen por BearShare - Trabajo propio - [Dominio Públco](https://commons.wikimedia.org/w/index.php?curid=8626974)_

**2. Localización y dirección de la superposición de la Señalización de Mapillary**

La ubicación y la dirección de la foto de mapillary no es confiable y es propenso a errores usuales del GPS. Comparar la fotografía con el mapa para confirmar lo que estas mirando en la intersección de la correcta dirección. Ésta fotografía está a la inversa del rumbo real.<br> 
<img width="835" alt="screenshot 2016-04-27 12 28 12" src="https://cloud.githubusercontent.com/assets/126868/14844241/91873ce8-0c73-11e6-9785-a591f8534f89.png">

**3. Restricción individual por detección de imágenes**

Mapillary detectará solo un tipo de señal por imágen. Esté atento a los múltiples restricciones en la imágen.<br>
<img width="178" alt="screenshot 2016-04-27 17 49 34" src="https://cloud.githubusercontent.com/assets/126868/14851913/a6235e66-0ca0-11e6-8180-366006e7fc7b.png">

**4. Cuidado con el plugin de las restricciones de giro  en JOSM**

Aveces el **plugin de turn restricción** no detecta las señales correctas, es decir, apesar de que es un `no-right-turn`, el plugin detecta eso como un `no-left-turn`. Asi que hay que estar muy seguro antes de agregar la restricción.
![turn_restrictions_plugin_bug](https://cloud.githubusercontent.com/assets/4470913/15529626/4f438044-226c-11e6-919e-02481acb5ad1.gif)

**5. La ventaja de imágenes posteriores / anteriores**

Es posible que se produzca un desvío en las imágenes de mapillary, es decir, la imagen puede aparecer después o antes de la ubicación real. Es ideal inspeccionar las imágenes anteriores y siguientes y también buscar nombres de calles y otras pistas de las imágenes satelitales para verificar su ubicación y dirección exacta.
![offset_mapillary](https://cloud.githubusercontent.com/assets/4470913/15539155/712f0296-229e-11e6-8675-fecc95f4be51.png)

**6. Restricciones de giro temporales**

Cuando las carreteras están en construcción o en reparación, es posible que vea restricciones de giro temporales colocados similar a la mostrada en la imagen de abajo. No estamos añadiendo restricciones de giro temporales.
![pjimage](https://cloud.githubusercontent.com/assets/8921295/17290390/d8808ac2-57fb-11e6-8816-d681033e2a8f.jpg)

**7. Advertencias de restricción hacia adelante**

En la imagen de abajo, hay un tablero que muestra `no_left_turn` como se detecta a partir de la imagen de mapillary. Este tablero que muestra significa que hay un `no_turn_restriction` por delante. Pero esta señalización en sí no es una restricción a su vez, por lo que nosotros no asignamos esto.

[![screenshot 2016-07-26 15 31 15](https://cloud.githubusercontent.com/assets/8921295/17133998/03bf2e10-5346-11e6-949f-dcd4f554560b.png)](https://cloud.githubusercontent.com/assets/8921295/17133964/e83159fc-5345-11e6-935a-5b535390f730.jpg)

## Otros Casos

**Caso:1**

La imagen de abajo muestra dos amplias señalizaciónes, la primera es en francés y se traduce a 'Espere la flecha para girar a la izquierda' y el segundo es un `no_u_turn`. En tales casos, ignoramos la primera señalización y seguimos el mapeo adelante con un `no_u_turn`.

[![screenshot 2016-07-26 14 34 36](https://cloud.githubusercontent.com/assets/8921295/17132558/efc2a398-533f-11e6-93d7-7dc0e87978ae.png)](https://d1cuyjsrcm0gby.cloudfront.net/4ZA3OT0nHoDQ7F7JILG-pg/thumb-2048.jpg)

**Caso:2**

En la imagen de abajo, la primera placa de `no_left_turn` dice lunes a viernes 08 am - 10 am y 3:00 pm - 7:00 pm (Lun-Ven 8h-10h, 15h-19h en francés). La segunda placa es un `no_u_turn` excepto vehículos autorizados. En este caso, primero sería una restricción de giro condicional; en segundo lugar, un absoluto `no_u_turn` de restricción de giro.

[![screenshot 2016-07-26 14 48 15](https://cloud.githubusercontent.com/assets/8921295/17132580/093ab860-5340-11e6-9863-ffe150f7c8c8.png)](https://d1cuyjsrcm0gby.cloudfront.net/IYi6WjwOQDnPW1HTTGyh8A/thumb-2048.jpg)

**Caso:3**

La imagen de abajo indica que todos los conductores (no importa el carril en que estén) deben seguir esta/estas dirección(es) en la intersección. Esto significa que el conductor sólo tiene que girar a la derecha/izquierda en los días mencionados en el signo y durante la duración del día.

![image](https://cloud.githubusercontent.com/assets/3423533/17128539/0b5166e0-532b-11e6-96e6-69d21603f183.png)

**Sintaxis a utilizar:** `restriction:conditional=only_right_turn @ (Mo-Fr 07:00-09:00,16:00-18:00)`
