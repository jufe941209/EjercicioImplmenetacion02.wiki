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

1. Asociación entre Clase “Serie” y Clase “Plataforma”:

La clase “Serie” tiene una asociación con la clase “Plataforma”. Esto significa que cada instancia de la clase "Serie" está relacionada con una instancia de la clase “Plataforma”. La asociación permite que una serie esté asociada con la plataforma en la que se encuentra disponible. Esta relación facilita la organización y la búsqueda de series según la plataforma de transmisión correspondiente.

2. Agregación entre Clase “Plataforma” y Clase “Plan”:

La clase “Plataforma” tiene una agregación con la clase “Plan”. Esto significa que la clase “Plataforma” está compuesta por instancias de la clase “Plan”. La agregación indica que una plataforma puede tener uno o más planes asociados. Esta relación permite que una plataforma ofrezca diferentes planes de suscripción con características y precios específicos.

3. Asociación entre Clase “Serie” y Clase “Director/Actor” (herencia con Clase “Persona”):

La clase “Serie” tiene una asociación con las clases “Director” y “Actor”. Además, tanto la clase “Director” como la clase “Actor” tienen una herencia con la clase “Persona”. Esto significa que cada instancia de la clase “Serie” está relacionada con instancias de las clases “Director” y “Actor”, las cuales a su vez son subclases de la clase “Persona”.

Esta asociación permite que una serie esté asociada con uno o más directores y actores que participan en ella. Al heredar de la clase “Persona”, los directores y actores comparten atributos y comportamientos comunes a las personas en general, como nombre, edad, nacionalidad, etc.

4. Composición entre Clase “Serie” y Clase “Episodio”:

La clase “Serie” tiene una composición con la clase “Episodio”. Esto significa que una serie está compuesta por instancias de la clase “Episodio”. La composición indica que un episodio solo existe en el contexto de una serie. Si se elimina una serie, todos sus episodios asociados también se eliminan. Esta relación permite organizar los episodios de una serie en una estructura jerárquica y facilita la gestión y reproducción de los episodios relacionados.

5. Asociación entre Clase “Serie” y Clase “Categoría”:

La clase “Serie” tiene una asociación con la clase “Categoría”. Esto significa que cada instancia de la clase “Serie” está relacionada con una instancia de la clase “Categoría”. La asociación permite que una serie sea categorizada y etiquetada según su género, temática o cualquier otro criterio relevante. Esta relación facilita la búsqueda y clasificación de series según diferentes categorías, mejorando la organización y la experiencia del usuario en la plataforma.