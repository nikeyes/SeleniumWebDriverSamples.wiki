# Requisitos:
* Firefox 46 o inferior (Firefox 47 y 48 usan geckoDriver que por el momento es muy inestable: GeckoDriver: https://github.com/mozilla/geckodriver/releases)
* Visual Studio 2013 o superior

# Ejercicio:
* Hace una búsqueda en google de la palabra Selenium WebDriver.
* Clickar el primer enlace de los resultados.
* Comprobar que la url es la de la página de Selenium WebDriver.

# Pasos a seguir:
1. Añadir la ruta donde esté instalado Firefox a la variable PATH del sistema
1. Crear un Proyecto de Unit Test en Visual Studio
1. Añadir paquete Nuget de Selenium WebDriver al proyecto (Selenium.WebDriver)
1. Añadir paquete Nuget de Selenium Support al proyecto (Selenium.Support)
1. Borrar UnitTest1 del proyecto
1. Crear un nuevo test desde Botón Derecho-> Add -> Unit Test y llamarlo Debug_BusquedaEnGoogleTestInFirefox
1. Añadir el código del ejemplo 1: [Código Ejemplo1](https://github.com/nikeyes/SeleniumWebDriverSamples/tree/master/SeleniumWebDriverSamples/SeleniumWebDriverSamples/Ejemplo1)
1. Ejecutar el test con Debug paso a paso para ver que ocurre en cada paso. Funciona OK.