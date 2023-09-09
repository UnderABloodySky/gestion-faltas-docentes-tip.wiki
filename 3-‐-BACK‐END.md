# BACK-END

Como fue mencionado anteriormente, dado el planteamiento del problema, se  decidió desarrollar el back-end con el siguiente stack tecnológico:

    - Kotlin como lenguaje de programación.
    - JPA como herramienta de persistencia
    - JUNIT para test unitarios
    - Spring Boot:
        Como controlador web.
        Como facilitador del acceso a datos.

Persistencia de datos:
    - Postgress SQL como base de datos principal (y de momento, única)


## PASOS A SEGUIR

## Instalación

### ### Pre-requisitos 📋

_Las *cosas* que necesitas para instalar el software:_
- git 2.25.1
- Java JDK 17.0.8.1
- Gradle 8.3
- spring-boot 3.1.3
- PostgreSQL 12.16 
 

### ###Deploy- En Linux (en Windows estan solxs)

```
git clone https://github.com/UnderABloodySky/gestion-faltas-docentes-tip-back
cd gestion-faltas-docentes-tip-back

sudo gradle build
sudo ./gradlew bootRun
```