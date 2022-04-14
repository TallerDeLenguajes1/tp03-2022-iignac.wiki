### 5) ¿Qué es una wiki? ¿Para qué suele usarse? ###
Un wiki o una wiki es un sitio web colaborativo cuyas páginas pueden ser editadas por múltiples voluntarios a través del navegador web. 
Los usuarios pueden así crear, editar, borrar o modificar el contenido de una página web, de una forma interactiva, fácil y rápida; dichas facilidades hacen de una wiki una herramienta efectiva para la escritura colaborativa.
 
El formato wiki, incluyen un historial de cambios, con la finalidad de coordinar actividades dentro de la página web, específicamente se puede detectar quien edito, modifico y/o agrego información al artículo, como también posee la posibilidad de regresar el mismo a su estado original en el caso de que las modificaciones realizadas no sean las correctas o adecuadas.

Los wikis se pueden utilizar para cualquier cosa, desde repositorios o listas de enlaces web debidamente organizados hasta la creación de enciclopedias. Por ejemplo, Wikipedia es el Wiki más grande del mundo. 

Algunos usos específicos:
* Portfolios digitales.
* Webquests y otras actividades de investigación en la Red.
* Documentos que exigen una planificación detallada y requieren una estructura analítica: resultados de proyectos de investigación, trabajos monográficos, proyectos multidisciplinares, etc.
* Publicaciones digitales, especialmente si sus características y organización no están obligadas a seguir el patrón típico de una publicación periódica.
* Repositorios de documentos de organizaciones educativas tales como colegios, institutos, departamentos didácticos, bibliotecas, etc.
 
### La wiki de gituhub ###
Cada repositorio de github viene equipado con una sección para hospedar documentación e información, llamada wiki. Se puede usar el wiki del repositorio para compartir contenido extenso sobre el proyecto, como cómo usarlo, cómo se diseñó o sus principios básicos. En un archivo README se informa qué puede hacer el proyecto, mientras que se puede usar un wiki para proporcionar documentación adicional.

#### Algunas características de la wiki de gituhub: ####
* Si crea un wiki en un repositorio público, el wiki está disponible para cualquier persona con acceso a su instancia de Servidor de GitHub. Si crea un wiki en un repositorio privado o interno, solo las personas con acceso al repositorio pueden acceder al wiki. 
* se pueden editar de manera remota GitHub o localmente. De manera predeterminada, solo las personas con acceso de escritura a su repositorio pueden realizar cambios en los wikis, aunque puede permitir que todos en su instancia de Servidor de GitHub contribuyan a un wiki en un repositorio público. 

### 6) ¿cuál es la diferencia entre memoria dinámica y estática? ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una? ###
La principal diferencia entre ambas es que la memoria estática se libera automáticamente y la memoria dinámica no, ya que es el programador quien, luego de utilizar la reserva y al no necesitarla más, debe liberarla. Otra diferencia importante, es que la memoria estática se reserva en tiempo de compilación, antes de ejecutarse el programa, en cambio, la memoria dinámica se puede reservar en cualquier momento durante la ejecución del programa, lo que le dá dinamismo al software.

Además de las mencionadas diferencias, hay otras característica que distinguen a ambas memorias:

La memoria estática se aloja en una estructura de la RAM denominada stack o pila. Allí se almacenan las funciones y las variables locales a las mismas, y este almacenamiento (asignación de memoria) se efectúa cuando se hace el llamado a la función. Toda esta información se organiza de manera secuencial en el stack, un dato arriba del otro, y sólo se tiene acceso a la parte superior de la pila, que sería el último dato ingresado. Para obtener este dato, primero se lo extrae de la pila y recién se puede acceder al mismo. Además al organizarse la información secuencialmente, el acceso a la misma es más rápido que en el caso de la memoría dinámica. Otra característica de la memoria estática es que, como se reserva previamente a la ejecución del programa, el tamaño de las variables debe ser conocido al compilar.

Este tipo de memoria debe usarse cuando se conoce de entrada la cantidad de elementos con los que se va a trabajar, por ejemplo un arreglo de tamaño definido.

La memoria dinámica se almacena en una estructura de la RAM denominada heap (montículo), donde la asignación de memoria se puede realizar en cualquier momento durante la ejecución del programa. La información en el heap se organiza se manera aleatoria, por lo tanto el acceso a la misma también es aleatorio y esto provoca una fragmentación en la memoria, lo que conlleva a enlentecer el acceso a los datos (por este motivo, en cuanto a la rapidez de acceso a los datos, el heap es un poco menos eficiente que la pila). Además, como la reserva de la información se puede hacer en cualquier momento del programa, el tamaño de las variables puede ser desconocido.

Este tipo de memoria debe usarse cuando se desconoce de antemano la cantidad de elementos con los que se va a trabajar, por ejemplo un arreglo con tamaño no definido, o estructuras tuyo tamaño se modifique durante la ejecucion del programa, por ejemplo listas enlazadas.