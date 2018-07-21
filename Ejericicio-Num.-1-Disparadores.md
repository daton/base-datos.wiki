Generar una tabla que se llame cliente, que tenga como campos id de tipo integer que sea primary key, otro campo que se llame nombre y otro más que se llame sueldo_base de tipo number.

Generar una segunda tabla que se llame cliente_2 con los mismos campos que la anterior

Generar un disparador que se aplique sobre la tabla cliente, que tenga la lógia siguiente
*  Solo deberá permitir un maximo de 3 registros
* Al tratar de guardar el 4 registros, deberán borrarse los anteriores y deberán pasarse a la tabla cliente_2
* Nuevamente se podroa llenar la tabla cliente con otros 3 registro, si a este límite se deberá repetir el paso anterior
* Verificar tu disparador con inserciones de registros en la tabla cliente.