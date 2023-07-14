# PLATAFORMAS DE STREAMING

### Se desarrolló una aplicación que permite explorar todos los canales de todas las plataformas de streaming en un solo lugar, mostrando al usuario diferentes datos como por ejemplo: plataformas de streaming, canales, los streamers y los streams que se encuentran en determinada plataforma, y las diferentes categorias de los streams.

![image](https://github.com/jufe941209/EjercicioImplmenetacion02/assets/128336195/03854aaa-ee82-45ea-aeb9-63ccd49889dd)

https://app.genmymodel.com/editor/edit/_d-A8gCIBEe6XB7IKjUVJvw#

***

## Glosario de Términos

***

### * Aplicacion: Se desarrollo una aplicacion, la cual se encargara de mostrarnos en donde se encuentran las plataformas de streaming y cuales estaran disponibles, esto con el fin de seleccionar la plataforma que queramos revisar para luego mirar mas información detallada.

### Atributos: 

1. Nombre.
2. Imagen.
3. Descripción.

***

### * Plataforma: Consta de una Plataforma la cual contiene diversos canales de Streaming, esto con el fin de seleccionar el determinado canal, lo cual nos mostrara información mas detallada. 

### Atributos: 

1. Nombre.
2. Logo.
3. Descripción.
4. Patrocinador.


***

### * Canal: Podremos observar diferentes canales, en donde seleccionaremos un canal el cual contiene un streamer que es el dueño del canal, y diferentes Streams que estan guardados en la paltaforma, donde podremos ver e interactuar con el streamer en directo o ver los streams que realizo anteriormente.

### Atributos: 

1. Nombre.
2. Banner.
3. Descripción.

***

### * Streamer: El streamer es la persona dueña del canal, la cual tendra interacción con los usuarios, del streamer, podremos observar el nickname, la descripción y sus redes sociales.

### Atributos: 

1. Nickname.
2. Descripción.
3. Redes sociales.

***

### * Stream: Podemos observar varios streamings los cuales pueden ser en vivo y en directo o pueden haber transcurrido anteriormente, pero quedar guardados en el canal, los streamings estaran relacionados a diversad categorias, que podremos observar o filtrar.

### Atributos: 

1. Fecha.
2. Duración.

***

### * Categoría: Representa la categoría a la que pertenece el Stream, una Stream puede o no puede tener una categoría y puede también tener muchas de ellas.

### Atributos: 

1. Nombre.
2. Descripción.
3. Imagen.

***

### Asociaciones

***

1. Asociación entre Clase “Aplicación” y Clase “Plataforma”:

La clase “Aplicación” tiene una agregación con la clase “Plataforma”. Esto implica que una instancia de la clase "Aplicacion" puede tener una o varias instancias de la clase "Plataforma" asociadas a ella y una plataforma puede existir sin necesidad de que exista o este involucrada con la aplicación, al igual la aplicación puede estar creada sin estar aun vinculada a alguna plataforma, esto puede darse cuando la aplicación este en lanzamiento, creación o revisión.

La agregación implica que los objetos asociados pueden existir de forma independiente. Esto significa que las instancias de la clase "Plataforma" pueden existir por sí mismas y podrían ser utilizadas por varias instancias de la clase "Aplicacion" al mismo tiempo. Además, si se elimina una instancia de la clase "Aplicacion", las instancias de la clase "Plataforma" asociadas aún podrían existir.

2. Asociación entre Clase “Plataforma” y Clase “Canal”:

La clase “Plataforma” tiene una agregación con la clase “Canal”. Esto implica que una instancia de la clase "Plataforma" puede tener una o varias instancias de la clase "Canal" asociadas a ella y una plataforma puede existir sin necesidad de que exista o este involucrada con el canal.

La agregación implica que los objetos asociados pueden existir de forma independiente. Esto significa que las instancias de la clase "Canal" pueden existir por sí mismas y podrían ser utilizadas por varias instancias de la clase "Plataforma" al mismo tiempo. Además, si se elimina una instancia de la clase "Plataforma", las instancias de la clase "Canal" asociadas aún podrían existir.

3. Composición entre Clase “Canal” y Clase “Streamer”:

La clase “Canal” tiene una composición con la clase “Streamer”. Esto significa que los canales estan compuestos por instancias de la clase “Streamer”. La composición indica que uno o varios canales solo existen en el contexto de un Streamer. Si se elimina un Streamer, todos sus canales asociados también se eliminan. 

5. Asociación entre Clase “Serie” y Clase “Categoría”:

La clase “Serie” tiene una asociación con la clase “Categoría”. Esto significa que cada instancia de la clase “Serie” está relacionada con una instancia de la clase “Categoría”. La asociación permite que una serie sea categorizada y etiquetada según su género, temática o cualquier otro criterio relevante. Esta relación facilita la búsqueda y clasificación de series según diferentes categorías, mejorando la organización y la experiencia del usuario en la plataforma.