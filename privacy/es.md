---
layout: default
title: Política de privacidad de SmartPhoto
lang: es
---

{% include langs.html kind="privacy" %}

# Política de privacidad de SmartPhoto

Fecha de entrada en vigor: 13 de diciembre de 2026

SmartPhoto es una aplicación para organizar, ver y editar fotos en Windows. Esta política explica cómo trata SmartPhoto sus datos. En caso de discrepancia entre las versiones en distintos idiomas, prevalecerá la versión en chino simplificado.

## Resumen

- Las fotos, las caras, los lugares y los resultados del reconocimiento se guardan únicamente en su PC y no se suben a ningún sitio.
- No hay cuentas, no se recopilan estadísticas de uso y no hay publicidad.
- SmartPhoto solo se conecta a la red en los casos indicados más abajo en «Funciones que usan Internet», y en ninguno de ellos se envían sus fotos.

## Datos guardados en su PC

SmartPhoto guarda en su PC los siguientes datos para organizar y buscar las fotos:

- El índice de fotos: ubicación de los archivos, fecha de captura, lugar, dimensiones, etc., así como las miniaturas.
- Los resultados del reconocimiento: el texto de las fotos, los resultados del análisis de contenido, la agrupación de caras y mascotas, y los nombres que usted haya asignado.
- Sus acciones: favoritos, álbumes, historial de ediciones, configuración, etc.

Estos datos se guardan en la carpeta de datos de SmartPhoto (que puede abrir desde «Configuración › Diagnóstico»); no se escriben en los archivos de las fotos ni se incluyen al exportar o compartir fotos. En la versión instalada desde Microsoft Store, Windows elimina esta carpeta al desinstalar la aplicación.

Los archivos de las fotos permanecen en las carpetas que usted elija. SmartPhoto solo modifica los archivos de las fotos cuando usted realiza operaciones como editar, eliminar o mover; las fotos eliminadas se trasladan primero a «Eliminados recientemente».

**Reconocimiento facial**: se realiza en su PC y puede desactivarse en «Configuración › Personas y mascotas». Al desactivarlo se eliminan todos los datos de caras y mascotas, así como los nombres que haya asignado. Las fotos del álbum privado no se someten a reconocimiento.

**Álbum privado**: las fotos se cifran y se guardan en la carpeta que usted elija (de forma predeterminada, «Documentos\SmartPhoto Private»). SmartPhoto no guarda su contraseña; si olvida la contraseña y no dispone de la clave de recuperación, nadie podrá abrirlas.

**Copia de seguridad**: solo se escribe en la carpeta que usted mismo elija.

## Funciones que usan Internet

SmartPhoto se conecta a la red en los siguientes casos. Fuera de ellos, la organización, el reconocimiento y la edición se realizan íntegramente en su PC y no requieren conexión a la red.

| Función | Servicio al que se conecta | Contenido enviado |
| --- | --- | --- |
| Descarga de modelos de IA (Búsqueda por contenido, Búsqueda visual, Retoque, Recortar el sujeto, Colorear automáticamente; cuando usted activa la función o la usa por primera vez) | Hugging Face (huggingface.co) | Una solicitud normal de descarga de archivos. No se envían fotos. |
| Mapa en línea (se le pregunta la primera vez que abre el mapa; puede desactivarse en la configuración) | OpenFreeMap (tiles.openfreemap.org) | La zona del mapa que está viendo. No se envían fotos ni la ubicación de las fotos. |
| Recibir con LocalSend (desactivado de forma predeterminada) | Dispositivos de la misma red local | Solo se reciben dentro de la red local los archivos enviados por otros dispositivos, sin pasar por Internet. |
| Música de Spotify (solo cuando usted introduce su propio Client ID e inicia sesión) | Spotify (accounts.spotify.com, api.spotify.com) | La información de inicio de sesión la procesa la página web de Spotify; SmartPhoto lee las canciones de las listas de reproducción que usted indique. Las credenciales de inicio de sesión se guardan en el Administrador de credenciales de Windows. |
| Apertura de páginas web (por ejemplo, «Ver en Wikipedia» en la Búsqueda visual o las páginas de extensiones de Microsoft Store) | El sitio web que abre su navegador | Las abre su navegador; se aplica la política de privacidad del propio sitio web. |

Al conectarse a los servicios anteriores, estos ven su dirección IP y otra información, como en cualquier solicitud de red normal, y se aplica la política de privacidad de cada servicio.

## Lo que no hacemos

- No subimos fotos, datos faciales ni información de ubicación.
- No recopilamos estadísticas de uso ni informes de errores. El archivo crash.log que se genera cuando se produce un error se guarda únicamente en su PC; solo lo veremos si usted mismo nos lo envía.
- No mostramos publicidad ni compartimos o vendemos datos a terceros.

## Microsoft Store

Cuando instala y actualiza la aplicación a través de Microsoft Store, Microsoft trata los datos relacionados (por ejemplo, el historial de descargas y compras) conforme a su propia declaración de privacidad. SmartPhoto no puede acceder a esos datos.

## Menores

SmartPhoto no recopila información personal de nadie, incluidos los menores.

## Cambios en esta política

Cuando esta política cambie, actualizaremos esta página y modificaremos la fecha de entrada en vigor.

## Contacto

Si tiene alguna pregunta, envíe un correo electrónico a {{ site.support_email }}.
