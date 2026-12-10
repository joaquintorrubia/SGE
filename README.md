# # SGE – Despliegue

He descargado desde github el docker-compose.yml, .gitignore, .env.example y License.

He creado una carpeta en documentos llamada SGE donde he puesto lo que me he descargado en el github.

En Visual Studio he descargado una extensión container sTool para poder realizarlo.  
Una vez abierto la carpeta en visual Studio, he accedido a la terminal y he hecho:

docker compose up \-d   
Después he hecho docker compose ps  

![](assets/img1.png)

En docker se genero los container

![](assets/img2.png)

He puesto http\://localhost:8069 y funciona.  
He puesto la contraseña Master: admin\_master\_sge

![](assets/img3.png)  
He metido mi sesión y contraseña. Funciona bien Odoo  
![](assets/img4.png)

# Dolibarr

Para probar Dolibarr en visual studio hay que meter en la terminal el siguiente comando:

```
docker compose up -d dolibarr-db dolibarr
docker compose ps
```

![](assets/img7.png) 

Para entrar en Dolibarr se tiene que cambiar la contraseña en .env y el usuario admin  
![](assets/img5.png) 

El usuario y la contraseña fue cambiado en .env por admin y contraseña joaquidoli  
Esto es lo que ve en dolibarr  

![](assets/img6.png)
