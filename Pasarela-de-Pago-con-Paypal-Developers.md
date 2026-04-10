Se utiliza una infraestructura de Paypal diseñada específicamente para desarrolladores, llamada PayPal Sandbox.
Es básicamente un "mundo paralelo" donde todo funciona igual que el real, pero el dinero es ficticio. Esto permite probar que todo funciona antes de lanzar una app al mercado.

Para ello, una vez se accede al portal de PayPal Developer se puede ver:
- Cuentas de Business (Vendedor): Es una cuenta ficticia que recibirá el dinero de los usuarios.
- Cuentas de Personal (Comprador): Cuentas con correos falsos y tarjetas de crédito generadas al azar que tienen saldos de, por ejemplo, 5.000€ virtuales para gastar en el juego.

Además, para que el código de React sepa a qué cuenta mandar el dinero, PayPal proporciona un Client ID, que es una cadena de texto que se escribe en el código. Así PayPal sabe que no debe tocar una cuenta real, sino que es una cuenta de pruebas.

## Flujo de puntos
Anteriormente solo se podían conseguir puntos ganando partidas. De esta manera, se pueden comprar 1000 puntos con 1000€.

## Explicación de implementación
El componente **PayPalStore.tsx** es la pieza que conecta el código de la aplicación con los servidores financieros de PayPal.

- PayPalScriptProvider: Es el encargado de ir a buscar el código oficial de PayPal a sus servidores usando el CLIENT ID escrito en el código.
- PayPalButtons: Es un componente inteligente que general el botón de compra de forma dinámica.

### Tres funciones principales
1. createOrder: Se utiliza para decirle a PayPal la compra que se quiere realizar. PayPal genera un ID de orden único en sus servidores.
   - `intent: "CAPTURE"` indica que se quiere cobrar el dinero cuando el usuario acepte, no más adelante.
2. onApprove: Esta función se dispara cuando el usuario pone su contraseña de Sandbox y le da a "Aceptar".
   - `actions.order?.capture()` es la orden final. Hasta que no se llama a esto el dinero no se mueve. Es un paso de seguridad.
   - `details.payer?.name`: Se utiliza el Optional Chaining (?.) para leer el nombre del comprador sin que la App explote si el dato falta.
3. onSuccess: Es el puente que conecta el pago con el juego. Cuando PayPal confirma el éxito, esta función:
   - Actualiza el estado de `totalScore` en React para que el usuario vea el cambio al instante.
   - Llama al `gameService` para que el servidor de Node guarde la compra en MongoDB.


## Ventajas de usar PayPal Developer
- Uso de SDKs oficiales: Se utilizan herramientas oficiales que usan las grandes empresas.
- Seguridad delegada: La aplicación no guarda tarjetas de crédito. Se delega la seguridad en PayPal.
