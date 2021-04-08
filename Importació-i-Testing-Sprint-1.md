.# TODO Sprint 1

## Importació y Testing

- Importació alumnes admesos (manteniment).
- Importació dades SAGA (UFs superades).
- Gestió dels errors d'importació:
  - Fitxer de sortida amb registre d'errors (per a ser corregits i reimportats).
  - Matrícules duplicades: es sobreescriuen si son del mateix any i mateix cicle.
  - Importació cicles duplicats: preguntar.
- Testing de la site.

## Sprints

### Sprint 1 (42 Horas)

- Planificación del Sprint 1. **(6h)**
- Clase Xavi viernes 09/04. **(1h)**
- Bolsa de analisis de código. **(3h)**
- Importación de alumnos. **(5h)**
  - Si son del mismo año y mismo ciclo -> Sobreescribir.
- Si importas un fichero que no contenga la extensión indicada, mostrar un error. **(2h)**
- Si hay un error en los datos de la importación: **(6h)**
  - Si es un error crítico (falta de campos obligatorios) recogerlos en un archivo .csv y mostrar el mensaje con todos los errores y el archivo con los no importados.
  - Los campos no críticos (campos no obligatorios) se informan con un warning, pero se importan igual.
- Documentación sobre el testing en Laravel (Frameworks, casos prácticos y prácticar). **(7h)**.
- Implementar testing:  **(12h)**. 
  - Backend
    - Importación Alumnos admitidos. **(3h)**
  - Frontend
    - Test login page. **(1h)**
    - Test URLs restringidas. **(1h)**
    - Testing CRUD Alumno, Curso. **(5h)**
    - Importación Alumnos admitidos. **(2h)**

### Sprint 2

- Importación dades SAGA amb mokup **()**.
- Importación ciclos amb mokup **()**.
  - Contemplar duplicados por nombre.
    - En caso de duplicado por nombre, permitir escojer que hacer con el antiguo registro (sobreescribir con la importación o conservar).