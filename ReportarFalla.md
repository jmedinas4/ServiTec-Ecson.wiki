# Reportar Falla

| Campo| Información|
| -----| ---- |
| Actor | Usuario |
| Nombre | Reportar Falla |
| Descripción | El usuario ingresará sus datos (dirección, nombre) y la falla que tiene en una interfaz gráfica con sus correspondientes campos de datos.|
| Datos entrada| Falla Tecnica, direccion, nombre. |
| Datos salida| Mensaje "Ok, con horario correspondiente, ID cita", mensaje "No hay citas disponibles" |
| Autor |Jonathan - 22/09/2022 |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | Asignar cita |
| Mockup| ![mockupmedicos](https://user-images.githubusercontent.com/87206869/191875546-ba72a368-93a7-44d5-830c-cbed22d6ef78.png)|
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Asignar cita|
| | 5. Mostar mensaje con el mensaje "¡Se ha asignado cita exitosamente(con fecha de cita)!"|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son validos | 3.1. Nombre en campo de numero  |
|  | 3.2.  Fecha de cita asingnada previamente |
|  | 3.3. Id cista repetido|