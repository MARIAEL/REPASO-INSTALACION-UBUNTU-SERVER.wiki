#cp  

Sirve para copiar ficheros, los directorios no se copian así.  

#cp -l  ORIGEN DESTINO  
Hay que poner el comando (cp) seguido de las opciones si procede (-l) y la ruta origen y la ruta destino donde vamos a copiar el archivo.  

#cp -i  

La opción -i sirve para que nos pida confirmación a la hora de copiar el archivo al destino, pues si hay otro igual lo machacaría con el de origen sin preguntar.  

cp -i p1.txt p2.txt
(preguntará ¿sobreescribir p2.txt? s/n)

#cp -R  
Copia directorios recursivamente.  
Cuando copiemos directorios poner R para que nos los copie correctamente, pues con r podría dar error.  
Es conveniente que pongamos siempre ./ que le indica donde estamos:  
cp -R ./videos ./documentos  
ls ./documentos (nos los listará).

#./*  
Con esta opción aplicada al comando cp nos copiará todo lo que hay en el archivo origen pero sin copiar la carpeta origen cp -R ./* carpeta destino  

#rm -R  

#rm -RF  

#rm -Ri  

#rmdir  


#man cp  
Nos aparecerá en la pantalla el manual del comando solicitado.  
Para salir del manual CTRL z  

#ls D*  

#ls *i?o*  

#touch p1.txt  


