---
title: Inicio rápido de la app
description: Instala la app SenseCraft Seeedash, inicia sesión, añade tu primer dispositivo por BLE y despliega tu primer contenido.
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

La app SenseCraft Seeedash (v1.4.0) te permite gestionar dispositivos ePaper compatibles desde tu teléfono. Esta guía cubre el flujo de primer uso: instalar la app, iniciar sesión, añadir un dispositivo por Bluetooth Low Energy (BLE), conectarlo al Wi-Fi y desplegar tu primer contenido.

:::note
La app es compatible con **reTerminal E1001**, **reTerminal E1002**, **reTerminal E1003**, **reTerminal E1004** y **reTerminal Sticky**. El dispositivo debe ejecutar el firmware **v2.0.0 o posterior**.
:::

<a id="download-and-install"></a>

## Descarga e instalación de la app

Descarga la app SenseCraft Seeedash desde la [página de la app SenseCraft](https://sensecraft.seeed.cc/hmi/tools/app), o busca **Seeedash** en la App Store (iOS) o en Google Play (Android).

Después de la instalación, abre la app y continúa con el inicio de sesión.

<a id="sign-in"></a>

## Inicia sesión en tu cuenta

La app usa el sistema de cuentas unificado de SenseCraft. En la pantalla de bienvenida, puedes:

- Continuar con **Google**, **Apple** o **GitHub**.
- Tocar **Sign In** para iniciar sesión con una cuenta de correo electrónico existente.
- Tocar **Sign Up** para crear una cuenta nueva.

Lee y acepta el **User Agreement** y la **Privacy Policy** antes de continuar.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_1.png" alt="Pantalla de inicio de sesión en la app SenseCraft Seeedash" />

Después de iniciar sesión, la app abre la página **Devices**.

<a id="add-your-first-device"></a>

## Añade tu primer dispositivo

Antes de empezar, asegúrate de que:

- El Bluetooth está activado en tu teléfono y la app tiene permiso de Bluetooth.
- El dispositivo está encendido y cerca.
- El dispositivo ejecuta el firmware v2.0.0 o posterior.

Las capturas de pantalla siguientes usan el **reTerminal Sticky** como ejemplo.

1. En la página **Devices**, toca **Connect Device** y luego elige **Scan device**. Si aún no se ha añadido ningún dispositivo, la página muestra **No Devices Connected**.

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_2.png" alt="Pantalla No Devices Connected con el botón Connect Device" />

2. La app comienza a **Searching for devices...**. Selecciona tu dispositivo de la lista. Cada entrada muestra el nombre del dispositivo y su SN.

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_3.png" alt="Buscando dispositivos cercanos en la app" />

3. La app muestra **Connecting to device...** y te pide que compruebes la pantalla del dispositivo.

4. Cuando aparezca **Connected Successfully**, elige **Connect Wi-Fi Network** para configurar el Wi-Fi ahora, o **Skip Wi-Fi setup** para hacerlo más tarde.

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_5.png" alt="Pantalla Connected Successfully con las opciones de configuración de Wi-Fi" />

5. Selecciona tu red **2.4 GHz Wi-Fi** de la lista, introduce la contraseña y toca **Connect**.

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_4.png" alt="Diálogo para unirse a la red Wi-Fi en la app" />

6. Una vez que el dispositivo se conecta, aparece en la página **Devices** y abre su panel.

:::tip
Si eliges **Skip Wi-Fi setup**, el dispositivo permanece conectado por Bluetooth. Algunas funciones en la nube, como el contenido remoto y las actualizaciones de firmware, solo funcionan después de que el dispositivo se conecta al Wi-Fi.
:::

### Vuelve a abrir la ventana de aprovisionamiento BLE

Para volver a abrir la ventana de aprovisionamiento BLE en el dispositivo, actívalo y mantén pulsadas **ambas teclas de página, arriba y abajo, al mismo tiempo**. Luego abre **Device Settings > Wi-Fi Settings** en la app.

<a id="deploy-your-first-content"></a>

## Despliega tu primer contenido

Con el dispositivo conectado, añade una foto o un diseño a su lista de reproducción y despliégalo. Añadir contenido a la lista de reproducción no cambia el dispositivo hasta que lo apliques.

Consulta [Fotos y diseños](/es/guides/app/photos_designs/) para saber cómo añadir contenido, y [Inicio del dispositivo y lista de reproducción](/es/guides/app/device_home/) para saber cómo aplicarlo al dispositivo.

<a id="app-update-notifications"></a>

## Notificaciones de actualización de la app

Cuando haya disponible una nueva versión de la app, esta te pedirá que la actualices. Sigue el aviso para abrir la App Store o Google Play e instalar la actualización.

<a id="whats-next"></a>

## Qué sigue

- [Lista de dispositivos y compatibilidad](/es/guides/app/device_list/)
- [Inicio del dispositivo y lista de reproducción](/es/guides/app/device_home/)
- [Fotos y diseños](/es/guides/app/photos_designs/)
- [Ajustes del dispositivo y Wi-Fi](/es/guides/app/device_settings/)
- [Compartir dispositivos](/es/guides/app/device_share/)