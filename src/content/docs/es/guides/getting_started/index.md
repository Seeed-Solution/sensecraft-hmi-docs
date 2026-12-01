---
title: Primeros pasos
description: Una guía práctica para emparejar tu primer dispositivo, actualizar el firmware, comprobar el estado del dispositivo y desplegar tu primer contenido en SenseCraft Seeedash.
last_update:
  date: 11/13/2026
  author: meilily
---

<a id="overview"></a>

Esta guía te lleva por el flujo principal de primer uso en [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi), incluyendo cómo conectar un dispositivo compatible, emparejarlo con tu cuenta, actualizar el firmware, comprobar el estado del dispositivo y desplegar tu primer contenido.

Si eres nuevo en la plataforma, te recomendamos leer primero la [Descripción general](/es/overview/) para conocer la plataforma, el registro de cuenta y los detalles de las funciones.

:::tip
La app de SenseCraft Seeedash actualmente es compatible con **reTerminal E1001**, **reTerminal E1002**, **reTerminal E1003**, **reTerminal E1004** y **reTerminal Sticky**. Para usar la app con estos dispositivos, el firmware debe ser **v2.0.0 o posterior**. Las funciones web siguen disponibles para otros modelos compatibles.
:::

El siguiente recorrido usa **reTerminal E1002** como ejemplo para demostrar el flujo básico de [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi).

Si estás usando un dispositivo diferente, puedes seguir el mismo proceso general. Visita [Hardware compatible](/es/supported_hardware/) para encontrar la página del dispositivo correspondiente, o usa los enlaces de abajo para ir directamente a la guía wiki adecuada.

* **[reTerminal E1001](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1001)**
* **[reTerminal E1002](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1002)**
* **[reTerminal E1003](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1003/)**
* **[reTerminal E1004](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1004/)**
* **[TRMNL 7.5" (OG) DIY Kit](https://wiki.seeedstudio.com/trmnl_7inch5_diy_kit_main_page/)**
* **[XIAO ePaper DIY Kit EE02](https://wiki.seeedstudio.com/getting_started_with_ee02/)**
* **[XIAO ePaper DIY Kit EE03](https://wiki.seeedstudio.com/getting_started_with_ee03/)**
* **[XIAO ePaper DIY Kit EE04](https://wiki.seeedstudio.com/epaper_ee04/)**
* **[XIAO ePaper DIY Kit EE05](https://wiki.seeedstudio.com/epaper_ee05/)**

---

<a id="firmware-update"></a>
## Actualiza el firmware de tu dispositivo

:::tip
Antes de emparejar un dispositivo, recomendamos actualizarlo a la versión más reciente del firmware para obtener la mejor compatibilidad, correcciones de errores y soporte de funciones. Si estás usando una placa controladora de ePaper en lugar de un reTerminal E100x o un kit, asegúrate de flashear el firmware que coincida con tu pantalla antes de la configuración. Si tienes previsto usar la app de SenseCraft Seeedash, actualiza a **v2.0.0 o posterior**.

Si estás usando un dispositivo que ya tiene un firmware compatible y prefieres explorar primero la plataforma [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi), puedes saltarte esta sección por ahora.
:::

Antes de comenzar, asegúrate de tener:
* **Un cable USB-C de datos** para conectar el dispositivo a tu computadora (no un cable solo de carga)
* **Una conexión estable a Internet** para descargar los archivos de firmware
* **Un navegador compatible** como Chrome o Edge (Web Serial no está disponible en Firefox ni en Safari)
* **Suficiente energía en el dispositivo** para completar el proceso de flasheo de forma segura
* **Una cuenta registrada de [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi)** con acceso a la plataforma

Si estás usando una placa controladora de ePaper, conecta el cable FPC de la pantalla a la placa y asegúrate de que el bloqueo del conector está cerrado antes de encender la placa.

### Paso 1: Conecta el dispositivo por USB
Conecta tu dispositivo a tu computadora con un cable USB-C de datos. El mismo cable alimenta la placa y transporta el firmware.

### Paso 2: Selecciona el dispositivo y el firmware
1. Abre [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) e inicia sesión en tu cuenta.
2. En la barra lateral izquierda, ve a **Tools > Firmware Flasher**.
3. En la sección **Device**, selecciona tu dispositivo. Si estás usando una placa controladora, selecciona la entrada de la placa que coincida con tu hardware.
4. En la sección **Firmware**, selecciona el firmware de tu dispositivo. Si estás usando una placa controladora, elige la entrada que coincida con la pantalla conectada.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/1.png" style="width:600px;height:auto" alt="Firmware Flasher con las secciones de selección de dispositivo y firmware" />

### Paso 3: Flashea el firmware
1. Haz clic en **Flash**.
2. En el diálogo, selecciona el puerto serie de la placa.
3. Espera a que finalice el proceso de flasheo. No desconectes el dispositivo ni cierres la pestaña del navegador.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/2.png" style="width:600px;height:auto" alt="Diálogo de selección de puerto serie en Firmware Flasher" />

:::tip
Si no aparece ningún puerto serie, pulsa el botón **RESET** de la placa e inténtalo de nuevo. Asegúrate de que tu cable USB-C admite transferencia de datos, no solo carga.
:::

:::tip
Elige el modo de flasheo según tus necesidades:

**Standard Flash (Full Flash desactivado)**: conserva tus credenciales Wi-Fi existentes, los diseños aplicados y las imágenes. Recomendado para actualizaciones rutinarias.

**Full Flash (Full Flash activado)**: borra todos los datos, ajustes y diseños, y restaura el dispositivo al estado de fábrica. Recomendado para solución de problemas, recuperación o un reinicio limpio.

Por lo general, no necesitas el botón **Connect** del panel **Device Log**. Si el dispositivo tiene un problema difícil de diagnosticar, usa **Connect** para transmitir la salida del dispositivo y ver los registros de depuración. Compartir esos registros con el soporte de Seeed puede ayudar a resolver el problema con mayor eficiencia.
:::

### Después del flasheo
Espera a que el dispositivo se reinicie automáticamente. Esto puede tardar un momento.

Un dispositivo nuevo entra en modo de configuración tras reiniciarse, incluso si usaste **Standard Flash**, porque todavía no hay credenciales Wi-Fi guardadas. Vuelve a conectarlo al Wi-Fi y, a continuación, empareja de nuevo con [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) siguiendo los pasos de la siguiente sección.

Si usaste **Full Flash** en un dispositivo configurado, vuelve al estado de fábrica y también necesita configurarse de nuevo. Si usaste **Standard Flash** en un dispositivo configurado, sus credenciales Wi-Fi, diseños aplicados e imágenes se conservan, y el dispositivo reanuda su funcionamiento normal.

Por ejemplo, si estás usando un reTerminal E1002, la pantalla se verá así después de un **Full Flash**:

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/3.png" style="width:600px;height:auto" alt="Pantalla de arranque del reTerminal E1002 con las opciones de configuración mediante la app y la web" />

---

<a id="connect-device"></a>
## Conecta tu dispositivo
### Paso 1: Entra en modo de configuración y conéctate al Wi-Fi del dispositivo
De forma predeterminada, los dispositivos nuevos, o los dispositivos después de un **Full Flash**, entran automáticamente en modo de configuración tras arrancar. En este modo, usa tu teléfono o computadora para conectarte al punto de acceso Wi-Fi que aparece en la pantalla ePaper.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/5.png" style="width:400px;height:auto" alt="Pantalla del dispositivo mostrando el punto de acceso Wi-Fi de configuración" />

### Paso 2: Abre la página de configuración y configura el Wi-Fi
En tu navegador, abre `http://192.168.4.1/`. Luego selecciona tu red Wi-Fi local, introduce la contraseña y haz clic en **Connect**.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/6.png" style="width:700px;height:auto" alt="Página de configuración de Wi-Fi con redes guardadas y disponibles" />

### Paso 3: Obtén el código de emparejamiento
Después de que el dispositivo se conecte correctamente, aparecerá automáticamente en pantalla un **código de emparejamiento de 6 dígitos**.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/4.png" style="width:600px;height:auto" alt="Código de emparejamiento de seis dígitos mostrado en el dispositivo" />

### Paso 4: Añade el dispositivo en SenseCraft Seeedash
En la página **Device**, haz clic en **+ Add NEW Device**.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/5.png" style="width:600px;height:auto" alt="Página Device con la opción Add New Device" />

### Paso 5: Completa el emparejamiento
Introduce un nombre personalizado para el dispositivo y el código de emparejamiento de 6 dígitos, luego haz clic en **Create**.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/8.png" style="width:600px;height:auto" alt="Diálogo Add New Device con los campos de nombre del dispositivo y código de emparejamiento" />

---

<a id="device-information"></a>
## Gestiona tu dispositivo
Después del emparejamiento, podrás ver tu dispositivo en la página **Device**. En la parte superior se muestra el nombre que le asignaste, seguido de detalles como el modelo del dispositivo, el tamaño de pantalla compatible, el modo de color, la dirección MAC o el número SN, el estado en línea, el nivel de batería y la versión del firmware.

Por ejemplo, un dispositivo E1002 puede mostrar un nombre personalizado como `test`, junto con el modelo `reTerminal E1002`, un tamaño de pantalla compatible de `7.3"`, un modo de color `Full color`, un número SN como `1049****0040`, estado `Offline`, batería al `0%` y versión de firmware `1.1.2`.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/hmi_getting_started_5.png" style="width:600px;height:auto" alt="Tarjeta del dispositivo que muestra modelo, tamaño de pantalla, modo de color, SN, estado, batería y versión de firmware" />

Haz clic en la tarjeta del dispositivo para abrir la vista detallada. Desde allí puedes revisar y gestionar:
* **Low Power Mode**: activar o desactivar el comportamiento de ahorro de energía.
* **Refresh Interval**: controlar con qué frecuencia se actualiza la pantalla.
* **Online Status**: comprobar si el dispositivo está conectado actualmente.
* **Battery Status**: supervisar el porcentaje actual de batería.
* **Active Page**: ver el contenido que se muestra actualmente y cambiar entre páginas de la playlist.
* **Content Management**: añadir, eliminar, reordenar y desplegar contenido desde la página de detalles del dispositivo. Los cambios se guardan primero en tu Workspace y solo surten efecto en el dispositivo tras el despliegue.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/hmi_getting_started_6.png" style="width:600px;height:auto" alt="Página de detalles del dispositivo con controles de energía, actualización, batería y contenido" />

---

<a id="quick-deployment"></a>
## Despliega tu primer contenido
Ahora que tu dispositivo está emparejado, despliega un contenido para completar el ciclo de primer uso. El ejemplo de abajo usa una plantilla de la comunidad; puedes seguir el mismo flujo para tus propias fotos o diseños.

**Paso 1.** Haz clic en **Home** para volver a la página principal.

**Paso 2.** Abre cualquier plantilla compartida por otro usuario para ver sus detalles.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/114.png" style="width:600px;height:auto" alt="Galería de plantillas de la comunidad con una plantilla seleccionada" />

**Paso 3.** En el lado derecho de la página de detalles, haz clic en **Add to My Page** para añadir la plantilla a tu biblioteca de páginas.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/115.png" style="width:600px;height:auto" alt="Página de detalles de la plantilla con el botón Add to My Page" />

**Paso 4.** En la página que se abre a continuación, haz clic en **Apply** en la esquina superior derecha para enviar la plantilla a tu dispositivo.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/116.png" style="width:600px;height:auto" alt="Editor de páginas con el botón Apply en la esquina superior derecha" />

**Paso 5.** Espera un momento mientras el contenido se envía al dispositivo.

:::note
Guardar contenido en tu Workspace no cambia lo que muestra el dispositivo. Solo el despliegue del contenido hace que aparezca en el dispositivo.
:::






---
<a id="share-device"></a>
## Comparte tu dispositivo

El uso compartido de dispositivos te permite dar a otra cuenta de SenseCraft Seeedash acceso a tu dispositivo sin transferir la propiedad. Compartir un dispositivo es independiente de publicar un diseño en la comunidad.

Para compartir un dispositivo, haz clic derecho sobre él en la página **Device** y selecciona **Share**. Copia el código de invitación de 6 dígitos y envíalo a la persona a la que quieres invitar. Para conocer el flujo completo y los permisos, consulta [Compartir dispositivos](/es/guides/share_devices/).

---
## ¿Qué sigue?
Una vez que tu dispositivo esté en línea, puedes continuar con el resto del flujo de la plataforma:

* Explora [Workspace](/es/guides/workspace/) para diseñar y desplegar tus propias páginas.
* Usa la [app de SenseCraft Seeedash](/es/guides/app/getting_started/) para añadir un dispositivo por BLE, gestionar playlists y actualizar el firmware desde tu teléfono.
* Visita [AI Gen](/es/guides/ai_gen/) para crear contenido con ayuda de IA.
* Consulta [Hardware compatible](/es/supported_hardware/) para ver más dispositivos compatibles.