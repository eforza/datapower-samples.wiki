## Crear una AAA policy en Datapower

1. Agregar una política AAA

TODO: Imagen

2. Seleccionar el método de identificación como JWT como se muestra a continuación.

TODO: Imagen

3. Crear un nuevo objeto JWT Validator.

TODO: Imagen

4. Configurar el objeto JWT validador.

TODO: Imagen

    * Configurar exactamente los mismos valores para los campos de Issuer y Audience que se utilizaron para generar el token. Si hay algún desajuste, la validación fallará.

    * Configurar el método de Verificar:

        * En este caso vamos  ausar “Remotely retrieve JWK" y utilizar la url que provee Auth0, en tst es:  https://HOST_AUTH0.com/.well-known/jwks.json

        * Configurar el SSL Client Profile para poder invocar a una url con HTTPS

        [JSON Web Key Set (JWKS)](https://auth0.com/docs/jwks)

 TODO: Imagen

5. En el paso de autenticación de usuario, seleccionar la opción mostrada en la continuación de pantalla.

 TODO: Imagen

6. Confirmar y aplicar cambios de política AAA.



## Agregar una AAA policy a un servicio

1. Seleccionar el ícono de AAA

 TODO: Imagen

2. Arrastar el ícono de AAA hacia el flujo

 TODO: Imagen

3. Hacer doble click sobre el mismo para configurarlo

4. Seleccionar la política AAA que creamos en el paso previo (también se puede crear la politica AAA desde acá, presionando en el +).

5. Presionar el botón Done.

 TODO: Imagen

6. Aplicar los cambios al flujo:



## Invocación de servicios

El estándar JWT indica que las API deben recibir en el encabezado de la solicitud HTTP de la invocación, el Token se debe enviar en el header Authorization de la siguiente forma:

Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6Ik0wVXlRME0zTUVJNE9UWkJNMFk1UlRjNFFVWTVRMEZGTmtFME1rSTJOak5DUWtZME0wVTJOUSJ9.eyJpc3MiOiJodHRwczovL2xvZ2luLXRzdC5ncnVwb3NhbmNvcnNlZ3Vyb3MuY29tLyIsInN1YiI6IkJ6eGQwbGp4bE1mR0JuajRSTVFMbWFCY1JMeFVnZWlpQGNsaWVudHMiLCJhdWQiOiJodHRwczovL2N1YWxxdWllcmEuY29tL2FwaSIsImV4cCI6MTUwOTQ1Nzg4OSwiaWF0IjoxNTA5MzcxNDg5LCJzY29wZSI6IiJ9.VxZZzqQCAJPxz-J1AvkxsvaGos0vf-J_37NWOeZ4PJa0FbJBG3W3Y6wYIEz23GA0sS4gdvz1SGj1IDvunORv5HT-4-igZmSWamOxI-0XkcVlXHOu_S76Zlk34LpMaJvogrYJrSaC09hNQM9T-g-3HAptgh79TxvH_U9mWzlV3IV-hMBY-UWrzT8Qmp2n6S1y6QdKLjE0btEBxMTS4rckOp821WlHXBVuZTWht_xG2RluelfiF0SyqqysUBPZTAihj1G415oZcdf5bOAokw--CA16POzHosPSOy8pZhPniHNKhvEiwhR82a3L5ooD4dM7fxFV_fET_ScpviQFOjThuA