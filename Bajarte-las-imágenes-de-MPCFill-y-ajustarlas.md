¡Procedamos a bajarnos las imágenes de un deck!

Este proceso es más tedioso pero tienes acceso a artes alternativos de dicha web.
PROS:
- Artes subidos por la gente
CONTRAS:
- Puede que no estén todas las cartas, por varios motivos
- Hay que ajustar las imágenes para poder seguir con el tutorial.

### 1º paso:
- Tener a mano la lista completa de todas las cartas que quieres imprimir, máximo 612 pero podrás hacer varias tandas, simplemente la web lo capa a eso, la lista debe ser del siguiente formato
```
5 Plains
1 Sol ring
1 Arcane Signet
...
```

> Para este ejemplo utilizaré uno de los últimos mazos que se han anunciado de la expansión de FF, concretamente el de [Tidus, Yuna's Guardian](https://moxfield.com/decks/lrrdWuKxM0KM9uE9-x4LJw).
> En la página de Moxfield le daré al texto "More", luego a "Export" y en la ventana que sale seleccionaré "Copy for MTGO" ya que da la lista sin texto extras

### 2º paso:
- Abrir [MPCFill](https://mpcfill.com/editor) darle al botón "Add Cards", luego seleccionar "Text" y pegar la lista del 1º paso.

### 3º paso:
- Seleccionar los artes que quieras para cada carta, si alguna carta te tocará buscarla por otros medios.

### 4º paso:
- Seleccionar el arte de la parte de atrás que quieres, [yo recomiendo esta](https://img.mpcautofill.com/1Aa98sI-YvFUSnNYGGfJvc7NR9VtUOpNp-small-google_drive)

### 5º paso:
- Descargar todas las imágenes dándole a "Download" y luego a "Card Images", puede que el navegador te pida permiso ya que se van a descargar muchas imágenes de golpe.

***
### IMPORTANTE
- Podrás notar que todas las imágenes tienen, o deberían, tener un borde exageradamente grande, ese lo eliminaremos en los siguientes pasos.
- Puede que no se descarguen TODAS las imágenes **si alguna carta tiene más de una copia con la misma foto, por ejemplo en mi caso solo me descarga una copia de cada tierra básica**, en este caso simplemente la copias varias veces en la carpeta que hayas preparado para las imágenes y ya.
- También se descarga las **partes de atrás de las cartas con 2 caras** Y la parte de atrás de las cartas normales, recomiendo identificarlas cuando se hayan descargado todas y separarlas en una carpeta a parte.
- Yo recomiendo imprimir solo la parte que vas a utilizar más de la carta si es de 2 caras, imprimirte en hoja normal la otra parte y poner la carta buena y el papel en una funda perfect fit y luego dentro de otra funda.
***

### 6º paso:
- Revisar que están todas las cartas. Si, es un paso tedioso pero es lo que hay que hacer para asegurarnos de que todo ha salido correctamente.

> Con el ejemplo, MPCFill me descarga 95 imágenes, 94 cartas y la parte de atrás de las cartas, no hay ninguna que se de la vuelta en el precon, yo borraré de la carpeta la imagen de la portada y copiaré 2 veces más un Bosque, una Isla y una Llanura para tener en total 100 cartas.

### 7º paso, a recortar las imágenes:

TAMBÍEN PUEDES AHORRARTE ESTE PASO Y UTILIZAR ESTA WEB PARA CORTARLAS, aunque no será tan rapido -> https://diphendara.github.io/#proxys

- Clonar este proyecto a tu ordenador y descomprimirlo en una carpeta a placer, usaremos esa carpeta para hacer el recorte
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/ef4417c1-6ee6-45e5-9d2a-887c59fa2518" />

- Copiar TODAS las imagen a la carpeta "imagenes_originales", borrar el "sol ring" de ejemplo
- Abrir una terminal, moverse hasta la raíz del proyecto
    - Voy a suponer que tienes instalado Python, si no tienes [el tutorial aquí.](https://github.com/Diphendara/fixMpcFillIToPDF/wiki/Instalar-Python-en-Windows)
    - Darle doble click al archivho `cutBorders.py` o lanzar el comando `py .\cutBorders.py` desde la carpeta donde este ese archivo con una terminal
- Ese comando puede tardar dependiendo la cantidad de cartas, cuando acabe tendrás la carpeta "imagenes_recortadas" creada con dichas imágenes recortadas por los bordes extras.

### 8º paso:
- Separar las imágenes que corresponden a las parte de atrás de las cartas que tienen parte de atrás diferente a lo normal
- Revisar que las imágenes se han recortado bien ya que aunque los que se encargan de MPCFill le pide a los que suben las imágenes que les pongan el borde a veces hay quien no lo hace y puede que al recortar los 96 pixeles haya recortado alguna carta de más.
- Si alguna carta se ha recortado mal puedes volver a intentarlo con otra imagen o simplemente ir a scryfall y guardarte el arte que tengan por allí y ya.

### Ejemplo
Antes

![image](https://github.com/user-attachments/assets/f3dd8d6e-a9e5-43dd-b50f-f1b59084e3fc)

Después

![image](https://github.com/user-attachments/assets/932d0b7c-1f59-40a9-943c-c067116c1ad5)
 

- Una vez estés contento con el resultado ya podrás pasar al próximo paso, [montar el PDF.](https://github.com/Diphendara/fixMpcFillIToPDF/wiki/Montar-el-PDF)
