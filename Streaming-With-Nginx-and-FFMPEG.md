![Streaming](https://www.vsn-tv.com/wp-content/uploads/2016/06/Cloud-streaming-platform-vsn.jpg)

**Requerimientos:**
* Nginx with rtmp-module
* FFMPEG

**Descargar:**
* Nginx 
https://github.com/illuspas/nginx-rtmp-win32/releases/tag/v1.0
* FFMPEG
https://github.com/illuspas/nginx-rtmp-win32/releases/tag/v1.0

**Como Instalar:**
**FFMPEG:**
* Solo seguir las instrucciones al instalar FFMPEG 
* Agregarlo a las variables de entorno
**NGINX:**
* Poner la carpeta de nginx en C:\\
* Agregarlo a las variables de entorno

**Como Ejecutar:**
**NGINX**
* nginx start
Nota:Recordar que se debe configurar nginx.conf

**FFMPEG**
* ffmpeg -list_devices 1 -f dshow -i dummy
* ffmpeg -f dshow -i video="Camera Source" -r 5 -f flv rtmp://127.0.0.1/live
