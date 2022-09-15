# **REQUERIMIENTOS**
## Objeto.
Se creara una aplicación web para el servicio técnico de mantenimiento de impresoras ECSON, con interfaz de usuario, la cual proporcionara ayuda para que el usuario pueda reportar una falla, además de ello, la aplicación asignara de manera automática al usuario una cita para que uno te los técnicos se disponga a realizar una visita correspondiente y que pueda traer consigo el informe que deberá presentarlo manualmente.

***

## A continuación se enunciarán los dos posibles usuarios que existirán en la aplicación a desarrollar.

||USUARIOS|
|--------------------------------|--|
|Usuario|Como usuario cuando se me presente un inconveniente técnico tendre la posibilidar unicamente de reportar una falla por medio de la aplicación. Solo podre indicar mis datos personales.|
|Técnico|Como técnico tendré unas citas que serán agendadas y podre indicar que iré a realizar una visita, tendré que realizar el reporte de lo ocurrido en esta.|

_Cabe destacar, que la funcionalidad del técnico será manual, debido a que el tiempo estimado de cada visita será aproximadamente de dos horas, por consiguiente, el técnico se encargara de gestionar su salida para realizar la visita y de indicar el reporte manualmente, pero la asignación de la visita será automáticamente por la aplicación._

***

## Listado de requerimientos


|Codigo|Descripcion-¿Que?|  ¿Quien?  |¿Como?|Check|
|-----|-----|  -------  |-----|-----|
|Req0|El usuario dispondrá de una interfaz grafica que le permita ingresar sus datos| Usuario | Como usuario Por medio de una interfaz con diferentes campos de entrada, como lo son la falla técnica que se presentó, en donde me encuentro(dirección), y una vez llena esta información podre reportar la falla | Y |
|Req01|El usuario tendrá la posibilidad de Reportar Falla técnica| Usuario |Como usuario Por medio de una interfaz con diferentes campos de entrada, podre indicar cuál es mi falla, la aplicación me agendara una visita con los posibles técnicos en donde me seleccione el horario mas próximo a la fecha del reporte de la falla. | Y |
|Req02|El técnico cuanto tenga una cita agendada deberá Realizar una visita| Técnico| Como técnico tendré que ver las asignaciones que la aplicación me haya asignado en mis horarios disponibles, tendré que revisar que citas se me han asignado con su correspondiente información del usuario, y tendré la opción de realizar un informe al terminar la visita, esta gestión la realizaré manualmente.| Y |
|Req03|La aplicación inicialmente contara con 3 técnicos para la asignación de las citas| Aplicación| La aplicación dispondrá inicialmente de tres técnicos, los cuales se les será asignada una tarea automáticamente. Cada técnico contará con 4 horarios disponibles, denominados bloques, cada bloque tendrá una duración de dos horas | Y |
|Req04|Asignación de cita de manera automática a cada uno de los técnicos cuando el usuario reporte una falla.| Aplicación | Como cada técnico tendrá un horario disponible, cada que un usuario reporte una falla, la aplicación automáticamente asignara una cita, esta asignación se deberá realizar al horario más cercano y teniendo en cuenta las disponibilidades de los técnicos | Y |
|Req05|Cuando el técnico termine la visita, se deberá marcar la visita Como realizada | Técnico | Cuando realice el correspondiente reporte se me indicara que ya he realizado esta cita, y no se me podrá reasignar nuevamente en este espacio, debido a que el tiempo ya paso y se generó el reporte.| N |
|Req06|Cada técnico solo debe tener una Única visita por cada horario que tenga disponible| Técnico | Como técnico solo será posible que la aplicación me asigne una cita por bloque, no podrán ser asignadas citas repetidas o en el mismo bloque, para que de esta manera no se puedan reasignar dos citas en un horario y evitar posibles conflictos||
|Req07|Boton con interfaz grafica para Crear un nuevo técnico| Aplicación | Se dispondrá de una opción para poder crear un nuevo técnico, que cuente con los horarios predefinidos de todos los técnicos, estos campos deberán ser funcionales y será necesario que se evalúen a la hora del agendamiento de las citas de manera automatica||
|Req08|Modificar Horarios disponibles con los que cuenta el técnico.| Técnico | Como técnico podre modificar mis horarios sin alterar el funcionamiento del auto agendamiento de las citas, esto gracias a una interfaz en donde me permitirá elegir por medio de un campo de selección el horario a seleccionar, es decir que podre modificar la hora, pero no la funcionalidad en la que la aplicación me asigna las citas||
|Req09|Cuando el usuario digite los datos correspondientes por medio de la interfaz se validara que los datos no sean vacíos| Usuario| Como Usuario tendré la posibilidad de que la aplicación me valide la entrada de mis datos para reportar una falla, para este caso cuando la entrada de mis datos este vacía, el diligenciamiento de todos los campos de texto será obligatorio.||