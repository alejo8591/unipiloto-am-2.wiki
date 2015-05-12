# Depuración (Debugging) en Apache Cordova

## Estado del Arte

para depurar aplicaciones escritas con Cordova no existen todavía herramientas maduras como para aplicaciones nativas o para aplicaciones web. El principal "problema" es que el navegador donde va a depurar la App se encuentra en el dispositivo o en el emulador. Esto hace que sea difícil de sincronizar los "breakpoints" o los "Stack Traces". No obstante, Existen herramientas útiles para este fin. 
Las siguientes herramientas son las que he venido trabajando y hasta el momento me han sido muy funcionales y se ha podido depurar de manera simple y con paciencia las Apps construidas.
 
## Técnicas

### Escritorio

El navegador de escritorio es una herramienta poderosa para el desarrollo web móvil. Sorprendentemente, la mayoría de su desarrollo móvil se puede previsualizar y depurar en el navegador. Los principales escollos de la utilización de un navegador de escritorio en comparación con navegador móvil prestan precisión, rendimiento de JavaScript, y la disponibilidad de la API. Sin embargo, estas trampas pueden ser vencido con algunos [Herramientas adicionales](#Herramientas-Adicionales)

#### En Base a un Navegador de Escritorio

Al escoger un navegador de escritorio, debe considerar la plataforma móvil a la cual va dirigido el desarrollo. Cada plataforma móvil utiliza un navegador diferente y mientras que usted no pueda encontrar exactamente el mismo navegador en el escritorio, puede coincidir con los motores del navegador. A continuación se muestra una tabla que enumera los escritorios de los navegadores para cada plataforma:

<table>
  <tr>
    <th>Plataforma Móvil</th>
    <th>Motor del Navegador Móvil</th>
    <th>Navegador de Escritorio Compatible</th>
  </tr>
  <tr>
    <td>Android</td>
    <td>WebKit</td>
    <td>Apple Safari, Google Chrome</td>
  </tr>
  <tr>
    <td>Bada</td>
    <td>WebKit</td>
    <td>Apple Safari, Google Chrome</td>
  </tr>
  <tr>
    <td>BlackBerry 5.0</td>
    <td>Proprietary</td>
    <td>None</td>
  </tr>
  <tr>
    <td>BlackBerry 6.0+</td>
    <td>WebKit</td>
    <td>Apple Safari, Google Chrome</td>
  </tr>
  <tr>
    <td>iOS</td>
    <td>WebKit</td>
    <td>Apple Safari, Google Chrome</td>
  </tr>
  <tr>
    <td>webOS</td>
    <td>WebKit</td>
    <td>Apple Safari, Google Chrome</td>
  </tr>
  <tr>
    <td>Windows Phone</td>
    <td>Internet Explorer</td>
    <td>Internet Explorer</td>
  </tr>
</table>

#### Imitando el Entorno Móvil

##### Viewport

Esto es bastante sencilla. Sólo buscar la herramienta adecuada para que adapte las diferentes resoluciones presentes en los dispositivos móviles. Dos herramientas para este fin:

* [Chrome DevTools](https://developer.chrome.com/devtools)
* [Firefox Developer Edition](https://developer.mozilla.org/en-US/docs/Tools)

##### Touch Eventos

En Google Chrome, puedes abrir las Opciones del WebInspector; para habilitar la emulación Evento Touch.

#### Depuración de la App

Con el navegador de escritorio, puede aprovechar las herramientas de depuración de tu navegador. En un navegador con motor WebKit, puede abrir WebInspector para inspeccionar el DOM y depurar JavaScript. La mayoría de los otros navegadores tienen una herramienta de depuración equivalente.

<a href="#" name="Herramientas-Adicionales"></a>
#### Herramientas Adicionales

* [Ripple Emulator](http://ripple.incubator.apache.org/) emula parte de la API de Apache Cordova.
* [ScreenQueri.es](http://screenqueri.es/) para previsualizar los tamaños de pantalla de dispositivos de manera exacta exacta.

#### WEb INspector REmote (WEINRE)

[WEINRE](http://people.apache.org/~pmuellr/weinre-docs/latest/) es una herramienta de depuración prácticamente depura cualquier navegador de forma remota. No es a mejor herramienta para depurar, pero le da una vista en vivo del DOM y el acceso a la consola de JavaScript. Desafortunadamente, no hay "breakpoints" o "Stack Traces", pero la consola de JavaScript pueden prestar pistas sobre errores.

### Firefox OS

> Para los desarrolladores, lo más importante es entender que la totalidad de la interfaz de usuario es una aplicación Web capaz de mostrar y lanzar otras aplicaciones Web. Cualquier aplicación que usted haga a la interfaz de usuario y cualquier aplicación que usted cree para ejecutarse en Firefox OS son aplicaciones Web creadas usando HTML, CSS y JavaScript, aunque con un amplio acceso al hardware del dispositivo y los servicios del equipo. [Tomado de la fuente oficia de Firefox OS](http://ow.ly/MS9SK)

En base a esta definición y la experiencia construyendo Apps; Firefox OS es una herramienta ideal para depurar HTML5, CSS3, JavaScript y algo muy importante que puede llegar a ser el consumo de APIs ya sea a través de un API construida por el equipo de desarrollo o algún API externa y/o de terceros.

[Base y parte fuente de esta pagina](http://bit.ly/1EBusl1)