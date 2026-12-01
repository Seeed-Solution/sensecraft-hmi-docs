---
title: Lista de dispositivos y compatibilidad
description: Comprende la lista de dispositivos en la app SenseCraft Seeedash, los modelos compatibles y los requisitos de compatibilidad.
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

La página **Devices** es la pantalla de inicio de la app. Muestra todos los dispositivos de tu cuenta de SenseCraft y es el punto de partida para añadir, abrir y gestionar dispositivos.

<a id="device-list"></a>

## Lista de dispositivos

Cuando aún no se ha añadido ningún dispositivo, la página muestra **No Devices Connected** con un botón **Connect Device**. Una tarjeta **Documentation** enlaza al Manual de usuario y a las Preguntas frecuentes.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_device_list_1.png" alt="Lista de dispositivos vacía con el botón Connect Device" />

Para cada dispositivo conectado, la lista muestra:

- Nombre del dispositivo
- Estado de conexión, como **Online**
- Nivel de batería

Toca un dispositivo para abrir su panel. Desde allí puedes gestionar su lista de reproducción, fotos, diseños y ajustes.

<a id="compatibility-requirements"></a>

## Requisitos de compatibilidad

La app (v1.4.0) es compatible con:

- **reTerminal E1001**
- **reTerminal E1002**
- **reTerminal E1003**
- **reTerminal E1004**
- **reTerminal Sticky**

Otros modelos compatibles aún se pueden gestionar desde la [plataforma Web de SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi). La app no los admite en esta versión.

<a id="minimum-firmware-version"></a>

## Versión mínima de firmware

Los dispositivos deben ejecutar el firmware **v2.0.0 o posterior**.

Si un dispositivo ejecuta una versión de firmware anterior, actualízalo desde la plataforma Web de SenseCraft Seeedash mediante una conexión por cable. Después de la actualización, el dispositivo puede usar toda la experiencia de la app.

<a id="troubleshooting"></a>

## Solución de problemas

- **El Bluetooth está desactivado** — activa el Bluetooth y concede permiso a la app.
- **No se encuentra el dispositivo** — asegúrate de que el dispositivo esté encendido y cerca. Si estás reconectándote, activa el dispositivo y mantén pulsadas ambas teclas de página, arriba y abajo, al mismo tiempo para abrir la ventana BLE.
- **El firmware es demasiado antiguo** — actualiza el dispositivo a la v2.0.0 o posterior a través de la plataforma Web.
- **El dispositivo pertenece a otra cuenta** — inicia sesión con la cuenta correcta, o desvincula el dispositivo antes de volver a añadirlo.

<a id="whats-next"></a>

## Qué sigue

- [Inicio rápido de la app](/es/guides/app/getting_started/)
- [Inicio del dispositivo y lista de reproducción](/es/guides/app/device_home/)
- [Ajustes del dispositivo y Wi-Fi](/es/guides/app/device_settings/)