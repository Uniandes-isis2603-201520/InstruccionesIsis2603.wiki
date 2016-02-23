# Tabla de contenidos
-  [Introducción](#introducción)
-  [API](#api-de-la-aplicación-bookstore)
  - [Entidad Book](#entidad-book)
  - [Entidad Review](#entidad-review)
  - [Entidad Author](#entidad-author)
  - [Entidad Editorial](#entidad-editorial)

# API Rest
## Introducción
La comunicación entre cliente y servidor se realiza intercambiando objetos JSON. Para cada entidad se hace un mapeo a JSON, donde cada uno de sus atributos se transforma en una propiedad de un objeto JSON. Todos los servicios se generan en la URL /BookStore.api/api/. Por defecto, todas las entidades tienen un atributo `id`, con el cual se identifica cada registro:

```javascript
{
    id: '',
    attribute_1: '',
    attribute_2: '',
    ...
    attribute_n: ''
}
```

Cuando se transmite información sobre un registro específico, se realiza enviando un objeto con la estructura mencionada en la sección anterior.
La única excepción se presenta al solicitar al servidor una lista de los registros en la base de datos, que incluye información adicional para manejar paginación de lado del servidor en el header `X-Total-Count` y los registros se envían en el cuerpo del mensaje como un arreglo.

La respuesta del servidor al solicitar una colección presenta el siguiente formato:

```javascript
[{}, {}, {}, {}, {}, {}]
```

## API de la aplicación BookStore
### Entidad Book
#### Estructura de objeto Book
```javascript
{
    description: '' /*Tipo String*/,
    isbn: '' /*Tipo String*/,
    name: '' /*Tipo String*/,
    editorial: '' /*Objeto que representa instancia de Editorial*/,
    id: '' /*Tipo Long*/,
    image: '' /*Tipo String*/,
    reviews: [] /*Colección de registros de Review*/
}
```
#### Servicios
Método|URI|Acción|Parámetros|Cuerpo|Retorno
:--:|:--:|:--:|:--:|:--:|:--:
**GET**|/books|Lista los registros de Book (READ)|**@QueryParam page**: página a consultar<br>**@QueryParam maxRecords**: cantidad de registros a consultar<br><br>*Si se omite alguno de estos parámetros se obtiene todos los registros en la base de datos*||Colección de registros de Book y el total de registros en la base de datos en el header X-Total-Count
**GET**|/books/*:booksid*|Obtener los atributos de una instancia de Book (READ)|**@PathParam booksid**: Identificador del registro||Atributos de la instancia de Book
**POST**|/books|Crear una nueva instancia de la entidad Book (CREATE)||Atributos de la instancia de Book a crear|Instancia de Book creada, incluyendo su nuevo ID
**PUT**|/books/*:booksid*|Actualiza una instancia de la entidad Book (UPDATE)|**@PathParam booksid**: Identificador del registro|Objeto JSON de Book|Instancia de Book actualizada
**DELETE**|/books/*:booksid*|Borra instancia de Book en el servidor (DELETE)|**@PathParam booksid**: Identificador del registro||
**GET**|books/*:booksid*/authors|Listar registros de authors (Author) asociados a Book|**@PathParam booksid**: Identificador de instancia de Book||Colección de objetos JSON de authors(Author)
**GET**|books/*:booksid*/authors/*:authorsid*|Obtener un registro de authors (Author) asociado a Book|**@PathParam booksid**: Identificador de instancia de Book<br><br>**@PathParam authorsid**: Identificador de instancia de Author||Lista de registros de authors(Author)
**POST**|books/*:booksid*/authors/*:authorsid*|Asocia una instancia de Author a una de Book|**@PathParam booksid**: Identificador de instancia de Book<br><br>**@PathParam authorsid**: Identificador de instancia de Author|Registro de authors(Author) para asociar a Book|Instancia de authors(Author) asociada a instancia de Book
**PUT**|books/*:booksid*/authors|Actualización de instancias de authors (Author) asociadas a Book|**@PathParam booksid**: Identificador de instancia de Book|Colección de instancias de authors(Author) a actualizar|Colección de instancias de authors(Author) actualizados
**DELETE**|books/*:booksid*/authors/*:authorsid*|Remueve asociación de instancias de authors (Author) a Book|**@PathParam booksid**: Identificador de instancia de Book<br><br>**@PathParam authorsid**: Identificador de instancia de Author|Colección de atributo `id` de authors(Author) a eliminar|

[Volver arriba](#tabla-de-contenidos)

### Entidad Review
#### Estructura de objeto Review
```javascript
{
    id: '' /*Tipo Long*/,
    name: '' /*Tipo String*/,
    source: '' /*Tipo String*/,
    description: '' /*Tipo String*/
}
```
#### Servicios
Método|URI|Acción|Parámetros|Cuerpo|Retorno
:--:|:--:|:--:|:--:|:--:|:--:
**GET**|/reviews|Lista los registros de Review (READ)|**@QueryParam page**: página a consultar<br>**@QueryParam maxRecords**: cantidad de registros a consultar<br><br>*Si se omite alguno de estos parámetros se obtiene todos los registros en la base de datos*||Colección de registros de Review y el total de registros en la base de datos en el header X-Total-Count
**GET**|/reviews/*:reviewsid*|Obtener los atributos de una instancia de Review (READ)|**@PathParam reviewsid**: Identificador del registro||Atributos de la instancia de Review
**POST**|/reviews|Crear una nueva instancia de la entidad Review (CREATE)||Atributos de la instancia de Review a crear|Instancia de Review creada, incluyendo su nuevo ID
**PUT**|/reviews/*:reviewsid*|Actualiza una instancia de la entidad Review (UPDATE)|**@PathParam reviewsid**: Identificador del registro|Objeto JSON de Review|Instancia de Review actualizada
**DELETE**|/reviews/*:reviewsid*|Borra instancia de Review en el servidor (DELETE)|**@PathParam reviewsid**: Identificador del registro||

[Volver arriba](#tabla-de-contenidos)

### Entidad Author
#### Estructura de objeto Author
```javascript
{
    id: '' /*Tipo Long*/,
    name: '' /*Tipo String*/,
    birthDate: '' /*Tipo Date*/
}
```
#### Servicios
Método|URI|Acción|Parámetros|Cuerpo|Retorno
:--:|:--:|:--:|:--:|:--:|:--:
**GET**|/authors|Lista los registros de Author (READ)|**@QueryParam page**: página a consultar<br>**@QueryParam maxRecords**: cantidad de registros a consultar<br><br>*Si se omite alguno de estos parámetros se obtiene todos los registros en la base de datos*||Colección de registros de Author y el total de registros en la base de datos en el header X-Total-Count
**GET**|/authors/*:authorsid*|Obtener los atributos de una instancia de Author (READ)|**@PathParam authorsid**: Identificador del registro||Atributos de la instancia de Author
**POST**|/authors|Crear una nueva instancia de la entidad Author (CREATE)||Atributos de la instancia de Author a crear|Instancia de Author creada, incluyendo su nuevo ID
**PUT**|/authors/*:authorsid*|Actualiza una instancia de la entidad Author (UPDATE)|**@PathParam authorsid**: Identificador del registro|Objeto JSON de Author|Instancia de Author actualizada
**DELETE**|/authors/*:authorsid*|Borra instancia de Author en el servidor (DELETE)|**@PathParam authorsid**: Identificador del registro||
**GET**|authors/*:authorsid*/books|Listar registros de books (Book) asociados a Author|**@PathParam authorsid**: Identificador de instancia de Author||Colección de objetos JSON de books(Book)
**GET**|authors/*:authorsid*/books/*:booksid*|Obtener un registro de books (Book) asociado a Author|**@PathParam authorsid**: Identificador de instancia de Author<br><br>**@PathParam booksid**: Identificador de instancia de Book||Lista de registros de books(Book)
**POST**|authors/*:authorsid*/books/*:booksid*|Asocia una instancia de Book a una de Author|**@PathParam authorsid**: Identificador de instancia de Author<br><br>**@PathParam booksid**: Identificador de instancia de Book|Registro de books(Book) para asociar a Author|Instancia de books(Book) asociada a instancia de Author
**PUT**|authors/*:authorsid*/books|Actualización de instancias de books (Book) asociadas a Author|**@PathParam authorsid**: Identificador de instancia de Author|Colección de instancias de books(Book) a actualizar|Colección de instancias de books(Book) actualizados
**DELETE**|authors/*:authorsid*/books/*:booksid*|Remueve asociación de instancias de books (Book) a Author|**@PathParam authorsid**: Identificador de instancia de Author<br><br>**@PathParam booksid**: Identificador de instancia de Book|Colección de atributo `id` de books(Book) a eliminar|

[Volver arriba](#tabla-de-contenidos)

### Entidad Editorial
#### Estructura de objeto Editorial
```javascript
{
    id: '' /*Tipo Long*/,
    name: '' /*Tipo String*/
}
```
#### Servicios
Método|URI|Acción|Parámetros|Cuerpo|Retorno
:--:|:--:|:--:|:--:|:--:|:--:
**GET**|/editorials|Lista los registros de Editorial (READ)|**@QueryParam page**: página a consultar<br>**@QueryParam maxRecords**: cantidad de registros a consultar<br><br>*Si se omite alguno de estos parámetros se obtiene todos los registros en la base de datos*||Colección de registros de Editorial y el total de registros en la base de datos en el header X-Total-Count
**GET**|/editorials/*:editorialsid*|Obtener los atributos de una instancia de Editorial (READ)|**@PathParam editorialsid**: Identificador del registro||Atributos de la instancia de Editorial
**POST**|/editorials|Crear una nueva instancia de la entidad Editorial (CREATE)||Atributos de la instancia de Editorial a crear|Instancia de Editorial creada, incluyendo su nuevo ID
**PUT**|/editorials/*:editorialsid*|Actualiza una instancia de la entidad Editorial (UPDATE)|**@PathParam editorialsid**: Identificador del registro|Objeto JSON de Editorial|Instancia de Editorial actualizada
**DELETE**|/editorials/*:editorialsid*|Borra instancia de Editorial en el servidor (DELETE)|**@PathParam editorialsid**: Identificador del registro||
**GET**|editorials/*:editorialsid*/books|Listar registros de books (Book) asociados a Editorial|**@PathParam editorialsid**: Identificador de instancia de Editorial||Colección de objetos JSON de books(Book)
**GET**|editorials/*:editorialsid*/books/*:booksid*|Obtener un registro de books (Book) asociado a Editorial|**@PathParam editorialsid**: Identificador de instancia de Editorial<br><br>**@PathParam booksid**: Identificador de instancia de Book||Lista de registros de books(Book)
**POST**|editorials/*:editorialsid*/books/*:booksid*|Asocia una instancia de Book a una de Editorial|**@PathParam editorialsid**: Identificador de instancia de Editorial<br><br>**@PathParam booksid**: Identificador de instancia de Book|Registro de books(Book) para asociar a Editorial|Instancia de books(Book) asociada a instancia de Editorial
**PUT**|editorials/*:editorialsid*/books|Actualización de instancias de books (Book) asociadas a Editorial|**@PathParam editorialsid**: Identificador de instancia de Editorial|Colección de instancias de books(Book) a actualizar|Colección de instancias de books(Book) actualizados
**DELETE**|editorials/*:editorialsid*/books/*:booksid*|Remueve asociación de instancias de books (Book) a Editorial|**@PathParam editorialsid**: Identificador de instancia de Editorial<br><br>**@PathParam booksid**: Identificador de instancia de Book|Colección de atributo `id` de books(Book) a eliminar|

[Volver arriba](#tabla-de-contenidos)
