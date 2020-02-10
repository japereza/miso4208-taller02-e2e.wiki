![](https://raw.github.com/japereza/miso4208-taller02-e2e/master/src/common/images/logo-uniandes.png)

# Descripción

Puppeteer es una librería que provee un API para controlar Chrome (Chromium) a traves del protocolo de "DevTools".
Este ejecuta pruebas de tipo "headless" por defecto pero puede ser configurado para ejecutar de manera completa.

# Reconocimiento de la herramienta

La instalación y ejecución de la herramienta es sencilla:

1. Crear la carpeta donde alojaremos Puppeteer y los "specs" de pruebas ```<nombre_script>.js```
2. Ejecutaremos la instrucción para bajar Puppeter ```npm i puppeteer```
3. Para ejecutar nuestro spec solo debemos correr la instruccion ```node <nombre_script>.js```

Revisando la documentación de Puppeteer, existen distintas versiones las cuales son dependientes a la versión de Chromium.
En nuestro caso queremos usar la ultima versión de Chromium (80.0.3987.0) por lo que la versión de Puppeteer sera la 2.1.0.

En este enlace podemos ver todas las clases disponibles para la versión 2.1.0

https://github.com/puppeteer/puppeteer/blob/v2.1.0/docs/api.md

* class: Puppeteer
* class: BrowserFetcher
* class: Browser
* class: BrowserContext
* class: Page
* class: Worker
* class: Accessibility
* class: Keyboard
* class: Mouse
* class: Touchscreen
* class: Tracing
* class: FileChooser
* class: Dialog
* class: ConsoleMessage
* class: Frame
* class: ExecutionContext
* class: JSHandle
* class: ElementHandle
* class: Request
* class: Response
* class: SecurityDetails
* class: Target
* class: CDPSession
* class: Coverage
* class: TimeoutError

Las clases mas representativas y sus jerarquías pueden describirse mejor en el grafo hallado en la documentación

![](https://user-images.githubusercontent.com/746130/40333229-5df5480c-5d0c-11e8-83cb-c3e371de7374.png)