# Bienvenidxs a la wiki de ciriaqui!


_Trabajo de Inserción Profesional - UNQ_ **2023s2** - Gestión de faltas docentes para la Escuela **Secundaria de Educación Técnica ESETUNQ**


## Introducción


### Presentación:

La wiki procura ser la documentación de `gestion-faltas-docentes-tip` en el contexto del Proyecto Final para el `Trabajo de Inserción Profesional` de la Tecnicatura Universitaria en Programación Informática de la Universidad Nacional de Quilmes, a cargo de *Federico Cameriere* y *Horacio E. Valenzuela*.

### Conociendonos

| [Federico Cameriere](https://github.com/fedecame) | [Horacio Valenzuela](https://github.com/UnderABloodySKy) |
|--------------------|--------------------|
|<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/us/fede.jpg" alt="Foto Fede" width="200" height="200"/>|<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/us/h.png" alt="Foto H" width="200" height="200"/> |             |
| _"No saben lo que me ahorro de acondicionador ahora"_   | _Quiero que mis últimas palabras sean "Puedo ganarle a ese león"_      | 


### Conociendo al Cliente
 
La aplicación se hace para ser utilizada por Personal de la **Escuela Secundaria de Educación Técnica ESETUNQ**, tanto `Docente` como `No docente`: `Coordinadores`, `Administrativo` y `Directivo`.
En el año 2013, el Ministerio de Educación de la Nación presentó un Convenio Marco a través del cual convocaba a Universidades Nacionales para crear conjuntamente escuelas secundarias. Originalmente, aceptaron ser de la partida las universidades nacionales de San Martín, Avellaneda y Quilmes, entre otras. Esto dio como resultado a la Escuela de Educación Secundaria de Educación Técnica de la Universidad Nacional de Quilmes (ESET-UNQ) es una escuela pública y gratuita, que depende de la Universidad.

El horario escolar de jornada extendida es de 8.30 a 17.30 horas, con puertas abiertas a partir de las 8 horas. 

Los sábados, además, entre las 13 y las 17 horas, funcionan los "Talleres de los sábados" dependiente de la escuela. Allí se reúnen jóvenes de 11 a 18 años (sean o no alumnos de la escuela UNQ) para realizar diversos talleres recreativos, deportivos y artísticos.

 
### Conociendo el problema

La aplicación se intenta resolver la Gestión de Faltas del Personal Docente y no docente para la **Escuela Secundaria de Educación Técnica ESETUNQ**, escuela secundaria pre-universitaria Técnica nucleada por la Universidad Nacional de Quilmes, aplazada en la localidad de Ezpeleta, bajo el Proyecto de Nuevas Escuelas, originado por el Ministerio de Educación.
En la actualidad, cuando un trabajador de la mencionada escuela debe faltar debe enviar un email a 3 correos: Secretaria, Dirección, RRHH. Esto dispara un flow de trabajo poco grato con el Personal:

1. El personal Administrativo, _a.k.a_ `Secretaria`, es la que se encarga de recibir los avisos de `Faltas`. Esta a la espera de que lleguen nuevos e-mails de `Docentes` pidiendo algún tipo de `Licencia` (Hay `Licencias Cortas` y `Licencias Largas`). Los `Docentes` pueden ser *Profesores* o *Ayudantes de Practicas* (indistintos para los fines de este proyecto). Cada `Falta` esta asociada a un `Articulo`. Se conoce como `Articulo` a la razón de la `Falta`. Los posibles `Artículos` para `Licencias Cortas` son:

- `Particular` (Este tipo de `Falta` se puede tomar de `Forma Completa` - afecta a toda la jornada - o `Media Falta` - afecta media jornada)
- `Causa de Fuerza Mayor`
- `Día de estudio`
- `Examen` 
- `Maternidad` (solo disponible para mujeres)
- `Licencia excepcional`
- `Mudanza`
- `Cuidado Familiar Enfermx`
- `Hijx con discapacidad`

*Nota:* Las `Licencias Largas` quedan exentas de los alcances de este trabajo o por lo menos, se estima que así sea.

2. Si llega algún email de que algún `Docente` no puede ir `Secretaria` releva esta información a mano en una planilla de Excel. Para ver a que Cursos (de 1ro a 7mo) afecta dicha `Falta` se debe buscar a mano las `Materias` que da ese `Docente` en una planilla de gran tamaño (Excel obviamente no permite la "unión" de tablas) y esa comprobación se lleva a cabo de forma _"artesanal"_.      

*Nota:* Las `Materias` pueden ser de Ciclo Básico o Ciclo Superior, teniendo ambos Ciclos distintos horarios. 
 
3. Lxs `Coordinadores` quedan atentxs a la misma planilla de Excel. Cuando se percatan del relevamiento de la falta de un *Docente*, verifican si su acompañante pedagógico (el *Ayudantes de Practicas* el *Profesor*) va a asistir o no. Si este asiste, nada cambia, sí no asiste se busca alguna forma de resolver esto (enrocando horarios con otrx *Docente*, haciendo que lxs estudiantes se vayan a su casa sí no tienen clases luego o si algún adulto responsable debe de cuidarlxs) 

*Nota:* Lxs estudiantes quedan exentos definitivamente del problema a resolver y no se modelan ni se contempla que accedan a la información. Esta es una aplicación pensada por y para trabajadores de la ESETUNQ, exclusivamente.

4. El personal directivo, _a.k.a._ `Dirección` también queda a la espera de dicha información para estar al tanto ante cualquier eventual contingencia. 

5. Sí algún `Docente` no va a faltar pero por alguna circunstancia llega tarde, no se produce una `Falta` pero la `Demora` debe comunicarse, no a `Secretaria` sino a `Coordinadores` y elllxs deberán resolver que hacer con eso.    


### Limitaciones:

- Una vez que `Secretaria` recibe un email debe chequear *a mano* que Materias puede afectar potencialmente la Falta.
- Las `Materias` que da esta en otra planilla y estas obviamente no se puede contrastar
- El sistema actual solo permite que las `Faltas` que se comunican sea para la semana presente, dado que la planilla contempla de lunes a viernes, exclusivamente en el transcurso de la semana actual. Si algún `Docente` avisa que va a faltar con un tiempo mayor a una semana, `Secretaria` debe recordar y gestionarse, lo cual es propenso a errores humanos.(_Maldita seas, capa 8_)
- Algunos emails no llegan, no se envían, no se leen a tiempo (_Maldita seas, capa 8_ *x2*)


# Propósito

Con el presente proyecto nos proponemos darle una solución a esta problemática, dando realmente una solución tecnológica a un problema concreto; proveyendo un servidor, con dos capas de presentaciones, a la cual el personal Docente y no Docente puedan conectarse desde sus computadoras o teléfonos celulares. _El presente software representa una manera amigable para con el usuario de servir de asistencia al proceso de gestión de faltas Docentes. Su función principal es la de aportar una interfaz sencilla, minimalísta e intuitiva que permita  la fácil gestión, creación y administración de faltas para la pronto (y sobre todo, automática) resolución de conflictos por factores humanos. El objetivo del presente trabajo de inserción profesional es integrar los conceptos vistos desarrollados  transversalmente a los conocimientos, prácticas y habilidades propias de la informática y la programación adquiridas en todas las materias de la carrera._


# Ciriaqui

![Logo ciriaqui](https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/logo.png)

Nuestra aplicación fue bautizada como **Ciriaqui**, adquiere su nombre de **Ciri**aco Cutriño, un personaje de la primera parte del siglo XIX, alcalde de Quilmes en 1826, reconocido por, entre otras cosas, la **GRAN** mayoría negativas, por su participación en la Batalla de Caseros donde  jugo un papel definitivo manteniendo la llegada de mensajes al frente, y de **Quil**mes.  

![Foto Ciriaco Cutriño](https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/cutri%C3%B1o.jpg)


## Tecnologías utilizadas

-**Back-end:**
<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/kotlin.jpg" alt="Foto kotlin" width="200" height="200"/>
<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/spring-boot.jpg" alt="Foto spring boot" width="200" height="200"/>


-**Persistencia con:**
<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/postgresql.png" alt="Persistencia" width="200" height="200"/>


-**Testeado con:**
<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/JUnit_5_Banner.png" alt="JUnit" width="200" height="200"/>
<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/pngwing.com(8).png" alt="postman" width="200" height="200"/>


-**Integración continua:**
<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/circleci.png" alt="circleci" width="200" height="200"/>


-**Documentación y buenas prácticas:**

Próximamente <img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/swagger.png" alt="swagger" width="200" height="200"/>
<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/SonarCloud%20Wordmark.png" alt="sonarcloud" width="200" height="200"/>

-**Vistas y esas cosas:**
<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/react-native.png" alt="react-native" width="200" height="200"/>
<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/nextjs.png" alt="nextjs" width="200" height="200"/>

-**Otras tecnologías, deployment (_próximamente_) y bla:**
<img src="https://github.com/UnderABloodySky/gestion-faltas-docentes-tip/blob/main/imgs/docker.png" alt="docker" width="200" height="200"/>


## AGILE:
- [backlog](https://trello.com/b/pwjSP0qb/tip-2023-s2-gestion-de-faltas-docentes)


#Entregas:

##PoC

_Simular un login (hardcodearlo), ingresar a una página donde se carga el calendario, se selecciona un rango de fechas, se elige el motivo tipificado con un autocompletado (traer licencias 70a, 70b, etc. del backend, cargarlas por script), una observación y se presiona Aceptar. Debe generarse una falta dentro de la base de datos y debe mostrar un cartel : "Se generó la orden de inasistencia #321882358"con el id._

##Entrega 1

Tareas realizadas: Mejora de la Prueba de concepto: 

- El Login ya no es harcodeado
- Se agregaron excepciones custom para el dominio 
- Se agrego opciones de actualizar y borrar faltas
- Se agregaron validaciones tanto en back como en front a la creación y actualización de las faltas
- Se termino de definir los estilos y aplicarlos al front web
- Se agrego un avatar del usuario que permite desloguear y ver los datos principales del usuario
- Se agrego la entidad 'Materia'
- Se agrego el concepto de búsqueda tanto en el back como en el front 
- Se agrego barra de búsqueda + filtro custom para buscar faltas por docente o materia
- Dependencia de calendario grande probada pero sin estilos ni funcionalidad con datos de la app (se tienen que cargar los datos de las faltas)
- Se agregaron tests para cada una de las capas y una colección de requests para Postman
- 

##Entrega 2

- Mejora de la validación de creación de falta en una misma fecha en web
- Mostrar faltas en el calendario _"grande"_ junto con un componente de detalle de las faltas para ver los datos de las mismas
- Se agrego navegación por la barra de menu
- Se agrego en el back la entidad 'Estudiante'
- Se agrego en el back la entidad 'Enseña' (que relaciona a un - o más - docentes con la materia que imparte/n)
- Se llevo a cabo un refactor importante en el manejo de errores en el back para que el front pueda mostrar los mensajes que vienen del allí directamente

##Entrega 3

_Coming soom_


##Entrega 4

_Coming soom_


##Entrega Final

_Coming soom_

_Si llegamos acá nos recibimos x.X_


## Comenzando 🚀

## Repositorios:

_Estas instrucciones te permitirán obtener una copia del proyecto en funcionamiento en tu máquina local. Empecemos por clonar los repositorios.

La app se divide en tres repositorios fundamentales:

- [back-end](https://github.com/UnderABloodySky/gestion-faltas-docentes-tip-back)
- [web](https://github.com/UnderABloodySky/gestion-faltas-docentes-tip-front-web)
- [mobile](https://github.com/UnderABloodySky/gestion-faltas-docentes-tip-front-mobile)

```
git clone https://github.com/UnderABloodySky/gestion-faltas-docentes-tip-url
```

 
Mira **Deployment** para conocer como desplegar el proyecto.


## Expresiones de Gratitud 🎁

* Comenta a otrxs sobre este proyecto 📢
* Invita una cerveza 🍺 o un café ☕ a alguien del equipo. 
* Da las gracias públicamente 🤓. edit: Aunque no vivimos de gracias (?) 
* Pedir por privado el CBU