# Crear proyecto Inicial

| Responsable:  | Líder de Soporte |
|---------------|------------------|

`Objetivo`: Crear la estructura inicial del proyecto web y subirla al repositorio github del grupo de tal manera que cada integrante la pueda clonar en su propia máquina virtual, trabajar en local y sincronizar con el repositorio github del grupo para publicar sus contribuciones al proyecto. 

`Prerequisitos`: 
* Haber estudiado la presentación [presentación ejemplo-book](https://sistemasacademico.uniandes.edu.co/~isis2603/dokuwiki/lib/exe/fetch.php?media=principal:ejemplo_book-_201610.pdf)
* Haber realizado los Talleres de Git  
* Haber estudiado [paso 1 ejemplo-book](https://github.com/Uniandes-isis2603-201520/ejemplo-book/wiki/Paso%201).


| Pasos:  | 
|---------------|

1. En Netbeans crear un directorio vacío que contendrá el proyecto inicial
2. Ir al repositorio de su grupo y copiar la url del repositorio (ejemplo: https://github.com/Uniandes-isis2603-201520/nombredesugrupo.git)
3. En Netbeans crear un Project group asociado con el directorio que creó en el punto 1
4. En Netbeans en Team/git **Clonar**:
   *  Copiar la url del punto 2
   *  Escribir sus credenciales login-password github
   *  Especificar como folder destino, el que creó en el punto 1.
   *  Next
   *  Crear un proyecto tipo Maven Web Application
   *  En group-id colocar edu.uniandes._nombredesugrupo_
   *  Terminar
5. En Netbeans:
   *  Abrir el proyecto y copiar la carpeta resources del ejemplo book a su nuevo proyecto.
   *  Crear una carpeta src 
   *  Borrar el index.html de su proyecto y copiar el del proyecto book
   *  Cambiar en el index.html la barra del menu para que en vez de BookStore aparezca el nombre de su producto y para que en vez de _book aparezca en el menu _evento _ . Borrar la mención a _editorial _
   *  Crear dentro de src una carpeta llamada modules
   *  Crear dentro de modules una carpeta llamada _evento_
   *  Crear dentro de la carpeta _evento _un archivo html vacío que se llame evento.tpl.html
6. 