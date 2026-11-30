# NinBook — Fuentes de terceros / Third-party sources

Este repositorio está destinado a conservar y facilitar el acceso a las fuentes de componentes externos utilizados por NinBook. No contiene el código propio de NinBook.

This repository is intended to provide access to source archives of third-party components used by NinBook. It does not contain NinBook's proprietary source code.

## Archivos / Archives

Los archivos originales se publican sin modificaciones en [Releases](../../releases). / Original source archives are provided without modification under [Releases](../../releases).

| Componente | Versión del paquete | Archivo | Licencia declarada |
|---|---|---|---|
| VLC / VideoLAN.LibVLC.Windows | 3.0.24 | `vlc-3.0.24.tar.xz` | LGPL-2.1-or-later para libVLC; GPL y otras licencias según el componente |
| LibVLCSharp | 3.10.2 | `libvlcsharp-3082c09ca955131c705fc4767fde03e9c4a14999.zip` | LGPL-2.1-or-later |
| LibVLCSharp.Avalonia | 3.9.4 | `libvlcsharp-f08446b3fda43c7801b156a581fac8962bbf5466.zip` | LGPL-2.1-or-later |
| TagLibSharp | 2.3.0 | `TagLibSharp-2.3.0.zip` | LGPL-2.1-only (según metadatos del paquete) |

## Origen / Upstream

- [VLC 3.0.24](https://download.videolan.org/videolan/vlc/3.0.24/)
- [LibVLCSharp — revisión 3082c09](https://github.com/videolan/libvlcsharp/tree/3082c09ca955131c705fc4767fde03e9c4a14999)
- [LibVLCSharp.Avalonia — revisión f08446b](https://github.com/videolan/libvlcsharp/tree/f08446b3fda43c7801b156a581fac8962bbf5466)
- [TagLibSharp — etiqueta TaglibSharp-2.3.0.0](https://github.com/mono/taglib-sharp/tree/TaglibSharp-2.3.0.0)

Cada componente conserva sus derechos de autor y licencias originales. Las copias de las licencias principales se encuentran en `licenses/`; los archivos de fuentes conservan sus propios avisos. Los scripts e instrucciones de compilación originales permanecen en los archivos de fuentes. Ninguna licencia única sustituye los términos de cada componente.

Each component retains its original copyright and license terms. Main license copies are in `licenses/`; source archives retain their own notices and upstream build instructions. No repository-wide license supersedes individual component terms.

## Integridad / Integrity

`SHA256SUMS.txt` contiene las sumas calculadas de los archivos. El SHA-256 de VLC se contrastó con VideoLAN. Las demás sumas identifican las copias inspeccionadas y no constituyen firmas oficiales.

## Alcance / Scope

Revisión inicial basada en el MSIX de NinBook 1.9.0.0 (x64), no en un instalador definitivo 2.0.0.0. Las revisiones de las dos DLL LibVLCSharp coinciden con los identificadores de compilación del MSIX; TagLibSharp coincide en versión. Falta confirmar la correspondencia completa de las fuentes de TagLibSharp, las opciones de compilación de VLC y las fuentes de las dependencias nativas y plugins redistribuidos. Esta recopilación no certifica por sí sola el cumplimiento de GPL/LGPL. Se deben atender también las condiciones de entrega de fuentes y sustitución o reenlace aplicables.

Initial review based on NinBook 1.9.0.0 x64 MSIX. Both LibVLCSharp assembly revision identifiers match; TagLibSharp version matches. Full corresponding source coverage, VLC build configuration and redistributed native dependencies remain to be verified. This collection alone is not a certification of GPL/LGPL compliance.
