# Reportar Falla

| Campo| Información|
| -----| ---- |
| Autor |Jonathan - 22/09/2022 |
| Nombre | Reportar Falla |
| Descripción | El usuario ingresará sus datos (dirección, nombre) y la falla que tiene en una interfaz gráfica con sus correspondientes campos de datos.|
| Datos entrada| Falla Tecnica, direccion, nombre. |
| Datos salida| Mensaje "Ok, con horario correspondiente", mensaje "No hay citas disponibles" |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | Asignar cita |
| Mockup| ![mockupmedicos](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|