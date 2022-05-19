| Campo| Información|
| -----| ---- |
| Nombre | Generar registro de salida |
| Descripción | Al momento de salir, sacar el vehiculo ingresando la placa, mostrando un valor a pagar del tiempo de estadia y mostrar cuantos cupos hay en el parqueadero|
| Datos entrada| placa |
| Datos salida| Hora de salida, valor a pagar del parqueadero y cupos restantes |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | Debe ser la misma placa|
| Postcondiciones | N/A |
| Mockup| 
| Autor | Diego Alejandro Cuesto Silva - 28/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Comparar los datos de entrada y salida |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no esten vacios  |
| | 4. Validar que la placa sea de tres numeros y tres letras|
| | 5. Validar que la placa del conductor coincida con la placa a la hora de salida|
| | 6. Validar el tipo de fecha|
| | 7. Generar el mensaje de ingreso de la moto . |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "No hay vehículos para retirar"|
|  | 3.3. Volver a la pantalla para digitar bien la placa|
