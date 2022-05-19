| Campo| Información|
| -----| ---- |
| Nombre | Generar Registro |
| Descripción | crear un registro con los datos placa, fecha, hora de ingreso, identificación del conductor (nombre y numero de documento)|
| Datos entrada| placa, fecha, hora de ingreso, identificación del conductor |
| Datos salida| placa |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | Un máximo de 30 motos|
| Postcondiciones | N/A |
| Mockup| ![image](https://user-images.githubusercontent.com/102123135/164018140-a82d9ce4-4b15-4f07-91db-1bf9ce625485.png)



| Autor | Diego Alejandro Cuesto Silva - 28/03/2022 |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la placa sea de tres numeros y tres letras|
| | 5. Validar que la placa del conductor coincida con la placa a la hora de salida|
| | 6. Validar el tipo de fecha|
| | 7. Generar el mensaje de ingreso de la moto . |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla para digitar bien la placa|


