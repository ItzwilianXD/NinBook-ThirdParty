# NinBook 2.0.0 — Materiales para sustitución de bibliotecas / Library replacement materials

Esta copia de prueba contiene los binarios compilados de NinBook 2.0.0 para Windows x64 extraídos del paquete de distribución 2.0.0.0, sin modificar el código ni los archivos binarios de la aplicación. No es el proyecto de Visual Studio ni incluye sus fuentes propias. Está destinada a probar una vía de sustitución y reenlace fuera de la carpeta protegida de Microsoft Store. No constituye una certificación de cumplimiento LGPL.

## Uso y comprobación en Windows

1. Cierra NinBook y guarda copias de tus notas. Esta copia puede compartir preferencias o archivos de recuperación con la aplicación instalada; no es un entorno aislado.
2. Extrae todo el ZIP en una carpeta de tu usuario, por ejemplo Documentos\NinBook-Prueba-LGPL. No ejecutes desde el ZIP ni desde WindowsApps. No requiere modificar permisos de WindowsApps, instalar certificados ni desactivar protecciones.
3. Abre NinBook.Escritorio\NinBook.Escritorio.exe. Si Windows advierte de un archivo desconocido, comprueba la procedencia e integridad; no desactives la protección del sistema. La ejecución fuera de MSIX puede necesitar Microsoft Visual C++ Redistributable x64 y WebView2 Runtime. Comprueba música, vídeo, portadas, volumen, notas, dictado y cierre.
4. Para la prueba de sustitución, crea otra copia de esta carpeta, cierra el programa y guarda una copia de las DLL originales fuera de ella. Sustituye exclusivamente las bibliotecas de terceros por compilaciones compatibles de confianza (misma API/ABI y arquitectura); no descargues DLL de sitios desconocidos. No uses privilegios de administrador.
5. TagLibSharp.dll, LibVLCSharp.dll y LibVLCSharp.Avalonia.dll están junto al ejecutable. El motor VLC x64 está en libvlc\win-x64\: libvlc.dll, libvlccore.dll y plugins\. Los archivos nativos deben formar un conjunto compatible; no mezcles versiones arbitrarias. Comprueba que se carga la biblioteca modificada (por ejemplo con el depurador y una marca de diagnóstico inocua compilada en ella) y que la función correspondiente funciona. Repite con las bibliotecas LGPL aplicables. Si falla, restaura la copia original; no publiques como solución validada.
6. Conserva el ZIP original y las fuentes correspondientes. Los hashes de los binarios originales están en BINARIOS-SHA256.txt. Los hashes de una biblioteca modificada por el usuario serán distintos: no son una restricción para ejecutar su modificación.

La edición de Microsoft Store permanece intacta. La carpeta extraída es modificable, pero aún no se ha comprobado en Windows ni se ha validado su suficiencia como vía de cumplimiento de la sección 6 de LGPL 2.1. Si se publica como material de reenlace, debe acompañarse de las fuentes correspondientes completas, instrucciones y permisos aplicables, accesibles a todos los destinatarios sin obstáculos adicionales; se debe verificar también el canal de distribución.

Fuentes externas y avisos: https://github.com/ItzwilianXD/NinBook-ThirdParty
LGPL 2.1: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.en.html

## English summary

This is a test copy of the compiled Windows x64 application binaries from package 2.0.0.0. Extract into a user-writable folder, close the Store application, back up documents and run NinBook.Escritorio/NinBook.Escritorio.exe. To test replacement, use a separate copy and trusted, ABI-compatible rebuilt libraries. Managed libraries are next to the executable; native x64 VLC is under libvlc/win-x64. Do not disable security protections or alter WindowsApps. Test loading modified libraries and relevant functions. This copy may share user settings with the installed application. Windows runtime testing, full corresponding source coverage and legal validation are pending.
