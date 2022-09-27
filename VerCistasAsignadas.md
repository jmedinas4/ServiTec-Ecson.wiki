# Ver Citas Asignadas

| Campo| Información|
| -----| ---- |
| Autor |Jonathan - 22/09/2022 |
| Nombre | Ver Citas Asignadas |
| Descripción |El técnico podra ver que citas le han sido asignadas. Se le permitira por medio de una interfaz poder ver que citas tiene con disponibilidad y sin disponibilidad. |
| Datos entrada| N/A |
| Datos salida| Citas |
| Actor | Tecnico |
| Requerimiento  base  | RQ02 |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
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