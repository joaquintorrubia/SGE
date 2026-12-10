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

## 1. Visión general y alcance

El objetivo es desplegar un ERP/CRM. He usado Odoo Community 18.0 con PostgreSQL 16, en una arquitectura cliente/servidor. Odoo y PostgreSQL se ejecutan en contenedores Docker conectados por una red interna. 
Es un entorno de desarrollo y pruebas en local. Odoo Community tiene licencia LGPL v3. Las apps marcadas con Actualizar son de Odoo.

## 2. Prerrequisitos del sistema

Odoo necesita como mínimo 2 núcleos, 4 GB de RAM y 10 GB de disco. El equipo usado tiene Windows 11 Pro, un Intel Core i5-12500T (12 núcleos), 16 GB de RAM y 396 GB libres, cumple los requisitos. Las herramientas son Docker 29.7.2, Docker Compose v5.3.1 y Git 2.55.0.

Deben estar libres los puertos 8069 y 8072 (Odoo), 5432 (PostgreSQL), 5050 (pgAdmin) y 8080 y 3306 (Dolibarr).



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
