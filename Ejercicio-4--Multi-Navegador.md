# 1. Firefox 47+ (no recomendable por el momento, el driver es muy inestable)
* Utilizar el Webdriver GeckoDriver https://github.com/mozilla/geckodriver/releases, antes conocido como Wires. Descargar
* Copiar el ejecutable en una carpeta.
* Añadir la carpeta a la variable PATH del sistema.
* Ejemplo:
```cs
using OpenQA.Selenium.Firefox;
// ...
FirefoxProfile profile = new FirefoxProfile();
profile.AcceptUntrustedCertificates = true;
IWebDriver webDriver = new FirefoxDriver(profile);
```

* Si esto no funciona utiliar esta inicialización para crear el objeto webDriver: 

```cs
using OpenQA.Selenium.Firefox;
// ...
FirefoxBinary binary = new FirefoxBinary(@"C:\Program Files\Mozilla Firefox\Firefox.exe");
FirefoxProfile profile = new FirefoxProfile();
profile.AcceptUntrustedCertificates = true;
IWebDriver webDriver = new FirefoxDriver(binary, profile);
```

# 2. Firefox 46-
* WebDriver viene integrado. Solo hay que añadir la ruta de instalación a la variable de sistema PATH.
* Ejemplo: 
```cs
using OpenQA.Selenium.Firefox;
// ...
FirefoxProfile profile = new FirefoxProfile();
profile.AcceptUntrustedCertificates = true;
IWebDriver webDriver = new FirefoxDriver(profile);
```

* Si esto no funciona utiliar esta inicialización para crear el objeto webDriver: 

```cs
using OpenQA.Selenium.Firefox;
// ...
FirefoxBinary binary = new FirefoxBinary(@"C:\Program Files\Mozilla Firefox\Firefox.exe");
FirefoxProfile profile = new FirefoxProfile();
profile.AcceptUntrustedCertificates = true;
IWebDriver webDriver = new FirefoxDriver(binary, profile);
```


# 3. Chrome: 
* Descargar ChromeDriver de http://chromedriver.storage.googleapis.com/index.html. Mirar el fichero LATEST_RELEASE para saber cual es la última versión.
* Copiar el ejecutable en una carpeta.
* Añadir la carpeta a la variable PATH del sistema
* Ejemplo:
```cs
using OpenQA.Selenium.Chrome;
//...
IWebDriver webDriver = new ChromeDriver();
```

# 4. Internet Explorer:
* Descargar el driver de http://www.seleniumhq.org/download/ apartado: The Internet Explorer Driver Server
* Instalar. Toda la información relativa a la instalación está en: https://github.com/SeleniumHQ/selenium/wiki/InternetExplorerDriver
* Yo tuve que ir a la configuración de IE, pestaña Seguridad y para todas las zonas tener activado o desactivo el flag "Activar modo protegido": http://www.software-testing-tutorials-automation.com/2015/07/how-to-run-selenium-webdriver-test.html
* Ejemplo:
```cs
using OpenQA.Selenium.IE;
//...
InternetExplorerOptions optionsIE = new InternetExplorerOptions();
optionsIE.PageLoadStrategy = InternetExplorerPageLoadStrategy.Eager;
optionsIE.EnsureCleanSession = true;
IWebDriver webDriver = new InternetExplorerDriver(optionsIE);
```

# 5. Edge:
* Descargar WebDriver de: https://www.microsoft.com/en-us/download/details.aspx?id=48212
* Instalar
* Ejemplo: 
```cs
using System.IO;
using OpenQA.Selenium.Edge;
// ...
string serverPath = "Microsoft Web Driver";
if (System.Environment.Is64BitOperatingSystem)
{
serverPath = Path.Combine(System.Environment.ExpandEnvironmentVariables("%\
ProgramFiles(x86)%"), serverPath);
}
else
{
serverPath = Path.Combine(System.Environment.ExpandEnvironmentVariables("%\
ProgramFiles%"), serverPath);
}
// location for MicrosoftWebDriver.exe
EdgeOptions options = new EdgeOptions();
options.PageLoadStrategy = EdgePageLoadStrategy.Eager;
IWebDriver webDriver = new EdgeDriver(serverPath, options);
```

# Cambiar UserAgent

# Ejecutar el mismo test en varios navegadores

# Ejecutar un test con el emulador móvil de Chorme
