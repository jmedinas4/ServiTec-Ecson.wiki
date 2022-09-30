# Consultar Estado Falla Reportada

| Campo| Información|
| -----| ---- |
| Actor | Usuario|
| Nombre | Consultar Estado Falla Reportada |
| Descripción | El usuario tendrá la opción de Buscar como va el proceso de la cita agendada por medio del id, se le mostrara el reporte en caso de estar finalizada, o si no se ha realizado, se le indicara que esta pendiente y la fecha de la cita. |
| Datos entrada| Id cita|
| Datos salida| Estado de Cita |
| Autor |Jonathan - 22/09/2022 |
| Requerimiento  base  | RQ01 |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupvercitas](https://user-images.githubusercontent.com/87206869/192620802-258ea154-5d7a-47ce-af09-42a372814d2a.png)|
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digitar Id de cita |   |
| | 2. Mostrar informacion de cita consultada |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Error en dato numerico| 1.1. Validar la entrada del dato.|