se ha escogido este dispositivo para presentar los datos en una pantalla
#Hardware
* rasperry pi+ (http://www.raspberryshop.es/)
* 5 inch HDMI LCD v2 (http://www.waveshare.com/wiki/5inch_HDMI_LCD)
* Tarjeta micro SD 8GB
* Conexión de red

#software

* NOOBS (raspbian Jessie) (https://www.raspberrypi.org/help/noobs-setup/)
* Node Js (http://weworkweplay.com/play/raspberry-pi-nodejs/)
   * socket.io (http://socket.io/download/)
   * body-parser (https://github.com/expressjs/body-parser)
   * cookie-parser (https://github.com/expressjs/cookie-parser)
   * request (https://www.npmjs.com/package/request)
   * mime (https://www.npmjs.com/package/mime)
   * jade (https://www.npmjs.com/package/jade)
* crome para raspbian (http://conoroneill.net/running-the-latest-chromium-45-on-debian-jessie-on-your-raspberry-pi-2/)

Instalación

conectar el display LCD (http://www.waveshare.com/wiki/5inch_HDMI_LCD)

Descargar NOOBS y descomprimir el fichero en una tarjeta recién formateada, se recomienda usar SDFormater (https://www.sdcard.org/downloads/formatter_4/eula_windows/).

Insertar la tarjeta en el raspberri, enchufar un teclado y ratón usb, aplicar corriente y esperar a que el sistema operativo Linux Debian se instale en la tarjeta SD.

Una vez arranque el escritorio tendremos que configurar una dirección IP fija, para poder acceder remotamente

Instalamos Crome
Instalamos NodeJs
Instalamos las dependencias NodeJS
 