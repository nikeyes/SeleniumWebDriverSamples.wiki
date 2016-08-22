# Requisitos:
* Firefox 46 o inferior (Firefox 47 y 48 usan geckoDriver que por el momento es muy inestable: GeckoDriver: https://github.com/mozilla/geckodriver/releases)
* Visual Studio 2013 o superior
* Copiar carpeta Ejemplo1: [Código Ejemplo 1](https://github.com/nikeyes/SeleniumWebDriverSamples/tree/master/SeleniumWebDriverSamples/SeleniumWebDriverSamples/Ejemplo1) en Carpeta Ejemplo2:

# Pasos a seguir:
1. Ejecutar el test sin paso a paso (El test no funciona.....)
1. Primero descomentar wait explícito y ejecutar el test
1. Comentar wait explícito, descomentar wait until y ejecutar el test. 
1. La web llega a Selenium WebDriver pero el test sigue fallando.
1. Explicar casuística buscador de google y links: Los anchors de google apuntan a urls propias de google para hacer rastreo de Urls. El link real a donde se redirije está en el atributo "data-href" del anchor y se usa en el mousedown,
1. Discutir cual es mejor opción: añadir waits, validar "data-href", otros.
