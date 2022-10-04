# Autenticación

La autenticación al servicio debe ser enviada sobre el objeto auth, el cual debe contener los siguientes atributos:

Valores como login y secretKey son suministrados por Placetopay. El nonce es un valor aleatorio por cada solicitud

VALOR	DESCRIPCIÓN
login	Identificador del sitio.
tranKey	Valor formado por la siguiente operación: Base64(SHA-1(nonce + seed + secretKey)). (El nonce dentro de la operación es el original, es decir, el que no está en Base64.)
nonce	Valor aleatorio para cada solicitud codificado en Base64.
seed	Fecha actual, la cual se genera en formato ISO 8601.
AVISO IMPORTANTE:

Sus claves de API tienen muchos privilegios, asegúrese de mantenerlas seguras. No comparta sus claves secretas de API en áreas de acceso público como GitHub, código del lado del cliente, etc.
[Posibles errores](https://docs-gateway.placetopay.com/docs/webcheckout-docs/9d6ee5d256b71-autenticacion#posibles-errores)
``# CÓDIGO	CAUSA``
``100	UsernameToken no proporcionado (Encabezado de la autorización mal formado).``
``101	Identificador de sitio no existe ( Login incorrecto o no se encuentra en el ambiente).``
``102	El hash de TranKey no coincide (Trankey incorrecto o mal formado).``
``103	Fecha de la semilla mayor de 5 minutos.``
``104	Sitio inactivo.``
``105	Sitio expirado.``
``106	Credenciales expiradas.``
``107	Mala definición del UsernameToken (No cumple con el encabezado WSSE).``
``200	Saltar el encabezado de autenticación SOAP.``
``10001	Contacte a Soporte.``
***
