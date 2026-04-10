Se utiliza una infraestructura de Paypal diseñada específicamente para desarrolladores, llamada PayPal Sandbox.
Es básicamente un "mundo paralelo" donde todo funciona igual que el real, pero el dinero es ficticio. Esto permite probar que todo funciona antes de lanzar una app al mercado.

Para ello, una vez se accede al portal de PayPal Developer se puede ver:
- Cuentas de Business (Vendedor): Es una cuenta ficticia que recibirá el dinero de los usuarios.
- Cuentas de Personal (Comprador): Cuentas con correos falsos y tarjetas de crédito generadas al azar que tienen saldos de, por ejemplo, 5.000€ virtuales para gastar en el juego.

Además, para que el código de React sepa a qué cuenta mandar el dinero, PayPal proporciona un Client ID, que es una cadena de texto que se escribe en el código. Así PayPal sabe que no debe tocar una cuenta real, sino que es una cuenta de pruebas.

## Flujo de puntos
Anteriormente solo se podían conseguir puntos ganando partidas. De esta manera, se pueden comprar 1000 puntos con 1000€.

## Explicación de implementación
