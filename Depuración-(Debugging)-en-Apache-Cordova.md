# Depuración (Debugging) en Apache Cordova

## Estado del Arte

La depuración para aplicaciones con Cordova no existen herramientas tan maduras como para aplicaciones nativas o para aplicaciones web. El principal obstáculo es que el navegador para ser depurado está en su dispositivo móvil o simulador. Esto hace que sea difícil de sincronizar los "breakpoints" o los "Stack Traces". No obstante, Existen herramientas útiles para este fin.
 
## Tecnicas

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

#### Imitando el entorno móvil

##### Viewport

Esto es bastante sencilla. Sólo buscar la herramienta adecuada para que adapte las diferentes resoluciones presentes en los dispositivos móviles. Dos herramientas para este fin:

* [Chrome DevTools](https://developer.chrome.com/devtools)
* [Firefox Developer Edition](https://developer.mozilla.org/en-US/docs/Tools)

##### Touch Events

In Google Chrome, you can open the WebInspector Settings (gear in the bottom right of WebInspector) to enable Touch Event emulation.

#### Debugging your Application

With the desktop browser, you can leverage the browser's debugging tools. In a WebKit browser, you can open WebInspector to inspect the DOM and debug JavaScript. Most other browsers have an equivalent debugging tool.

<a href="#" name="additional-tools"></a>
#### Additional Tools

- [PhoneGap Emulator](http://emulate.phonegap.com) uses Ripple to emulate the PhoneGap API.
- [Ripple Emulator](http://ripple.incubator.apache.org/) emulates the PhoneGap API.
- [ScreenQueri.es](http://screenqueri.es/) to preview exact device screen sizes.
- [thumbs.js](http://mwbrooks.github.com/thumbs.js/) is a TouchEvent polyfill.
- [PhoneGap Desktop](https://github.com/jxp/phonegap-desktop) is a mocking library for the PhoneGap API.

### Remote Web Inspector

After you've developed the first stage of your application with your desktop browser, you will want to test it on a mobile device. The main hurdle with testing on a mobile device is that you will not have access to WebInspector. This is where a remote web inspector steps in.

#### Safari Remote Debugging

If you are doing iOS PhoneGap debugging and have the [Safari Develop Menu](http://hints.macworld.com/article.php?story=20030110063041629) enabled, you can access the currently active session through the built-in Safari Web Inspector. To activate, go to Develop -> (iPad || iPhone) Simulator (normally, the third menu item) and click the active session you want to connect to. Voila!

#### Chrome Remote Debugging

If you are doing Android PhoneGap debugging and have an Android 4.4 device and Chrome 30+, you can use the
new [WebView Debugging tools](https://developers.google.com/chrome-developer-tools/docs/remote-debugging#debugging-webviews) added in Android 4.4. If you are using Cordova 3.3 or higher, this is already supported, and only requires the Debuggable flag in your **AndroidManifest.xml**. For Cordova 3.2, you will need to [enable WebView debugging using some code](https://developers.google.com/chrome-developer-tools/docs/remote-debugging#configure-webview), or [by use of a plugin](https://github.com/jrstarke/webview-debug).

#### GapDebug

A complete iOS and Android debugging experience for PhoneGap and Cordova apps, debug on both Windows and Mac platforms. Automated plug-and-go debugging with no requirement to build debug support into your app. GapDebug integrated versions of the Safari Webkit Inspector for iOS debugging and Chrome Dev Tools for Android debugging. GapDebug is maintained by Genuitec and is a always free tool. 

[Try GapDebug here.](https://www.genuitec.com/products/gapdebug?utm_source=github&utm_medium=forum&utm_campaign=gapdebug)

#### Weinre

Weinre is a remote WebInspector that will debug any browser remotely. It is not quite a full-fledged debugger, but gives you a live view of the DOM and access to the JavaScript console. Unfortunately, no breakpoints or stack traces are available, but the JavaScript console can lend clues about errors.

You can [run Weinre locally](http://people.apache.org/~pmuellr/weinre/docs/latest/) or [use debug.phonegap.com](http://debug.phonegap.com).

#### WebKit's Remote Web Inspector

WebKit has the ability to connect it's WebInspector to remote WebKit browsers, although few mobile platform support this feature.

- [BlackBerry supports Remote Web Inspector](http://docs.blackberry.com/en/developers/deliverables/38982/Getting_started_with_Web_Inspector_1695020_11.jsp)
- [iOS has unofficial support for Remote Web Inspector](http://www.mobilexweb.com/blog/debugging-web-safari-phonegap-iphone-ipad)

#### jsHybugger

jsHybugger is a (commercially available) tool that lets you debug PhoneGap apps on Android using Chrome DevTools. A plugin for PhoneGap 3.x and library for PhoneGap 2.x is available.
Install jsHybugger from GitHub with the following command. This adds the plugin to your PhoneGap 3.x application.

    phonegap local plugin add https://github.com/jsHybugger/cordova-plugin-jshybugger.git

After installing and starting the app on the device, you can use Chrome DevTools on a desktop machine to debug the app.

##### Example workflow

    phonegap create <name-of-project>
    cd <name-of-project>
    phonegap local plugin add https://github.com/jsHybugger/cordova-plugin-jshybugger.git
    phonegap build android
    phonegap run android --device

See the [jsHybugger](http://www.jshybugger.com) home page for details.

#### Additional Debugging Resources

- [JSBin](http://jsbin.com)

### Log Messages

When all else fails, you can always use `console.log('...');` or `alert('...');` to mobile web application. I know it's not pretty, but it can help when you're in a jam.

Advanced log message handling can be found on [[Exception Log Handling]].

#### Android

On Android, all `console.log('...');` messages will appear as printouts in the command-line tool `logcat`, which is bundled with the Android SDK and integrated into the Android Eclipse plugin.

#### BlackBerry

On BlackBerry, all `console.log('...');`  are printed to the BlackBerry's Event Log. The Event Log can be accessed by pressing `ALT + LGLG`.

#### iOS

On iOS, all `console.log('...');` are output to the Xcode Debug Area console. 