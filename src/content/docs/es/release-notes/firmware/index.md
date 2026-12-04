---
title: Notas de versión del firmware
description: Historial de versiones de firmware y notas de versión de los dispositivos SenseCraft Seeedash.
last_update:
  date: 12/04/2026
lastUpdated: 2026-12-04
---

<a id="latest-update"></a>

## Última actualización

### Notas de versión del firmware reTerminal E1001-E1004 v2.0.1
Fecha de lanzamiento: 2026.11.19

Esta versión incluye todos los cambios del firmware v2.0 inicial, además de las correcciones que se indican al final de esta página.

#### Aspectos destacados
- Integra la serie reTerminal E1001-E1004 en la app SenseCraft Seeedash: aprovisionamiento por BLE, vinculación del dispositivo sin código de emparejamiento, despliegue de fotos y diseños, estado del dispositivo, ajustes y actualizaciones de firmware.
- Añade actualizaciones OTA desde la plataforma Web y la app, con confirmación, progreso y reintento.
- Amplía el almacenamiento de imágenes y mejora la fiabilidad de descarga de la lista de reproducción, incluida la rotación con caché sin conexión.
- Añade gestión de batería baja, avisos de error de red, respuesta del zumbador y de las teclas, y protocolo de nube 1.0.
- Mantiene el flujo existente de aprovisionamiento por AP en la Web y el código de emparejamiento.

#### Compatibilidad con la app y el dispositivo
- La serie E100x se posiciona en la app como un dispositivo de visualización de contenido, con **Fotos** y **Diseños** como los dos tipos de contenido.
- La primera fase de integración con la app cubre **reTerminal E1002** y **reTerminal E1004**. Los usuarios pueden añadir un dispositivo, configurar el Wi-Fi, consultar el estado, desplegar fotos y diseños, cambiar ajustes básicos y actualizar el firmware desde la app.
- La vinculación de dispositivos y la creación de contenido desde la Web siguen disponibles para todos los modelos compatibles.

#### Estado del dispositivo

| Modo | Estado | Significado |
| --- | --- | --- |
| Bajo consumo | Online | Conectado a la red y a la nube |
| Bajo consumo | Sleep | En reposo según la política de bajo consumo; sincroniza tareas pendientes al despertar |
| Bajo consumo | Offline | Vinculado, pero la red no está disponible o el latido agotó el tiempo de espera; se conserva el contenido local |
| Siempre activo | Online | Conectado a la red y a la nube |
| Siempre activo | Offline | Vinculado, pero la red no está disponible o el latido agotó el tiempo de espera; se conserva el contenido local |

#### Teclas y respuesta
- **Teclas de página arriba/abajo**: una pulsación corta despierta el dispositivo y cambia de página localmente sin conectarse a la nube. Mantén pulsadas ambas teclas para volver al aprovisionamiento.
- **Tecla de actualización**: descarga y aplica las actualizaciones de contenido. Si se ha desplegado una lista nueva, el dispositivo descarga y valida la primera imagen, cambia a la nueva lista y sigue descargando el resto en segundo plano.
- Las páginas que aún se están descargando muestran **Downloading**. Las páginas fallidas muestran un mensaje de error y pueden reintentarse volviendo a desplegar o descargar. Cada imagen se intenta hasta tres veces.
- Si falla la primera imagen de una lista nueva, se mantiene la lista actual. Las imágenes antiguas permanecen en el dispositivo hasta que termine la nueva descarga, pero dejan de usarse en la rotación.
- El zumbador suena una vez al encender y al pulsar teclas, y dos veces al completar el aprovisionamiento, una actualización de imagen o una actualización de la lista de reproducción.
- Si la red no está disponible, aparece un icono de Wi-Fi desconectado en la esquina superior derecha.

#### Aprovisionamiento
- **Web**: el dispositivo crea un punto de acceso. El usuario se conecta, selecciona una red de 2.4 GHz, introduce la contraseña y vincula el dispositivo con el código de emparejamiento de un solo uso que aparece en pantalla.
- **App**: la app escanea redes de 2.4 GHz cercanas por BLE, envía las credenciales Wi-Fi al dispositivo y este completa su primer latido con la nube. Las credenciales anteriores se conservan hasta que se verifica la nueva red.
- Para volver a aprovisionar, hay que despertar el dispositivo y mantener pulsadas ambas teclas de página. Después, el dispositivo vuelve a su lista de reproducción anterior.

#### OTA y gestión del dispositivo
- La pantalla de OTA muestra el estado del Wi-Fi y el nivel de batería. La tecla de actualización confirma la actualización y las teclas de página la posponen.
- La app también puede encolar una actualización OTA; el dispositivo entra en el flujo de OTA al despertar.
- Tras la actualización, el dispositivo se reinicia y reanuda su lista de reproducción anterior.
- Al desvincular un dispositivo desde la app, se borra el contenido local y el dispositivo vuelve al flujo de aprovisionamiento inicial.

#### Contenido y lista de reproducción
- Solo el contenido desplegado aparece en el dispositivo. Guardar un diseño no cambia lo que se muestra.
- El contenido estático usa MQTT para comprobar si hay actualizaciones de la lista sin descargar un manifiesto, lo que reduce el consumo. El contenido dinámico solicita datos actualizados a la nube y también puede recibir contenido enviado desde ella.
- La actualización diaria de las 4:30 a. m. se ejecuta localmente y no se conecta a la red.

#### Almacenamiento y plataforma
- Se ajustó el diseño de particiones: cada una de las dos particiones de aplicación OTA pasó de 12 MiB a 7.5 MiB, y la partición de almacenamiento de imágenes LittleFS creció de 6 MiB a 16 MiB.
- El protocolo de nube se actualizó a 1.0, con mejoras en el reporte del estado del dispositivo.
- Un comando del dispositivo permite activar o desactivar el almacenamiento de logs locales en la tarjeta MicroSD para depuración.

#### Otras mejoras
- Se añadieron consultas de información del dispositivo y configuración de parámetros por BLE.
- Se actualizaron la guía de aprovisionamiento y las pantallas de estado de descarga de E1001-E1004.
- Se añadió una pantalla de bienvenida al vincular el dispositivo correctamente.
- Se mejoraron la detección de batería baja, el comportamiento de descarga de imágenes y la estabilidad de acceso a la MicroSD.

#### Correcciones de v2.0.1
- Se corrigió un problema por el que destruir una instancia de cliente Wi-Fi de Arduino podía cerrar el descriptor de archivo 0 y provocar saltos de imagen.
- Mantener pulsada la tecla de actualización durante 3 segundos ahora deja la pantalla en blanco, también en modo de aprovisionamiento.
- El dispositivo ya no rota contenido después de entrar en modo de batería baja.

¡Gracias por compartir tus comentarios! Si experimentas algún problema, avísanos en nuestro [canal de Discord](https://discord.com/invite/Jj2CBXCjtf).

<a id="version-history"></a>

## Historial de versiones

### Firmware de fábrica reTerminal E1001-E1004 v1.2.2
Fecha de lanzamiento: 2026.09.10

Esta actualización de firmware se centra en actualizaciones de pantalla más fiables, programas de actualización consistentes y una reducción del consumo de batería causado por problemas de actualización.

#### Corrección de errores
- Se resolvieron los bloqueos ocasionales de pantalla durante la actualización y el consumo de batería relacionado.
- Los programas de actualización automática ahora se mantienen en hora después del mantenimiento diario de la pantalla a las 4:30 a. m.
- Se corrigió el problema por el que el contenido guardado no se actualizaba tras el despertar aunque el Wi-Fi estuviera conectado.

¡Gracias por compartir tus comentarios! Si experimentas algún problema, avísanos en nuestro [canal de Discord](https://discord.com/invite/Jj2CBXCjtf).