# Diligenciar Informe De Visita

| Campo| Información|
| -----| ---- |
| Actor | Técnico |
| Nombre | Diligenciar Informe De Visita |
| Descripción | El técnico podrá ver realizar las visitas de las citas le han sido asignadas, tendrá la opción de realizar un informe al terminar la visita, se le mostrara una vista con los horarios laborales, en donde seleccionara a cuáles desea enviar el reporte de la visita realizada.|
| Datos entrada| NombreVisitado, direccion, Fue solucionado el problema, comentarios adicionales |
| Datos salida| N/A |
| Autor |Jonathan - 22/09/2022 |
| Requerimiento  base  | RQ05|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockup31](https://user-images.githubusercontent.com/87206869/192623997-4d437008-a2e6-4699-9599-8ddbafeac335.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Iniciar Reporte |  |
| 2. Digitar los datos| 3. Validar que la cita no haya sido reportada  |
| | 4. Mostrar ventana de reporte|
| | 5. Indicar a usuario el resultado de la cita por medio de ventana|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. La cita no existe | 3.1. Validar existencia antes de reportarla |