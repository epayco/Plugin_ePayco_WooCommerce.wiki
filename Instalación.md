## **Instalación**
### Desde WordPress
* Ve a Plugins > Añadir nuevo.
* Busca:[ePayco](https://wordpress.org/plugins/epayco-gateway/# )
* Instala y activa el plugin oficial.
### Manual
```git
$ git clone https://github.com/epayco/Plugin_ePayco_WooCommerce.git
$ cd epayco-woocommerce
$ zip -r epayco.zip .
```
* Sube el archivo ZIP desde WordPress > Plugins > Añadir nuevo > Subir plugin.

## Pasos

<img src="https://github.com/epayco/Plugin_ePayco_WooCommerce/blob/master/ImgTutorialWooCommerce/tuto-1.png" width="400px"/>
<img src="https://github.com/epayco/Plugin_ePayco_WooCommerce/blob/master/ImgTutorialWooCommerce/tuto-2.png" width="400px"/>
<img src="https://github.com/epayco/Plugin_ePayco_WooCommerce/blob/master/ImgTutorialWooCommerce/tuto-3.png" width="400px"/>
<img src="https://github.com/epayco/Plugin_ePayco_WooCommerce/blob/master/ImgTutorialWooCommerce/tuto-4.png" width="400px"/>
<img src="https://github.com/epayco/Plugin_ePayco_WooCommerce/blob/master/ImgTutorialWooCommerce/tuto-5.png" width="400px"/>
<img src="https://github.com/epayco/Plugin_ePayco_WooCommerce/blob/master/ImgTutorialWooCommerce/tuto-6.png" width="400px"/>
<img src="https://github.com/epayco/Plugin_ePayco_WooCommerce/blob/master/ImgTutorialWooCommerce/tuto-7.png" width="400px"/>
<img src="https://github.com/epayco/Plugin_ePayco_WooCommerce/blob/master/ImgTutorialWooCommerce/tuto-8.png" width="400px"/>

## **Estructura del Proyecto**
````
 .# root of the application
|
├──── .github # Configuración específica de GitHub para automatizar flujos de trabajo
|     |
│     └──── workflows # CI y automatizaciones del proyecto
|
├──── .vscode # Configuraciones específicas para Visual Studio Code
|
├──── config # Recursos de configuración de php
|
├──── php # Recursos de desarrollo, debuger y configuración del servidor
|
├──── www # Código fuente de la aplicación
|     |
│     ├──── epayco # Contenedor de los modulos de la aplicación
|           |
│           └──── config # Módulo de conexión a la base de datos
|           |     
|           ├──── includes # Módulo que interactua con las APIs y mysql para instalar y modificar la configuración en la tienda
|           |
|           └────  src # Modelos del aplicativo
|     
├── .env.example # Plantilla de variables de entorno para desarrollo
|
├── .gitignore # Ignora archivos/directorios en el control de versiones de Git
|
├── Dockerfile # Configuración para construir imágenes de Docker
|
├── README.md # Documentación principal del proyecto
|
├── docker-compose.yml # Configuración de Docker Compose
````