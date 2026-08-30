1. Abrir Wireshark e iniciar la captura de paquetes en la interfaz de Ethernet


2. Abrir el Simbolo del Sistema y ejecutar el comando ipconfig/flushdns para eliminar el caché DNS

3. Ejecutar el comando nslookup www.cisco.com para generar trafico DNS















4. Detener la captura de paquetes y filtrar solamente paquetes DNS (escribirlo en minúscula en la barra de filtrado)

6. Ubicar la el paquete que contiene la Standart Query a www.cisco.com

7. Ampliar la pestaña Ethernet II. Aquí se puede observar la dirección MAC de origen (celeste) que está asociada a la tarjeta NIC de la computadora y la direccion MAC de destino (verde) que está asociada al Gateway predeterminado. Si hay un servidor DNS local , la direccion MAC de destino sería la direccion del servidor DNS local 

8. Ampliar la pestaña Internet Protocol Version 4. Se puede observar que la dirección IP de origen (anaranjado) está asociada con la NIC de la PC y la dirección IP de destino (morado) está asociada con el gateway predeterminado. 

9. Ampliar la ventana User Datagram Protocol. Aquí se observa que el número de puerto de origen es 51402 (verde)  y el puerto de destino es 53 (rojo), el cual es el número de puerto DNS predeterminado. 








10.Determine las direcciones IP y MAC de la computadora personal. En el command prompt de Windows, introduzca  ipconfig /all para registrar las direcciones MAC y las direcciones IP de la computadora personal. Encuentre el adaptador de Ethernet Ethernet

11. Compare las direcciones MAC y las direcciones IP presentes en los resultados de Wireshark con los resultados obtenidos del símbolo del sistema o terminal. Las direcciones IP y MAC capturadas en los resultados de Wireshark son las mismas que figuran en el comando ipconfig/all. 



12. Expanda Domain Name System (query) en el panel de Detalles del paquete Luego, expanda Flags y Queries. El marcador está definido para realizar la consulta recursivamente y así consultar la dirección IP en www.cisco.com. 
13. Seleccione el paquete que contiene la Standard query response. Aqui podemos observar que l, La IP de origen, la dirección MAC y el número de puerto en el paquete de consulta ahora son direcciones de destino. La IP de destino, la dirección MAC y el número de puerto en el paquete de consulta ahora son las direcciones de origen. 


14.  Observe los registros "CNAME" y "A" en los detalles de "Answers" (respuestas). Los resultados en Wireshark deben ser iguales a los resultados obtenidos de nslookup en el Símbolo del sistema oconsola terminal. 
