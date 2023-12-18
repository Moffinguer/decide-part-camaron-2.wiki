## Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Bermejo Soria, Carlos](https://github.com/carlos-bermejo) | 60 | 23 | 529 | 7 | 7 | Creación y selección de backups de votaciones 
[Gallardo Martos, Daniel](https://github.com/dangalmar) | 60 | 12 | 1831 | 7 | 8 | Aplicar la técnica de postprocesado de la Ley de Saint Lague. Asignación de escaños de forma proporcional
[Mateos Gómez, Fernando](https://github.com/Moffinguer) | 60 | 72 | 4844 | 6 | 10 | Mostrar el valor de los escaños aplicando la Ley de D'Hont. Promedio mayor para asignar escaños. 
[Romero Flores, Adrián](https://github.com/adrrf) | 60 | 34 | 1595 | 6 | 13 | Aplicar la técnica de postprocesado del cociente de Droop. Número de votos requeridos para obtener un escaño.
[Vilaplana de Trías, Francisco David](https://github.com/Francisco-David) | 60 | 49 | 2212 | 6 | 15 | Panel en tiempo real de una votación 
[Zarzuela Reina, Carlos](https://github.com/carzarrei) | 60 | 18 | 1802 | 5 | 7 | Historial de votos por usuario 
**TOTAL** | 360 | 208 | 12813 | 37 | 60 | 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto.
  * [Commits](https://github.com/Moffinguer/decide-part-camaron-2/graphs/contributors): solo contar los commits hechos por miembros del equipo, no lo commits previos.
  * [LoC (líneas de código)](https://github.com/Moffinguer/decide-part-camaron-2/graphs/contributors): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros.
  * Test: solo contar los test realizados por el equipo nuevos.
  * [Issues](https://github.com/Moffinguer/decide-part-camaron-2/issues): solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo.
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto.

## Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* ~[decide-part-camaron-1](https://github.com/decide-part-camaron-1): traducción y autenticación~
* [decide-part-camaron-3](https://github.com/marolmmar1/decide-part-camaron-3): Hemos trabajado con el equipo tal que las técnicas de postprocesado puedas ser elegidas y aplicadas en las votaciones, y además puedan ser vistas en una vista de visualización.

El equipo decide-part-camaron-1 dejó la comunidad tras realizar la revisión del M2

# Resumen ejecutivo 
## Descripción del sistema (1.500 palabras aproximadamente)
Se ha trabajado con el sistema heredado de Decide, un sistema de voto electrónico. Se ha  desarrollado el trabajo usando dos vertientes: ayuda para los administradores y visualización de datos para los votantes.

El equipo de trabajo se ha dividido en dos secciones, trabajando en 2 módulos distintos: _postprocesado_ y _store_.
Empezaremos con la funcionalidad desarrollada con el módulo de _postprocesado_.

Inicialmente se decidió crear 2 técnicas de _postprocesado_ (Ley de D'hont y Recuento de Borda), además de un análisis de las votaciones a partir del género del votante. Al final se acabó por elaborar 3 técnicas distintas de postprocesado, manteniendose D'hont y añadiendo Saint Lague y Droop. Estode debió a dos problemas fundamentales. A nivel arquitectónico la aplicación utiliza el modelo de Usuario base del framework y para poder añadir o alterar este modelo se debía crear un nuevo modelo que heredase de ese User, lo que provocaba una rotura completa de todo el sistema, haciéndolo muy poco viable para el desarrollo, generando muchos conflictos, con todos los módulos de la aplicación. Por otro lado, Recuento de Borda era una técnica que se pensó para complementarse con la técnica de votación de preguntas múltiples, pero el equipo con el que nos hemos integrado tardó demasiado en ofrecer esa funcionalidad por lo que se intercambió por otra técnica. Todas estas técnicas generan un nuevo campo, con los datos por escaños. Están diseñados para ser usados para votaciones donde participe el concepto de escaño, y de esta forma solo tenía sentido usarlas con las votaciones simples. Con el resto de votaciones donde intervenían preguntas complejas de algún tipo, no solo era inviable sino que no tenían un sentido real. Para poder complementarnos con los otros equipos, se decidió forzar a que se tuviera que elegir una votación simple si eliges una técnica de postprocesado y finalmente estos datos podrán verse en una vista especializada para ver los resultados finales en Visualizer.

Por otro lado, en el módulo de Store, se diseñó un sistema de resguardo, un backup que crea copias de seguridad de los votos almacenados en el sistema (y además, de toda la base de datos). En caso de haber algún error, se podría restaurar la base de datos, eligiendo una versión en concreta. Además, existe la posibilidad de eliminar los resguardos. Aparte del sistema de backup, se han añadido un historial de votos y un dashboard. Los usuarios no podían ver qué votaron en elecciones anteriores, por lo que este sistema ahora almacenará qué elección tomó en qué votación y los usuarios podrán verlas reflejadas (historial de votos por usuario). Está asegurado esto ultimo para que un usuario solo pueda ver sus votos, y no los de nadie más, ya que se encuentra cifrado, y se debe de descifrar en el backend del sistema. En la vista de del administrador, hay un panel en tiempo real que monitoriza las votaciones (dashboard), además de facilitar funciones de administración que conectan directamente con Voting.

## Visión global del proceso de desarrollo
En nuestro caso, hemos utilizado en una estrategia basada en git-flow, por lo que por cada incremento realizado, después de crearse y subirse a una rama develop, se crea una PR usando github actions para subirla a Pre-producción; una rama desde donde lanzaríamos la aplicación en Render.

Se ha utilizado Codacy, Black y Autoflake para formatear el código y que quede homogéneo. Antes de subirse a producción o master, que harían otro despliegue por otro lado en Render, hay un _hook_ que ejecuta los tests, comprobando que el sistema pasa las pruebas y se puede montar correctamente. Por ejemplo, si quisiéramos añadir un nuevo campo al modelo de Voting, crearíamos una issue con nuestra plantilla, y resolveríamos el problema o haríamos el incremento en una rama para subirla a develop a través de una Pull Request.

## Entorno de desarrollo

Se ha programado principalmente con 2 entornos de desarrollo:
1. VSCode
2. Vi

En ambos entornos se ha trabajado con version de Python 3.10, y una base de datos PostreSQL versión 14. En la configuración del entorno de trabajo en local, se han usado plugins para formatear y encontrar errores (Pylint y Autopep8), además de usar Black y Autoflake como estandarizadores de código en el propio repositorio remoto (usando Github Actions).

En función de su sistema deberá el gestor de base de datos pertinente, y el software. Principalmente, en el desarrollo se ha trabajado con Ubuntu, aunque algún compañero ha usado otras distribuciones de Linux (Archlinux), en cuyo caso han instalado los paquetes equivalentes en su distribución. En Ubuntu se han instalado así:
```bash
sudo apt install python3.10 python3.10-dev python3.10-venv python3-pip postgresql libpq-dev chromium-browser chromium-chromedriver
```

Para poder desplegar el sistema correctamente, se debe de hacer un `git pull` de este repositorio. Tras eso se debe de crear un entorno virtual con python:
```bash
git clone git@github.com:Moffinguer/decide-part-camaron-2.git & # Debe de tener una clave SSH activada para poder hacer este paso
python -m venv .
```
Después de que esté clonado, se ejecutará el instalador de dependencias `pip install -r requirements.txt`, y se procederá a crear un archivo `local_settings.py` en base al que hay de ejemplo,


Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 
```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "decide",
        "USER": "decide",
        "PASSWORD": "decide",
        "HOST": "localhost",
        "PORT": "5432",
    }
}
```
Deberá configurar los campos de la base de datos a conveniencia suya y referenciarlos cuando cree la base de datos en postgresql:
```sql
DROP DATABASE decide;
CREATE USER decide WITH password 'decide';
CREATE DATABASE decide OWNER decide;
ALTER USER decide CREATEDB;
```

Una vez teniendolo completamente instalado, ejecute el manage.py, creando las migraciones:
```bash
./manage.py makemigrations && ./manage.py migrate
```
Cree un superusuario y finalmente arranque el sistema:
```bash
./manage.py createsuperuser
./manage.py runserver
```


## Ejercicio de propuesta de cambio
Se presentará una propuesta de cambio para añadir un campo de Escaños al crear una votación. El proceso, en pasos generales, es el siguiente:
1. Se creará una issue, asignándole en este caso el tag de Feat, y un encargado.
2. Desde la rama de develop, se creará una rama con un nombre breve de la característica ("escanio").
3. Tras eso, se accederá desde el entorno de desarrollo individual del desarrollador y hará los cambios pertinentes.
4. Se subirán los cambios y se creará una PR desde esa rama a develop, y se asignan a los revisores.
5. Los revisores deberán de dar el visto bueno (al menos uno), y los actions deberán de ejecutarse correctamente.
6. Si todo fue correcto, se aceptará la PR a develop (creando una PR para un despliegue en Pre-producción).
7. Sino, se arreglarán los errores.

La issue se crea a partir de una plantilla por defecto, en la que describimos el cambio a realizar, el comportamiento que ocurre, el que debería de hacer después, y finalmente los modulos que afecta

En este caso particular, el desarrollador deberá de ejecutar, desde el punto 3 hasta el 4 una serie de comandos para crear la rama:
```bash
git pull --rebase origin develop # Desde develop local 
git checkout -b escanio
./manage.py flush && ./manage.py makemigrations && ./manage.py migrate && ./manage.py createsuperuser && ./manage.py runserver # En caso que haya problemas con el sistema instalado por la propia base de datos, se deberán de ejecutar los comandos SQL descritos antes
## Abrir el entorno de trabajo y hacer los cambios
./manage.py test voting # ya que este cambio actua sobre voting, debería de correr correctamente
git add . && git commit -s && git push origin escanio
```

El formato del commit está establecido por la misma filosofía que la de git-flow:
- (feat|test|style|...)[(<scope>)]: <Descripción>

## Conclusiones y trabajo futuro
Creemos que el trabajo desarrollado puede llegar a ayudarnos a hacer despliegue continuo. Ha sido el factor más importante e interesante de todo el desarrollo, y creemos que para el desarrollo de la asignatura en años posteriores se haga más hincapié a este punto, ya que creemos que no se le presta suficiente importancia.

El apartado de la integración automática, usando herramientas como Github actions es bastante práctico y nos ha ayudado a solventar problemas que en años anteriores teníamos continuamente.

En el apartado de testing, hemos llegado a tener muchos problemas con los tests de vistas con Selenium. Probablemente sea por desconocimiento, por trabajar con un sistema heredado o por falta de tiempo, pero hay funcionalidad del Decide base que deja de funcionar cuando se simula (lo cual dificulta la labor de hacer checkeos completos).

Por otro lado, hay funcionalidad del Decide base que parece estar hardcodeada de alguna manera, y lo vuelve bastante contraintuitivo (por ejemplo, que si te piden loguearte para votar y estás con otra pestaña en la vista de administrador, tengas que desloguearte y loguearte de nuevo, a pesar de que te pidan otras credenciales).

Como recomendaciones para años posteriores, indicaríamos que se propusiera y recomendara algún tipo de tarea de refactorización del propio código de Decide. Hay tests del base que no funcionan y uno no se da cuenta porque nunca se ejecutan, por ejemplo.