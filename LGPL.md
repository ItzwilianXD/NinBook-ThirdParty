# LGPL — NinBook 2.0.0

## Derechos y alcance

Los componentes sujetos a LGPL conservan sus licencias. NinBook no restringe los derechos de modificación para uso propio ni la ingeniería inversa necesaria para depurar tales modificaciones, en los términos de la licencia aplicable. El código fuente propio de NinBook permanece propietario. El cumplimiento de LGPL 2.1 requiere atender, entre otras, las condiciones de las secciones 4 y 6, incluidos los materiales de enlace o un mecanismo adecuado de biblioteca compartida, según proceda.

## Fuentes externas

Los archivos de VLC 3.0.24, LibVLCSharp 3.10.2, LibVLCSharp.Avalonia 3.9.4 y TagLibSharp 2.3.0 se recopilan en [Releases](https://github.com/ItzwilianXD/NinBook-ThirdParty/releases/tag/thirdparty-2.0.0). Las fuentes y avisos corresponden a los componentes identificados, con verificación de cobertura completa todavía pendiente. El archivo de VLC contiene recetas y parches de contrib, pero no necesariamente todos los tarballs de las dependencias efectivamente compiladas. No se presenta como fuente correspondiente completa de todos los binarios hasta verificar esa correspondencia. El inventario y configuración extraídos del paquete se encuentran en `licenses/2.0.0/VLC-binarios.csv` y `licenses/2.0.0/VLC-configuracion.txt`.

Fuentes de referencia del proveedor: https://www.videolan.org/vlc/download-sources.html y https://get.videolan.org/contrib/. Deben identificarse y conservarse los archivos exactos aplicables, incluidos parches y scripts de compilación. No se sustituyen por enlaces genéricos ni por versiones actuales diferentes.

## Sustitución / reenlace

La instalación MSIX está protegida contra escritura. Se está probando una copia de los mismos binarios compilados en una carpeta modificable, para permitir sustituir bibliotecas compatibles fuera de MSIX. Su funcionamiento con bibliotecas modificadas aún no está validado. Hasta entonces no se declara que esta vía satisfaga plenamente LGPL. No se requiere desactivar las protecciones de Windows. Las instrucciones de prueba están disponibles en `PRUEBA-LGPL.md`.

Para solicitudes de materiales correspondientes y consultas: véase el contacto en [Términos de uso](TERMS.md). Las fuentes y materiales que deban entregarse deberán estar disponibles conforme a las licencias aplicables. Este documento no sustituye las licencias ni constituye una oferta escrita de entrega de materiales que aún no se han reunido.

## English summary

NinBook respects the applicable LGPL rights to modify for personal use and reverse engineer for debugging those modifications. The Store installation is read-only. A writable copy of the compiled binaries is being tested as a potential relinking route. The source archive collection is available in Releases; full corresponding source coverage, native dependency sources and actual replacement tests remain to be validated. This is not a certification of compliance or a written offer for unavailable materials.
