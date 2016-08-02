
## ¿Qué son las restricciones de giro?

Una restricción de giro es una intersección que está representada por una [relación](http://wiki.openstreetmap.org/wiki/Relation) que tiene un conjunto de etiquetas que describen el tipo de restricción de giro. Las restricciones de giro como `No-left-turn` and  `No-U-turn`, regulan el flujo de tráfico en las intersecciones y el mapeo exacto de ellos es crítico para el cálculo de rutas válidas en el mapa.

![image](https://cloud.githubusercontent.com/assets/3423533/15504805/5d678d70-21de-11e6-8290-d20db2380d4d.png)

## Señales de tráfico para ser agregados

Consulte la siguiente tabla para detectar/coencidir las señales de tráfico de las imágenes de Mapillary con la lista de señales de tráfico y también con las etiquetas de OSM.


Símbolo | Descripción | Etiqueta OSM | Nodo/Camino/Relación | 
------ | ----------- | ------- | ----------------- |
![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a9/MUTCD_R3-27.svg/80px-MUTCD_R3-27.svg.png)| No ir defrente | restriction=no_straight_on | [Relación](http://wiki.openstreetmap.org/wiki/Relation:restriction) | 
![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/8f/MUTCD_R3-1.svg/80px-MUTCD_R3-1.svg.png)| No girar a la derecha | restriction=no_right_turn | [Relación](http://wiki.openstreetmap.org/wiki/Relation:restriction) |
![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/11/MUTCD_R3-2.svg/80px-MUTCD_R3-2.svg.png)| No girar a la izquierda | restriction=no_left_turn | [Relación](http://wiki.openstreetmap.org/wiki/Relation:restriction) |
![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/2b/MUTCD_R3-3.svg/80px-MUTCD_R3-3.svg.png)| No girar	| restriction=only_straight_on | [Relación](http://wiki.openstreetmap.org/wiki/Relation:restriction) |
![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d1/MUTCD_R3-4.svg/80px-MUTCD_R3-4.svg.png)| No girar en U | restriction=no_u_turn | [Relación](http://wiki.openstreetmap.org/wiki/Relation:restriction) |
![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a1/MUTCD_R3-18.svg/80px-MUTCD_R3-18.svg.png)| No girar a la izquierda o en U | restriction=no_left_turn; restriction=no_u_turn | [Relación](http://wiki.openstreetmap.org/wiki/Relation:restriction) |

 _Las dos últimas columnas de la tabla enumera la convención del etiquetado correcto para la adición de datos de tráfico a OpenStreetMap._

## Usar el Mapa de navegación de OSM

El [Mapa de navegación](http://mapbox.github.io/osm-navigation-map/) nos ayuda en el reconocimiento de la superposición de señalización detectada a partir de mapillary en el mapa. Estos letreros están representados mediante pequeños círculos en 3 colores:

- **Verde** - para validar
- **Azul** - revisado y validado
- **Amarillo** - revisado y considerado redundante
- **Rojo** - revisado e invalidado

Cuando se hace clic en el círculo verde, el área se abre automáticamente en JOSM y se abre una ventana emergente  en el mapa de navegación para seleccionar la revisión. Lo mismo se puede abrir en el editor iD haciendo clic en el botón *Editar mapa* en la parte superior derecha de la ventana emergente. Una vez hecho esto con la revisión, por favor agregue su nombre de usuario de OSM.

![](https://cloud.githubusercontent.com/assets/126868/16987647/ffa78c4a-4eaa-11e6-8bfd-b509b20e482b.gif)

## Mapear restricciones de giro con el editor iD
La nueva versión de iD, el editor web de OpenStreetMap, hace que sea aún más fácil de poner restricciones de giro a OpenStreetMap.

### Agregar restricción de giro absolutas:
![epl4xsg](https://cloud.githubusercontent.com/assets/17887418/17285386/fe7453f6-57df-11e6-9d1d-e65ba060bc0b.gif)

### Adición de restricción de giro condicionales:
 ![conditional tr](https://cloud.githubusercontent.com/assets/17887418/17285391/055b6240-57e0-11e6-9c9f-16880b5c6cd2.gif)

#### Superposición de Mapillary y superposición de la señales de tráfico:
Mapillary tiene una herramienta eficaz en iD que ayuda a ver las restricciones detectadas. He aquí cómo puede habilitarlo:
 
 ![traffic overlay mapillary](https://cloud.githubusercontent.com/assets/17887418/17285393/069163a8-57e0-11e6-9564-293d91b276bc.gif)

#### Puntos de dolor en la adición de restricciones de giro en el editor iD:
1. El editor iD no proporciona ninguna manera de añadir una calle vía a `no_u_turn`. Si hay un camino vía de `no_u_turn`, hay que añadir que el uso de editor de JOSM..
 
 ![image](https://cloud.githubusercontent.com/assets/17887418/17285567/1a145830-57e1-11e6-8e2f-0581bc16695e.png)

2. En algunos casos, agregar [no_u_turn nodo vía de giro](https://github.com/mapbox/mapping/issues/213#issuecomment-234221535) tampoco es posible. Para estos casos, es mejor añadirla utilizando JOSM.

## Requisitos previos para el mapeo de restricciones de giro

Con el fín de mapear fácilmente los datos de tráfico, hay algunos plugins con las que JOSM necesita configurarse:

  - **Plugins para descargar**:
      - [Plugin de Mapillary para JOSM](http://blog.mapillary.com/update/2015/06/25/josm-mapillary.html): Este plugin permite al usuario ver imágenes de mapillary en JOSM.
      - [Plugin de Turn restrictions para JOSM](http://wiki.openstreetmap.org/wiki/JOSM/Plugins/Turnrestrictions): Este plugin permite agregar restricciones de giro con facilidad a los caminos seleccionados.

 ![mapi_plugins](https://cloud.githubusercontent.com/assets/1933377/11438854/cf4768fa-951d-11e5-819a-737d2e03342c.gif)
  
  - **Map-paint styles para ser agregados**:
      - traffic_signs: Muestra todas las señales de tráfico existentes que ya han sido mapeados en OSM.

 ![mapi_paint](https://cloud.githubusercontent.com/assets/1933377/11442184/3493f780-9539-11e5-985a-ac6a9095dcee.gif)

## Guía para usar mapillary y plugins de restricciones de giro.
  
  **Usando el plugin de Mapillary** 
  
  - Las imagenes de Mapillary pueden ser agregados haciendo click en `imagery -> Mapillary` en JOSM. Esto agregará la capa de mapillary 
      sobre la capa del conjunto de datos.
  - La explicación de cómo trabaja el plugin puede ser encontrado [aquí](http://blog.mapillary.com/update/2015/06/25/josm-mapillary.html).
 
    **Nota**: Cada vez que una nueva capa de datos es añadido, es necesario  eliminar la **capa de Mapillary** existente  y agregar una nueva.

**Usando el plugin de turn restriction**
  - La explicación de como trabaja el plugin de restricciones de giro puede ser encontrado [aquí](https://www.youtube.com/watch?v=eREgLuuKhpc).


## Comenzar el mapeo de las restricciones de giro

- Éste **[Over-pass query](http://overpass-turbo.eu/s/grv)** puede ser usado para obtener el conteo actual de las restricciones de giro presentes en una ciudad que se va a trabajar. Esto nos ayudará a determinar el estado actual de restricciones y  ayuda más en el cálculo del número de restricciones agregados por el equipo.

**Nota:** Cambiar el nombre de la ciudad en la consulta anterior

- Usar el **mapa [cobertura de datos de navegación en OSM](http://planemad.github.io/osm-navigation-map/#11/37.7638/-122.4310)** para ubicar las detección de señalización de Mapillary.
- Abrir las capas de `Turn Restrictions`, `Oneways` y `Mapillary Street Photos` en el mapa anterior.
- Click en los símbolos de tráfico de restricciones de giro detectados por Mapillary (los cuales son indicados por un punto verde en el mapa) para abrirlo en JOSM.

![navigation](https://cloud.githubusercontent.com/assets/4470913/15466843/26bd5588-20f9-11e6-9eaa-0126e5c83c39.gif)
- En la capa de Mapillary en JOSM, las señales de tráfico detectados están representados por un pequeño `triángulo rojo` junto a la flecha verde. Por favor tenga en cuenta que esta capa podría no estar actualizado.

![screen shot 2015-11-27 at 1 41 55 pm](https://cloud.githubusercontent.com/assets/4470913/11436699/1fa70b72-950d-11e5-8e05-9e09013c1f64.png)

- Sondear las imágenes anteriores y siguientes , así como los datos de la imágen satélital para obtener una idea clara de los alrededores y luego compararlas con la imágen de mapillary existente para encontrar la ubicación exacta de la `señal de tráfico`.

![turn_res](https://cloud.githubusercontent.com/assets/1933377/11443497/a109430c-9543-11e5-8ef9-6907269d6145.gif)

- Tener cuidado mientras se agrega un `U-turn` vía a un camino en OSM, aquí indicamos cómo se añade:
  - Selecciona los caminos participantes
  - Ir a `Presets -> Relations -> Turn Restrictions`
  - Selecciona `no_u_turn` en el campo `Restriction` de la lista desplegable y haga click en `New Relation`
  - En la sección de `Members` agregue las funciones respectivas para todos los caminos listados.

![u-turn](https://cloud.githubusercontent.com/assets/4470913/15538899/ae22ff9c-229c-11e6-8d82-08b9e18c5540.gif)


  **Nota**
  - Para tener una mejor idea sobre la zona/carretera y para ver la imágen clara ,siempre inspeccione varias imágenes consecutivas.
  - Con la ayuda de los plugins, buscar los **íconos de las restricciones de tráfico** en los cruces que ya están presentes en la carretera/zona.
  - Debemos evitar la adición de `turn restriction` que van en la dirección opuesta a las carreteras que dirigen en un único sentido, como el siguiente ejemplo. Eso sólo dará lugar a datos redundantes:
  
   ![screen_shot_2015-11-30_at_11_36_26_pm](https://cloud.githubusercontent.com/assets/4470913/11480317/deeac0c6-97bc-11e5-8d0a-852e3ae2f69f.png)
  _Aquí debemos evitar añadir `turn- restriction` ya que dará lugar a datos redundantes_
   ![screen shot 2016-05-24 at 6 37 06 pm](https://cloud.githubusercontent.com/assets/4470913/15538956/1a068350-229d-11e6-9931-56770c643131.png)

  _Ésta situación es una indicación clara de una restricción redundante_
  
  - Agregar una restricción condicional cuando las condiciones específicas están escritas en el letrero de las restriciones de giro.
     - En ciertas horas del día. Por ejemplo. Restricciones durante las horas pico 7AM-10AM
     - En un determinado día del año. por ejemplo. Restricción solo en los días de juego de béisbol

## Adición de restricciones de giro condicionales

**Casos especiales**
* [Restricciones condicionales](http://wiki.openstreetmap.org/wiki/Conditional_restrictions) durante las horas pico son comunes en SF. Etiquetarlos como `restriction:conditional=no_left_turn @ (Mo-Sa 07:00-09:00,16:00-18:00)`<br>![](https://cloud.githubusercontent.com/assets/4470913/14850426/9d4643f8-0c96-11e6-8c0c-dc94887e1613.png)
* Restricción condicional durante los juegos de béisbol. Ignorar<br>
<img width="205" alt="screenshot 2016-04-27 16 51 33" src="https://cloud.githubusercontent.com/assets/126868/14850687/6208c57a-0c98-11e6-8535-2d434b9bf8fe.png">

* En el siguiente caso, nos inclinamos hacia la adición de ésto como una `restriction` regular desde que se aplica para todos los vehículos regulares personales.

![screenshot 2016-05-02 12 01 18](https://cloud.githubusercontent.com/assets/12103383/14948422/b9f1838a-105d-11e6-9604-2781de0d6d96.png)

* Si se encuentra con el ejemplo de abajo, donde la restricción es aplicable sólo en los `Días de escuela`. Por discusión nosotros estaremos agregando la restricción para `Monday - Friday`

![screen shot 2016-05-06 at 2 57 43 pm](https://cloud.githubusercontent.com/assets/1933377/15074787/7c6594d4-13be-11e6-9c01-1d277070960e.png)

## Precaución🚨 

* Tenga cuidado con la interpretación de la señalización y no seguir ciegamente mapillary. Ésta es una señal para no voltear libremente a la derecha que Mapillary interpreta como `no-right-turn`. Esto NO es una restricción de giro, siempre pregunte si hay alguna duda.
<br><img width="232" alt="screenshot 2016-04-26 21 39 06" src="https://cloud.githubusercontent.com/assets/126868/14825399/67567b40-0bf7-11e6-9b61-dc875160ccc1.png">

* La ubicación y el rumbo de la foto de mapillary no es confiable y es propenso a errores usuales del GPS. Comparar la fotografía con el mapa para confirmar lo que estas mirando en la intersección de la correcta dirección. Ésta fotografía está a la inversa del rumbo real.<br> 
<img width="835" alt="screenshot 2016-04-27 12 28 12" src="https://cloud.githubusercontent.com/assets/126868/14844241/91873ce8-0c73-11e6-9785-a591f8534f89.png">

* Mapillary detectará solo un tipo de señal por imágen. Esté atento a los múltiples restricciones en la imágen.<br>
<img width="178" alt="screenshot 2016-04-27 17 49 34" src="https://cloud.githubusercontent.com/assets/126868/14851913/a6235e66-0ca0-11e6-8180-366006e7fc7b.png">

* Aveces el **plugin de turn restricción** no detecta las señales correctas, es decir, apesar de que es un `no-right-turn`, el plugin detecta eso como un `no-left-turn`. Asi que hay que estar muy seguro antes de agregar la restricción.
![turn_restrictions_plugin_bug](https://cloud.githubusercontent.com/assets/4470913/15529626/4f438044-226c-11e6-919e-02481acb5ad1.gif)

* Es posible que se produzca un desvío en las imágenes mapillary, es decir, la imagen puede aparecer después/antes de la ubicación real. Es ideal inspeccionar las imágenes anteriores y siguientes y también buscar nombres de calles y otras pistas de las imágenes satelitales para verificar su ubicación exacta.
![offset_mapillary](https://cloud.githubusercontent.com/assets/4470913/15539155/712f0296-229e-11e6-8675-fecc95f4be51.png)

## Agregación de restricciones de giro condicionales

**Casos especiales**
* [Las restricciones condicionales](http://wiki.openstreetmap.org/wiki/Conditional_restrictions) durante las horas pico son comunes en San Francisco. Etiquetarlas como `restriction:conditional=no_left_turn @ (Mo-Sa 07:00-09:00,16:00-18:00)`<br>![](https://cloud.githubusercontent.com/assets/4470913/14850426/9d4643f8-0c96-11e6-8c0c-dc94887e1613.png)

* La restricción condicional durante los partidos de béisbol. Ignorar<br>
<img width="205" alt="screenshot 2016-04-27 16 51 33" src="https://cloud.githubusercontent.com/assets/126868/14850687/6208c57a-0c98-11e6-8535-2d434b9bf8fe.png">

* En el caso siguiente, nos inclinamos hacia agregar esto como una `restricción` regular desde que se aplica para todos los vehículos personales regulares.

  ![screenshot 2016-05-02 12 01 18](https://cloud.githubusercontent.com/assets/12103383/14948422/b9f1838a-105d-11e6-9604-2781de0d6d96.png)

* Si se encuentra con el ejemplo de abajo, donde la restricción es aplicable sólo en los `días escuela`. Por discusión vamos a añadir la restricción de `Lunes - Viernes`

  ![screen shot 2016-05-06 at 2 57 43 pm](https://cloud.githubusercontent.com/assets/1933377/15074787/7c6594d4-13be-11e6-9c01-1d277070960e.png)


Revisa [la página de control de calidad en el mapeo de restricciones de giro](https://github.com/mapbox/mapping/wiki/Control-de-calidad-en-el-mapeo-de-las-restricciones-de-giro) para entender los casos especiales de restricciones de giro con los que se puede encontrar.
 
**Referencia**

- Etiquetas OSM para enrrutamiento http://wiki.openstreetmap.org/wiki/OSM_tags_for_routing
- Restricciones de giro http://wiki.openstreetmap.org/wiki/Relation:restriction
- Restricciones de acceso http://wiki.openstreetmap.org/wiki/Key:access
- Restricciones condicionales http://wiki.openstreetmap.org/wiki/Conditional_restrictions