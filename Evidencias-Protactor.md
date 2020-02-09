![](https://raw.github.com/japereza/miso4208-taller02-e2e/master/src/common/images/logo-uniandes.png)

# Instalación

Se realiza el procedimiento de clonado del proyecto y se procede a hacer el ```npm install ```.

Sin embargo al ejecutar el comando ´´´ng e2e´´´ nos sale un error por politica de seguridad en Windows

![](https://raw.github.com/japereza/miso4208-taller02-e2e/master/protactor/evidencias/01-instalacion.JPG)

Se investiga y se hace la configuracion para solventar el impase de la politica de seguridad.
Una vez volvemos a ejecutar ```ng e2e``` nos sale un problema por tener una versión desactualizada de Chrome.
 
![](https://raw.github.com/japereza/miso4208-taller02-e2e/master/protactor/evidencias/02-ng_e2e_error_chrome.JPG)

Por lo cual procedemos obtener la ultima versión de Chrome
 
![](https://raw.github.com/japereza/miso4208-taller02-e2e/master/protactor/evidencias/03-chrome_actualizando.JPG)

Finalmente logramos ejecutar '''ng e2e''' con exito y las pruebas son ejecutadas en 23 segundos
 
![](https://raw.github.com/japereza/miso4208-taller02-e2e/master/protactor/evidencias/04-nge2e_exito.JPG)

Se alcanza a hacer una toma de protactor corriendo el spript de pruebas [app.e2e-spec.ts](https://github.com/japereza/miso4208-taller02-e2e/blob/master/protactor/e2e/src/app.e2e-spec.ts) mientras controla el Chrome para este fin
 
![](https://raw.github.com/japereza/miso4208-taller02-e2e/master/protactor/evidencias/05-protactor_corriendo.jpg)

