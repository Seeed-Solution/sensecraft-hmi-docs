---
title: Fotos y diseños
description: Añade fotos y diseños a la lista de reproducción de un dispositivo en la app SenseCraft Seeedash.
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

La app gestiona dos tipos de contenido para cada dispositivo: **fotos** y **diseños**. Ambos se organizan por dispositivo y se añaden a su lista de reproducción. El contenido solo surte efecto en el dispositivo después de tocar **Apply**.

<a id="photos"></a>

## Fotos

La página **Photo** enumera las fotos disponibles para el dispositivo.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_photos_1.png" alt="Álbum de fotos en la app con la foto que se muestra actualmente marcada" />

### El álbum de fotos

El álbum muestra las fotos añadidas para este dispositivo. La foto que se muestra actualmente en el dispositivo está marcada como **Showing**.

Si el álbum está vacío, la app muestra **Album is Empty** con un botón **Add photo**.

### Añadir fotos

Toca **Add photo** o el botón **+** para añadir una foto desde tu teléfono. Después de seleccionar una foto, se añade al álbum de este dispositivo.

### Editar una foto

Toca una foto del álbum para abrir **Edit Photo**. Puedes elegir:

- **Landscape (800×480)**
- **Portrait (480×800)**

Toca **Apply & Set as Showing** para guardar la orientación y establecer la foto como el contenido que se muestra ahora en el dispositivo.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_photos_2.png" alt="Pantalla Edit Photo con las opciones horizontal y vertical" />

### Eliminar fotos

Selecciona una o varias fotos del álbum y toca **Delete Selected**. El número de fotos seleccionadas se muestra en el botón.

<a id="designs"></a>

## Diseños

La página **Canvas** enumera los diseños disponibles para el dispositivo. Los diseños creados en el espacio de trabajo Web también aparecen aquí.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_designs_1.png" alt="Lista de diseños de Canvas con insignias Web Only" />

### Crear un diseño

Toca **New Canvas** para crear un diseño para este dispositivo. Si todavía no existe ningún diseño, la página muestra **No canvases created**.

### Diseños que requieren la Web

Algunos diseños usan componentes que solo se pueden editar en la Web. Estos diseños muestran una insignia **Web Only**. Al tocar uno se abre un aviso que explica que el diseño no se puede previsualizar ni desplegar en la app. Ábrelo en el espacio de trabajo Web de SenseCraft Seeedash.

### Editar un diseño

Toca un diseño para abrir el **Canvas Editor**. Desde el editor puedes:

- Tocar **Preview** para comprobar el diseño.
- Tocar **Deploy** para enviar el diseño al dispositivo.
- Usar **Add Layers** para añadir texto y fotos.
- Usar **Properties** para ajustar la capa seleccionada.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_designs_2.png" alt="Canvas Editor en la app con las acciones Preview y Deploy" />

<a id="deploy-to-the-device"></a>

## Aplica al dispositivo

Añadir o editar contenido no cambia el dispositivo de inmediato. Toca **Apply** en la esquina superior derecha de la página Photo o Canvas para enviar los cambios al dispositivo.

Para gestionar la lista de reproducción resultante y ver lo que se muestra actualmente, consulta [Inicio del dispositivo y lista de reproducción](/es/guides/app/device_home/).

<a id="whats-next"></a>

## Qué sigue

- [Inicio del dispositivo y lista de reproducción](/es/guides/app/device_home/)
- [Ajustes del dispositivo y Wi-Fi](/es/guides/app/device_settings/)
- [Descripción general de la guía de la app](/es/guides/app/)