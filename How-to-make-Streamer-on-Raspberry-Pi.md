![](https://images-na.ssl-images-amazon.com/images/I/91zSu44%2B34L._SX466_.jpg)

Instalar dependencias
sudo apt-get install build-essential libpcre3 libpcre3-dev libssl-dev 

Descargar Nginx
wget http://nginx.org/download/nginx-1.15.8.tar.gz

Descargar RTMP Module para Nginx
git clone https://github.com/sergey-dryabzhinsky/nginx-rtmp-module.git

Procedemos a extraer Nginx
tar -zxvf nginx-1.15.8.tar.gz

Mantener el modulo
Nginx-RTMP-Module

Empezamos a realizar configuraciones dentro de nginx folder
cd nginx-1.15.8
./configure --with-http_ssl_module --add-module=../nginx-rtmp-module
make
sudo make install 

Verificar nginx.conf
/usr/local/nginx/conf/nginx.conf
el modulo de rtmp

Ejecutamos Nginx
sudo /usr/local/nginx/sbin/nginx

Ahora realizamos la instalacion de ffmpeg
sudo apt-get install ffmpeg


Ejecutamos para empezar la transmision alguna de estas configuraciones
avconv -f video4linux2 -r 10 -i /dev/video0 -pix_fmt yuv420p -r 10 -f flv rtmp://127.0.0.1/live
avconv -f video4linux2 -i /dev/video0 -c:v libx264 -pix_fmt yuv420p -an -f flv rtmp://127.0.0.1/live
ffmpeg -f video4linux2 -i /dev/video0 -c:v libx264 -an -f flv rtmp://127.0.0.1/live


