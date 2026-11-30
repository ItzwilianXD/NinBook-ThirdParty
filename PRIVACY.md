# Política de privacidad de NinBook

**Aplicación:** NinBook 2.0.0 para Windows  
**Responsable:** Wilian Yuber Condori Ccama (ItzwilianXD), desarrollador independiente, Perú.  
**Contacto de privacidad y soporte:** [wilian.yuber@gmail.com](mailto:wilian.yuber@gmail.com)

## 1. Alcance

Esta política explica cómo NinBook trata la información necesaria para su funcionamiento. NinBook está diseñado para trabajar principalmente en el dispositivo del usuario. No requiere una cuenta propia de NinBook ni un servicio de almacenamiento en la nube operado por su desarrollador. La instalación mediante Microsoft Store y los servicios externos tienen sus propias condiciones y políticas.

## 2. Información que se utiliza en el dispositivo

| Información | Finalidad |
| --- | --- |
| Notas, documentos `.nin`, dibujos, tablas, código, imágenes y archivos multimedia que el usuario abre, importa o crea | Editar, visualizar, reproducir, guardar y exportar contenido. |
| Preferencias, rutas de archivos, archivos recientes, carpetas de música y datos de sesión | Recordar opciones y facilitar el uso de las funciones seleccionadas. |
| Copias de recuperación y respaldo, archivos temporales y capturas | Recuperar trabajo, generar vistas previas y realizar exportaciones. |
| Audio del micrófono y transcripciones | Ejecutar el dictado solicitado por el usuario. |
| Direcciones web, metadatos y datos del navegador integrado | Consultar enlaces, visualizar páginas y conservar los datos de navegación necesarios. |

NinBook no incorpora un servicio propio de sincronización remota de notas ni un sistema propio de publicidad personalizada o recopilación de telemetría para el desarrollador. Los contenidos se procesan y guardan principalmente de forma local. Si el usuario elige una carpeta sincronizada por otro servicio, comparte un archivo o instala una extensión externa, el tratamiento adicional dependerá de esa decisión y del proveedor correspondiente.

## 3. Micrófono y dictado

El dictado utiliza el micrófono cuando el usuario inicia la función. La transcripción se realiza en el dispositivo mediante Whisper; NinBook no envía las grabaciones ni las transcripciones a un servicio de reconocimiento de voz en la nube. La descarga de modelos de reconocimiento puede requerir Internet y es distinta del procesamiento del audio.

La aplicación utiliza archivos temporales de audio y permite conservar una grabación en una carpeta seleccionada o insertarla en un documento. Al descartar o finalizar las opciones de guardado, intenta eliminar el audio temporal pendiente. Una interrupción, error o restricción del sistema puede dejar archivos temporales. Los audios guardados expresamente y las transcripciones incorporadas a documentos permanecen hasta que el usuario los elimine. El acceso al micrófono puede limitarse en la configuración de privacidad de Windows, según los controles disponibles para aplicaciones de escritorio.

## 4. Internet y servicios externos

El funcionamiento local no implica que todas las funciones estén desconectadas de Internet. Las siguientes operaciones pueden generar comunicaciones con terceros:

- **Descarga de modelos de dictado:** se solicitan archivos a Hugging Face y sus servicios de descarga. Estos proveedores pueden recibir la dirección IP, los datos técnicos de la solicitud y los datos necesarios para entregar el archivo. [Política de Hugging Face](https://huggingface.co/privacy).
- **Enlaces y navegador integrado:** al consultar una URL, descargar metadatos o visualizar un sitio, el servidor de destino puede recibir la URL solicitada, la dirección IP, encabezados y demás datos propios de la navegación. Los sitios pueden usar cookies, almacenamiento local o solicitar permisos. WebView2 mantiene un perfil local y puede comunicarse con servicios de Microsoft conforme a su configuración. [Datos y privacidad de WebView2](https://learn.microsoft.com/es-es/microsoft-edge/webview2/concepts/data-privacy).
- **Multimedia:** al abrir contenido o ubicaciones de red, los servidores de origen pueden recibir los datos técnicos necesarios para entregar ese contenido.
- **Microsoft Store y Windows:** Microsoft gestiona la instalación, las actualizaciones, las cuentas de la tienda y sus propios diagnósticos conforme a su [declaración de privacidad](https://privacy.microsoft.com/es-es/privacystatement).
- **GitHub y enlaces externos:** al abrir las páginas de soporte, licencias o fuentes externas, el navegador conecta con los servicios correspondientes. [Declaración de privacidad de GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
- **Extensiones y programas externos:** si el usuario instala extensiones o utiliza aplicaciones externas para abrir documentos, sus permisos, conexiones y tratamiento de datos pueden ser diferentes.

NinBook no vende los datos personales del usuario ni utiliza sus notas o grabaciones para entrenar modelos propios. Los servicios independientes pueden tratar datos de acuerdo con sus políticas; sus servidores pueden estar ubicados fuera del Perú. El desarrollador de NinBook no controla el tratamiento independiente de esos servicios.

## 5. Contacto y soporte

Si el usuario escribe al correo de contacto, el desarrollador puede recibir su dirección de correo, mensaje y los archivos que decida enviar. Se utilizan para responder a la solicitud, prestar soporte, atender derechos de privacidad o cumplir obligaciones legales. No es necesario enviar documentos personales ni grabaciones completas para solicitar ayuda. Se recomienda compartir únicamente la información indispensable y ocultar los datos de terceros.

Los mensajes se conservan durante el tiempo necesario para gestionar la solicitud y las obligaciones legales aplicables; el servicio de correo puede conservar copias conforme a sus propias condiciones. No se destinan a publicidad ni se venden. Cuando corresponda, pueden comunicarse a autoridades competentes por obligación legal. El proveedor de correo puede procesar los datos en otros países.

## 6. Conservación, eliminación y seguridad

Los documentos guardados por el usuario permanecen en sus ubicaciones de almacenamiento hasta su eliminación. Los archivos recientes, configuraciones, respaldos, modelos descargados y perfiles de navegación pueden mantenerse localmente mientras sean necesarios para las funciones de la aplicación o hasta que se eliminen. El usuario puede administrar sus archivos y respaldos desde NinBook cuando esté disponible la opción correspondiente, o desde Windows. Los datos locales pueden encontrarse en el almacenamiento de usuario de NinBook, normalmente bajo `%LOCALAPPDATA%\NinBook` o en la ubicación equivalente administrada por Windows para aplicaciones empaquetadas. Debe hacerse una copia de seguridad antes de eliminar carpetas o desinstalar; la desinstalación no garantiza la eliminación de todos los documentos o copias guardadas fuera de la aplicación.

No se promete cifrado propio de extremo a extremo ni protección absoluta frente a pérdida, malware o acceso por otras personas con acceso al dispositivo. Se recomienda proteger la cuenta de Windows, mantener el sistema actualizado y realizar respaldos.

## 7. Derechos y control del usuario

El usuario puede decidir qué contenidos abre, guarda y comparte, dejar de utilizar el dictado o las funciones en línea, y gestionar los permisos disponibles en Windows. Puede solicitar información, acceso, rectificación, cancelación o supresión, oposición y revocación del consentimiento, así como otros derechos que le correspondan, respecto de los datos personales tratados por el desarrollador. Las solicitudes se pueden dirigir al correo de contacto indicado al inicio. Se solicitará únicamente la verificación de identidad que resulte necesaria y se responderá dentro de los plazos legales aplicables.

En Perú, puede acudir a la [Autoridad Nacional de Protección de Datos Personales](https://www.gob.pe/anpd). El tratamiento se rige, cuando corresponda, por la Ley N.º 29733, su [Reglamento aprobado por el Decreto Supremo N.º 016-2024-JUS](https://www.gob.pe/institucion/anpd/normas-legales/6554453-n-016-2024-jus) y demás disposiciones aplicables. No se limitan los derechos imperativos de otras jurisdicciones.

## 8. Menores y cambios de política

NinBook es una herramienta de uso general. Cuando la ley exija autorización de los padres o tutores para un menor, deberá obtenerse antes del tratamiento correspondiente. Se recomienda supervisar la navegación y el uso del micrófono por menores.

Las modificaciones de esta política se publicarán en este repositorio. Si se introducen nuevas finalidades o servicios que requieran información adicional o consentimiento, se atenderán esos requisitos antes de su aplicación. La versión vigente para NinBook 2.0.0 estará disponible en esta página y desde los accesos oficiales de la aplicación o su ficha en Microsoft Store.
