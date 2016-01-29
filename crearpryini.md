# Crear proyecto Inicial

| Responsable:  | Líder de Soporte |
|---------------|------------------|

`Objetivo`: 

Crear la estructura inicial del proyecto web (basándose en ele ejemplo-book)  y subirla al repositorio github del grupo de tal manera que cada integrante la pueda clonar en su propia máquina virtual, trabajar en local y sincronizar con el repositorio github del grupo para publicar sus contribuciones al proyecto. 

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
   *  Borrar el index.html de su proyecto y copiar el del proyecto book en la raíz del proyecto.
   *  Cambiar en el index.html la barra del menu para que en vez de _BookStore _aparezca el nombre de su producto y para que en vez de _book aparezca en el menu _evento _ . Borrar la mención a _editorial _.
   *  Crear una carpeta src en la raíz del proyecto.
   *  Crear dentro de src una carpeta llamada modules
   *  Crear dentro de modules una carpeta llamada _evento_
   *  Crear dentro de la carpeta _evento _un archivo html vacío que se llame evento.tpl.html
   *  Copiar el archivo app.js de la carpeta src del proyecto book a la carpeta src de su proyecto.
   *  En el archivo app.js se define la navegación de los botones del menú con los templates de los módulos (ver detalle en [paso 1 ejemplo-book](https://github.com/Uniandes-isis2603-201520/ejemplo-book/wiki/Paso%201)); edite su archivo app.js para quitar el _.state _  editorial y para remplazar book por evento. 
6. En Netbeans en la raíz de su proyecto haga click derecho seleccione Git/Commit, allí:
   *  Escriba en el comentario " Creación del Proyecto"
   *  Escriba en author y committer su login github y correo uniandes ejemplo: `sulogingithub <sucorreouniandes>`
   *  Commit
7. En Netbeans en la raíz de su proyecto haga click derecho seleccione Git/remote/push, allí:
   *  Verifique que la url es la de su repositorio en github y que son sus credenciales. 
   * Next, Finish
8. En su repositorio de Github verifique que su proyecto web quedó creado.
9. Informe a los demás integrantes de su grupo para que clonen el repositorio de Github.
