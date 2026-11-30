# Bibliotecas LGPL — NinBook 2.0.0

## Derechos y fuentes

Los componentes LGPL conservan sus licencias. NinBook permite la modificación para uso propio y la ingeniería inversa necesaria para depurar dichas modificaciones, conforme a la licencia aplicable. Estas condiciones prevalecen sobre cualquier restricción incompatible de los términos de uso. El código fuente propio de NinBook permanece propietario.

- [LGPL 2.1 (texto original)](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html)
- [Licencias y avisos de terceros](licenses/2.0.0/THIRD-PARTY-NOTICES.txt)
- [Fuentes externas disponibles](https://github.com/ItzwilianXD/NinBook-ThirdParty/releases/tag/thirdparty-2.0.0): VLC 3.0.24, LibVLCSharp 3.10.2, LibVLCSharp.Avalonia 3.9.4 y TagLibSharp 2.3.0.

Para solicitar materiales de código correspondiente o de reenlace, contactar a [wilian.yuber@gmail.com](mailto:wilian.yuber@gmail.com). Las obligaciones de entrega se rigen por la licencia aplicable. La cobertura completa de las fuentes nativas de VLC y sus dependencias, incluidos los parches y scripts de compilación correspondientes, sigue pendiente de verificación. Véase [inventario](licenses/2.0.0/VLC-binarios.csv), [configuración](licenses/2.0.0/VLC-configuracion.txt) y [recetas de fuentes](licenses/2.0.0/VLC-recetas-fuentes.txt). Este documento no constituye una oferta escrita de materiales todavía no reunidos.

## Sustitución de bibliotecas

MSIX protege sus archivos instalados. La alternativa en evaluación utiliza los mismos binarios compilados de NinBook 2.0.0 x64 en una carpeta modificable fuera de Microsoft Store. El ejecutable de esta copia funciona según la prueba del desarrollador, pero la sustitución efectiva por bibliotecas modificadas aún no se ha validado y esta copia todavía no se ofrece públicamente como material de reenlace.

Cuando se disponga de esa copia:

1. Cerrar NinBook, respaldar los documentos y extraer los archivos en una carpeta del usuario. La copia puede compartir preferencias con la instalación habitual.
2. Hacer otra copia de respaldo de la carpeta y sustituir exclusivamente las bibliotecas LGPL por compilaciones compatibles y de confianza (misma API/ABI y arquitectura). `TagLibSharp.dll`, `LibVLCSharp.dll` y `LibVLCSharp.Avalonia.dll` están junto a `NinBook.Escritorio.exe`; el motor nativo x64 está en `libvlc/win-x64/` (`libvlc.dll`, `libvlccore.dll` y `plugins/`). Mantener la compatibilidad del conjunto nativo.
3. Ejecutar `NinBook.Escritorio.exe`, verificar que carga la biblioteca modificada y comprobar las funciones correspondientes. Si falla, restaurar el respaldo. No alterar WindowsApps ni desactivar las protecciones de Windows.

La vía de reenlace y la entrega de materiales deben validarse conforme a las secciones 4 y 6 de LGPL 2.1 y las condiciones aplicables de distribución. El funcionamiento del ejecutable sin modificaciones no demuestra por sí solo ese cumplimiento.

## English

LGPL components retain their original licenses, including applicable rights to modify for personal use and reverse engineer for debugging such modifications. Source archives are linked above. The MSIX installation is read-only; a writable copy of the compiled x64 application has been run successfully, but modified-library replacement, public availability of relinking materials and full corresponding native source coverage have not yet been validated. To test replacement once such materials are available, use a separate backed-up user-writable folder, trusted compatible libraries in the paths specified above, and verify actual loading and relevant functions. Do not alter WindowsApps or disable security protections. Contact the developer for corresponding materials. The applicable licenses prevail.
