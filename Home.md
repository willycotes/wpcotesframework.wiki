## Trabajando con git flows

Las siguientes ramas al crearlas se deben nombran con el numero de versión a implementar de la siguiente manera:

- Rama de lanzamiento: release-2.0.0
- Rama de corrección de errores rápidos: hotfix-2.1.0
- Rama de corrección de errores: bugfix-2.1.2

La rama de actualización de dependencia se nombra update-name_dep y se utiliza para actualizar el core de wordpress, actualización de temas y plugins, entre otros...

La rama de funciones se nombra feature-name_feature.

En todas las ramas anteriores se realiza el merge con la rama principal y la rama de desarrollo, la única excepción a la regla aquí es que, cuando existe una rama de versión o lanzamiento(release), los cambios de revisión(butfix y hotfix) deben fusionarse en esa rama de versión, en lugar de develop. Volver a fusionar la corrección de errores en la rama de lanzamiento eventualmente resultará en la fusión de la corrección de errores develop también, cuando la rama de lanzamiento finalice. (Si el trabajo develop requiere esta corrección de error de inmediato y no puede esperar a que finalice la rama de lanzamiento, también puede fusionar la corrección de error con develop ahora).

Inmediatamente después de hacer el merge de una rama de version con la rama principal se debe etiquetar la rama principal con dicha version con el comando git tag -a version-number o con git tag -m para agregar un mensaje como con git commit.

Si usamos git-flow (herramienta CLI) y publicamos un release, debemos publicar los tags en el repositorio remoto con git push --tags ya que los comandos de git-flow ya nos crea la etiqueta automáticamente.

La ramas feature se hace merge solo con la rama develop, asi si hay una rama release abierta, la funcionalidad debe esperar a su debido proceso para el proximo release, ya que antes de crear el release se analizo que ya era el momento de crearse ese lanzamiento con las funciones que ya estaban listas.

## Configuración de secuencia de fin de línea.

Los sistemas Unix como Linux y macOS usan LF, el carácter de avance de línea, para los saltos de línea de forma predeterminada. Windows, por otro lado, es especial y usa CR/LF, de forma predeterminada, el carácter de retorno de carro Y avance de línea.
Para evitar problemas se debe cambiar todo su código al valor predeterminado de Unix de LF.

Configuración de VSCode de manera global para LF

    {
      "files.eol": "\n",
    }

Para convertir todos los archivos de crlf a lf ejecutar:

    git config core.autocrlf false
    git rm --cached -r .
    git reset --hard

Si tiene un entorno de desarrollo Node.js e prettier instalado, una forma de reemplazar todo CRLF por LF es ejecutarlo prettier --end-of-line lf --write en la línea de comando.

Otra forma es establecer la endOfLine opción lf en el .prettierrc archivo de configuración y colocar una secuencia de comandos en su package.json gusto, así:

    "scripts": {
      "format": "prettier --end-of-line lf --write"
    }

## Submódulos de GitHub.

Cuando estaba lidiando con un proyecto complejo con algunos submódulos, los submódulos siempre se ensucian después de configurarlos de forma independiente. Esto es muy común pero causa que todo el git esté sucio y feo.
Para resolver este problema edite el submodulo especifico en el .gitsubmodules file y agregue la linea "ignore = dirty".

## Configuración de identacion de VSCode.

Configurar indentación en vscode a solo tabs de 2 espacios.
"editor.detectIndentation": false,
"editor.tabSize": 2,
"editor.insertSpaces": false,

- "editor.detectIndentation": false, permite que la configuración del ancho de un tabs ("editor.tabSize": 2) tenga efecto.
- "editor.insertSpaces": false, desactiva el uso de espacios para la indentación. De esta manera sólo queda configurado el uso de tabs, evitando así muchos errores en los linter configurados por tabulación, el cual marcarian error si detecta que se tabulo con espacio. Ejemplo phpcs wordpress standard.

## Configuración de phpcs.

Instalamos las siguientes dependencias:

- squizlabs/php_codesniffer: phpcs
- wp-coding-standards/wpcs: wordpress phpcs standard
- dealerdirect/phpcodesniffer-composer-installer: plugins que conecta todos los "phpcs code standard" instalados en la configuración de phpcs local automáticamente.

Para que phpcs pueda funcionar bien en el proyecto, agregamos la siguiente configuración local en vscode.

    {
      "phpcs.enable": true,
      "phpcs.standard": "WordPress",
      "phpcs.executablePath": "vendor/squizlabs/php_codesniffer/bin/phpcs"
    }


## Cambiar el prefijo de una base de datos.

1. Renombrar las siguientes tablas:

		RENAME TABLE `wp_commentmeta` TO `myprefix_commentmeta`;
		RENAME TABLE `wp_comments` TO `myprefix_comments`;
		RENAME TABLE `wp_links` TO `myprefix_links`;
		RENAME TABLE `wp_options` TO `myprefix_options`;
		RENAME TABLE `wp_postmeta` TO `myprefix_postmeta`;
		RENAME TABLE `wp_posts` TO `myprefix_posts`;
		RENAME TABLE `wp_terms` TO `myprefix_terms`;
		RENAME TABLE `wp_termmeta` TO `myprefix_termmeta`;
		RENAME TABLE `wp_term_relationships` TO `myprefix_term_relationships`;
		RENAME TABLE `wp_term_taxonomy` TO `myprefix_term_taxonomy`;
		RENAME TABLE `wp_users` TO `myprefix_users`;
		RENAME TABLE `wp_usermeta` TO `myprefix_usermeta`;

2. Cambiar los prefijos almacenados como valores en las siguientes tablas:

	- Para la tabla myprefix_options:

		SELECT * FROM `myprefix_options` WHERE `option_name` LIKE '%wp_%'

	- Para la tabla myprefix_usermeta:

		SELECT * FROM `myprefix_usermeta` WHERE `meta_key` LIKE '%wp_%'

	- Para la tabla myprefix_termmeta:

		SELECT * FROM `myprefix_termmeta` WHERE `meta_key` LIKE '%wp_%'