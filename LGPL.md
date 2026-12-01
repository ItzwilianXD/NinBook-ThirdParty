# LGPL — NinBook 2.0.0

![Version](https://img.shields.io/badge/NinBook-2.0.0-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4)
![License](https://img.shields.io/badge/Third--party-LGPL-green)

## 1. Alcance

NinBook es una aplicación propietaria que incorpora bibliotecas de terceros distribuidas bajo sus respectivas licencias de código abierto.

El código fuente propio de NinBook permanece protegido. Los componentes externos conservan sus derechos de autor, licencias y condiciones originales.

## 2. Componentes externos

| Componente | Versión |
|---|---|
| VideoLAN.LibVLC.Windows | 3.0.24 |
| LibVLCSharp | 3.10.2 |
| LibVLCSharp.Avalonia | 3.9.4 |
| TagLibSharp | 2.3.0 |

Las licencias específicas de cada componente y sus dependencias se conservan en los avisos correspondientes.

## 3. Código fuente y materiales externos

Los archivos de código fuente, dependencias, información de verificación y materiales de reenlace se recopilan en:

[Descargas de NinBook 2.0.0](https://github.com/ItzwilianXD/NinBook-ThirdParty/releases/tag/thirdparty-2.0.0)

### Repositorios oficiales

- [VLC](https://code.videolan.org/videolan/vlc)
- [LibVLCSharp](https://code.videolan.org/videolan/LibVLCSharp)
- [TagLibSharp](https://github.com/mono/taglib-sharp)
- [Dependencias de VideoLAN](https://download.videolan.org/contrib/)

### Información técnica

El inventario de binarios y los parámetros de compilación de VLC se documentan en:

- `licenses/2.0.0/VLC-binarios.csv`
- `licenses/2.0.0/VLC-configuracion.txt`

Los archivos de fuentes externas incluyen información de integridad mediante sumas criptográficas.

La correspondencia completa entre todas las fuentes nativas recopiladas y los binarios distribuidos permanece sujeta a verificación.

## 4. Derechos del usuario

NinBook respeta los derechos concedidos por LGPL y las demás licencias aplicables, incluyendo:

- Acceso al código fuente correspondiente.
- Modificación de las bibliotecas externas.
- Sustitución por versiones compatibles.
- Modificación para uso propio.
- Ingeniería inversa necesaria para depurar dichas modificaciones.

Ninguna condición del software propietario pretende restringir los derechos concedidos por las licencias aplicables.

## 5. Sustitución y reenlace de bibliotecas

La instalación distribuida mediante Microsoft Store utiliza un paquete MSIX protegido contra escritura.

Para facilitar la sustitución de bibliotecas fuera de esta instalación, se ha preparado una copia editable de los binarios compilados:

`NinBook-2.0.0-Relinking.zip`

Consulte su disponibilidad en la sección Releases.

### Procedimiento

1. Descargue el paquete de reenlace.
2. Descomprímalo en una carpeta editable.
3. Cierre NinBook antes de realizar cambios.
4. Conserve una copia de las bibliotecas originales.
5. Sustituya las bibliotecas por versiones compatibles.
6. Ejecute `NinBook.Escritorio.exe`.

### Bibliotecas principales

- `TagLibSharp.dll`
- `LibVLCSharp.dll`
- `LibVLCSharp.Avalonia.dll`
- `libvlc.dll`
- `libvlccore.dll`

Las bibliotecas nativas deben corresponder a la arquitectura del proceso y mantener compatibilidad con sus dependencias y módulos.

No es necesario modificar WindowsApps ni desactivar las protecciones de Windows.

Se ha comprobado técnicamente la carga de versiones alternativas de TagLibSharp, LibVLCSharp, libvlc y libvlccore en la copia de prueba x64.

La carga modificada de LibVLCSharp.Avalonia no fue comprobada.

## 6. Licencias

- [GNU Lesser General Public License 2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html)
- [Avisos y licencias de terceros](licenses/)

Este documento complementa las licencias originales y no sustituye sus condiciones.

## 7. Contacto

Para solicitudes de código fuente correspondiente, materiales de reenlace o consultas relacionadas con las licencias:

**Developer:** ItzwilianXD

**Email:** wilian.yuber@gmail.com

---

# English

## Third-party licensing

NinBook is proprietary software incorporating third-party open-source libraries.

All third-party components retain their original copyrights and applicable licenses.

NinBook respects the rights granted by LGPL, including modification for personal use and reverse engineering necessary to debug such modifications.

Source archives, native dependency sources and relinking materials are collected in the official release section:

[Third-party releases](https://github.com/ItzwilianXD/NinBook-ThirdParty/releases/tag/thirdparty-2.0.0)

A writable copy of the compiled application has been prepared to facilitate replacement of compatible libraries outside the protected MSIX installation.

Replacement tests have verified the loading of alternative TagLibSharp, LibVLCSharp, libvlc and libvlccore binaries on x64.

Full corresponding-source coverage and the sufficiency of the relinking distribution remain subject to verification.

NinBook's proprietary source code is not included.

---

Copyright © 2026 NinBook — ItzwilianXD.

All third-party rights remain with their respective owners.
