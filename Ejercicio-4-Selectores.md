# 1. Tipos de selectores disponibles:
* ID -> **webDriver.FindElement(By.Id(**"user"))
* Name -> **webDriver.FindElement(By.Name(**"username"))
* Link Text -> **webDriver.FindElement(**By.LinkText("Login"))
* Partial Link Text -> **webDriver.FindElement(By.PartialLinkText(**"Next"))
* XPath -> **webDriver.FindElement(By.Xpath(**"//div[@id="login"]/input"))
* Tag Name -> **webDriver.FindElement(By.TagName(**"body"))
* Class Name -> **webDriver.FindElement(By.ClassName(**"table"))
* CSS -> **webDriver.FindElement(By.CssSelector(**"#login > input[type="text"]"))

# 2. Acciones básicas:
* SendKeys("Texto")
* Clear()
* getText()
* Submit()
* GetAttribute("nombre atributo")
* Click()

* Uso: **Elemento.Accion**
* Ejemplo: 
```cs
webDriver.FindElement(By.LinkText("Download")).Click();
```

# 3. Acciones avanzadas:
* ClickAndHold()
* ContextClick()
* DoubleClick()
* DragAndDrop()
* DragAndDropToOffset()
* MoveByOffset()
* MoveToElement()
* Release()
* KeyDown()
* KeyUp()

*Ejemplo:
```cs
IWebElement elem = webDriver.FindElement(By.Id("pass"));
Actions builder = new Actions(driver);
builder.ContextClick(elem)
.SendKeys(Keys.Down)
.SendKeys(Keys.Down)
.SendKeys(Keys.Down)
.SendKeys(Keys.Down)
.SendKeys(Keys.Return)
.Perform();
```


# 3. Pasos a seguir:
1. Navegar a la página: https://cbracco.github.io/html5-test-page/ y probar los selectores
1. Escribir texto en un input
1. Seleccionar una opción de un checkbox
1. Seleccionar una opción de un DropDownList
1. Click en un link
1. Click en un botón
1. Navegar hasta: http://m.habitaclia.com/comprar-vivienda-en-barcelona/provincia_barcelona-barcelones-area_6/m_filtros.htm y desmarcar el checkbox "Pisos"


