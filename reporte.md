Welcome to the Reporte-Primer-Programa wiki!

 ### primer programa
para la creación del primer programa tuvimos que crear una nueva carpeta con el comando `mkdir`  y se creo un archivo.java con el comando `vim` y se ingreso el siguiente comando


`public class helloword{
	public static void main (String[] args){
		System.out.println("hello world   ");}
}`

después con el comando `time java helloworld.java` se vio el tiempo en el cual se se corría el programa


## configuración de git
para la configuración de git se debe enlazar la cuenta anteriormente creada 
`git config --global user."name"` 
despues se configura el correo 
`git config --global user."email"`

después para crear un repositorio se debe introducir `git init`
para que guarde la información
después para ver los archivos que se tiene se ocupa el `git status`

despues para que no se suban archivos que no queramos se utilizara `vim .getignore` en el cual se agregan los archivos que queramos omitir 
por ultimo para conectar nuestra cuenta se tiene que crear una clave ssh 
`ssh-key -t ed25519 -C "124051489@upq.edu.mx"`

se entras a la carpeta ssh con `cd .ssh`
una vez adentro se ve los archivos con  `ll`
y se muestra el archivo con nuestra clave y la debes copear 
después entras a github y vas a opciones para agregar una clave ssh y pegas la que copeaste 
después regresas a la terminal y se activa con `eval" $(ssh-agent -s)"` y se agrega la clave ssh-add id_ed25519 y utilizas el comando `git log`
para finalizar la configuración agregas `git remote add origin git@github.com:"nombre del repositorio creado con anterioridad"`
por ultimo para la primera vez que subes un archivo utiliza `git push -u origin main` 

una vez hecho esto después para subir un archivo utiliza `push` y para asegurar que se hayan guardado los cambios `pull`

