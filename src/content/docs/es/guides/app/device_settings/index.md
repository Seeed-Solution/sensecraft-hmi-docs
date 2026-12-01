---
title: Ajustes del dispositivo y Wi-Fi
description: Configura un dispositivo SenseCraft Seeedash desde la app, incluyendo Wi-Fi, ahorro de energía, actualizaciones de firmware y eliminación del dispositivo.
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

Ajustes del dispositivo te permite consultar la información del dispositivo, cambiar el nombre del dispositivo, compartir el dispositivo, configurar el comportamiento de energía y actualización, cambiar de Wi-Fi, actualizar el firmware y eliminar el dispositivo de tu cuenta.

Abre Ajustes del dispositivo desde el panel del dispositivo.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_1.png" alt="Pantalla de ajustes del dispositivo en la app" />

<a id="device-information"></a>

## Información del dispositivo

La página de ajustes muestra:

- **Device Name**
- **SN**
- **MAC Address**
- **Device Status**
- **Model**
- **Firmware Version**

<a id="rename-your-device"></a>

## Renombra tu dispositivo

Toca **Device Name**, introduce un nombre nuevo y guárdalo. El nombre nuevo aparece en la lista de dispositivos y en el panel del dispositivo.

<a id="device-sharing"></a>

## Compartir dispositivo

Toca **Device Sharing** para invitar a otro usuario a acceder a este dispositivo con un código de uso compartido de 6 dígitos. Consulta [Compartir dispositivos](/es/guides/app/device_share/) para ver el flujo completo.

<a id="buzzer-and-battery-saver"></a>

## Silenciar zumbador y ahorro de batería

- **Buzzer Mute** — desactiva el zumbador del dispositivo. Esta opción solo aparece en los modelos que tienen zumbador.
- **Battery Saver** — reduce el consumo de energía. Cuando está activado, el dispositivo puede actualizarse con menos frecuencia.

<a id="refresh-interval"></a>

## Intervalo de actualización

La opción **Refresh Interval** se muestra en reTerminal E1001–E1004, y también cuando **Battery Saver** está activado. Tócala para elegir con qué frecuencia actualiza el dispositivo su contenido:

- **5m**
- **30min**
- **1h**
- **1day**

Un intervalo más corto mantiene el contenido más al día, pero consume más energía.

<a id="wi-fi-settings"></a>

## Ajustes de Wi-Fi

La fila **Wi-Fi** muestra la red a la que el dispositivo está conectado actualmente. Tócala para abrir los ajustes de Wi-Fi, que enumeran **Current Networks** y **Other Networks**.

Para cambiar el dispositivo a otra red:

1. En la app, abre **Device Settings > Wi-Fi**.
2. Activa el dispositivo y mantén pulsadas **ambas teclas de página, arriba y abajo, al mismo tiempo** para abrir la ventana BLE.
3. Selecciona la nueva red en **Other Networks**, introduce la contraseña y confirma.
4. Espera a que aparezca **Successfully connected!**.

:::note
El dispositivo debe estar dentro del alcance del Bluetooth durante el aprovisionamiento. Si la contraseña es incorrecta o la red no está disponible, el dispositivo permanece en su red actual.
:::

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_2.png" alt="Pantalla de ajustes de Wi-Fi que enumera las redes actuales y otras redes" />

<a id="firmware-update-ota"></a>

## Actualización de firmware (OTA)

La fila **Firmware Version** muestra el firmware instalado actualmente en el dispositivo.

Cuando hay disponible una nueva versión de firmware, la app muestra un aviso de actualización con el número de la nueva versión. Toca **Update Now** para abrir la página **Firmware Update**, o **Later** para posponerla.

La página Firmware Update muestra:

- La nueva versión de firmware
- Las **New Features** incluidas en la actualización
- Los resultados de **System Check**, incluido el nivel de batería (debe ser superior al 30 %) y el estado de conexión del dispositivo

Toca **Download Update Now** para iniciar la actualización. Mantén el dispositivo cerca y conectado por Bluetooth mientras se descarga la actualización. La página muestra el progreso de la descarga y un tiempo restante estimado.

Cuando finaliza la actualización, la app muestra **Update Successful**. Toca **Back to Device** para volver al panel del dispositivo. Si la actualización falla, toca **Retry** o **Dismiss**.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_3.png" alt="Pantalla Firmware Update con nuevas funciones y comprobación del sistema" />

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_4.png" alt="Progreso de descarga del firmware en la app" />

<a id="delete-device"></a>

## Eliminar dispositivo

Toca **Delete Device** en la parte inferior de la página de ajustes. La app te pide confirmación antes de eliminar el dispositivo.

Tras la confirmación, el dispositivo se elimina de tu cuenta y desaparece de la página **Devices**. Puedes volver a añadirlo más tarde.

<a id="whats-next"></a>

## Qué sigue

- [Compartir dispositivos](/es/guides/app/device_share/)
- [Fotos y diseños](/es/guides/app/photos_designs/)
- [Descripción general de la guía de la app](/es/guides/app/)