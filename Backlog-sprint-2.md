
Completed: 21/04/2021 16:02
Search...


2o sprint
15/04/2021 17:49
en

## 2o sprint
### Mochila [12h]
#### Mochila
- un semáforo bien claro sobre el estado de las cosas de la matrícula del **alumno** en la pantalla. Tiene que quedar bien claro al usuario si su proceso no está correcto: si le falta subir algún documento, o está mal, etc. Tiene que ser visual [3h]
- Maquetar lo que falta de flujo de app
- Mostrar alertas, animaciones, transiciones (para complementar a alguien que tenga carga grande de trabajo) [4h]
#### Mochila 2 + testeo de toda la app 
- Importar ciclos en Windows y en macOS. Comprobar que los navegadores no interfieren también. [4h]
- Normalizar lenguajes [2h]
- Bug de paginación. Se duplica cuando se importa un fichero [2h]
___
#### Dashboard alumno 1 y 2[28h]
- Subir documentos
- Perfiles de requerimientos
- Cálculo matrícula simple
- Control de flujo (si son nuevos alumnos o no)
- Autorizaciones básicas
___
#### SMTP con Google + CRUD de admins y alumn [22h]
- CRUD de admins (con front y back). Hay un where en el crud de alumnos que se puede copiar y pegar y ahorra faena [4h] 
- Crear alumno nuevo manualmente [4h].
___
- Preparaciónn de la demo. Joder ha sido una puta mierda [1h]
​
## Apuntao
- Pasarela de pago dummy/sandbox con Stripe. Así podemos mostrar que por lo menos se puede pagar. Aunque luego vayamos a cambiar del todo a Redsys. [12h]
    - Hay que enviar un mail con resguardo del pago. Quizás está incluido en la API de Stripe, o algo así.
- Matrícula interna y matrícula externa. Es decir, que si estás viniendo de primero, 
- Plataforma de pago bruh?
- Importar del SAGA
- Arreglar base de datos para matrícula interna
- arreglar el bug de que los detalles de alumno en heroku no se ven (en pro parece ser que sí). Necesitaremos ayuda de Enric
-   - Tener en cuenta que admin no quiere saber nada de si faltan documentos. Es decir, sólo quieren ver alumnos que ya hayan rellenado todo su perfil de requerimientos.

