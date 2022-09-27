# Realizar Visita

| Campo| Información|
| -----| ---- |
| Autor |Jonathan - 22/09/2022 |
| Nombre | Realizar Visita |
| Descripción | El técnico podrá ver realizar las visitas de las citas le han sido asignadas, tendrá que revisar que citas se le han asignado con su correspondiente información del usuario, y tendrá la opción de realizar un informe al terminar la visita, se le mostrara una vista con los horarios laborales, en donde seleccionara a cuales desea enviar el reporte de la visita realizada.|
| Datos entrada| NombreVisitado, direccion, Fue solucionado el problema, comentarios adicionales |
| Datos salida| Mensaje de confirmacion.|
| Actor | usuario |
| Requerimiento  base  | RQ02.2|
| Precondiciones  | N/A|
| Postcondiciones | |
| Mockup| ![mockup3](https://user-images.githubusercontent.com/87206869/192623922-17ea410e-52e7-4ede-acb5-f8953ef7f18d.png) ![mockup31](https://user-images.githubusercontent.com/87206869/192623997-4d437008-a2e6-4699-9599-8ddbafeac335.png)|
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