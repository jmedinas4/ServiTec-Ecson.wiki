# Asignar Cita

| Campo| Información|
| -----| ---- |
| Actor | Aplicación |
| Nombre | Asignar Cita |
| Descripción | Una vez el usuario reporte una falla, la aplicacion agendara una cita dependiendo el horario mas cercano al de la cita reportada, buscara los horarios de todos los tecnicos y elegira el mas proximo para el agendamiento de dicha cita.|
| Datos entrada| Falla reportada. |
| Datos salida| Mensaje "Ok, con horario correspondiente", mensaje "No hay citas disponibles" |
| Autor |Jonathan - 22/09/2022 |
| Requerimiento  base  | RQ04|
| Precondiciones  | Reportar Falla|
| Postcondiciones | |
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