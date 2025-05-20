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