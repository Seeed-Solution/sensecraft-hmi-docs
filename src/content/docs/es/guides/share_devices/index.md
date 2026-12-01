---
title: Compartir dispositivos
description: Comparte un dispositivo SenseCraft Seeedash con otra cuenta mediante un código de invitación y comprende qué pueden hacer los usuarios compartidos.
last_update:
  date: 11/12/2026
---

<a id="overview"></a>

Compartir dispositivos permite al propietario de un dispositivo SenseCraft Seeedash invitar a otra cuenta a ver el dispositivo y aplicar sus propias páginas. El dispositivo permanece en la cuenta del propietario; compartirlo no transfiere la propiedad.

<a id="before-you-start"></a>

## Antes de empezar

- Debes ser el propietario del dispositivo.
- La persona a la que quieres invitar necesita una cuenta de SenseCraft Seeedash.
- Cada dispositivo admite hasta **8 miembros compartidos**, además del propietario.
- El código de invitación tiene **6 dígitos** y caduca al cabo de unas **24 horas**.

<a id="share-a-device"></a>

## Compartir un dispositivo

1. Abre la página **Device**.
2. Haz clic con el botón derecho en el dispositivo que quieres compartir y selecciona **Share**.

    <img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/6.png" style="width:600px;height:auto" alt="Menú contextual de un dispositivo con la opción Share" />

3. En el diálogo **Device Sharing**, copia el **Invite Code**.

    <img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/7.png" style="width:600px;height:auto" alt="Diálogo Device Sharing con un código de invitación y la lista People with Access" />

4. Envía el código a la persona que quieres invitar.

El diálogo muestra cuánto tiempo sigue siendo válido el código, por ejemplo `Expires in 23h 27m`. Haz clic en el icono de actualizar junto al código para generar uno nuevo.

La sección **People with Access** enumera al propietario y a los miembros actuales, hasta 8 miembros compartidos.

<a id="join-a-shared-device"></a>

## Unirse a un dispositivo compartido

1. En la página **Device**, haz clic en **+ Add New Device**.
2. Selecciona **Join Shared Device**.
3. Introduce el código de invitación de 6 dígitos.
4. Haz clic en **Join**.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/8.png" style="width:600px;height:auto" alt="Diálogo Add New Device con la opción Join Shared Device" />

A continuación, el dispositivo compartido aparece en tu lista de dispositivos.

<a id="what-shared-users-can-do"></a>

## Qué pueden hacer los usuarios compartidos

Los usuarios compartidos pueden:

- Ver el dispositivo y su contenido actual.
- Añadir páginas nuevas con la tarjeta **+**.
- Aplicar sus propias páginas al dispositivo con **Apply**.

Los usuarios compartidos no pueden cambiar las páginas aplicadas por otro miembro. Cuando abren una de esas páginas, un aviso explica:

> Esta página fue aplicada por otro miembro. Solo ese miembro o el propietario del dispositivo pueden cambiarla.

El propietario del dispositivo puede cambiar todas las páginas.

<a id="manage-and-revoke-sharing"></a>

## Gestionar y revocar el uso compartido

Para revisar quién tiene acceso, haz clic con el botón derecho en el dispositivo y selecciona **Share**. La sección **People with Access** enumera al propietario y a los miembros actuales.

Para revocar el acceso, elimina al miembro de **People with Access**.

<a id="notes-and-limitations"></a>

## Notas y limitaciones

- Compartir no transfiere la propiedad. El dispositivo permanece en la cuenta del propietario.
- El código de invitación caduca al cabo de unas 24 horas. Genera un código nuevo si caduca.
- Cada dispositivo puede tener hasta 8 miembros compartidos, además del propietario.
- Los usuarios compartidos pueden añadir y aplicar sus propias páginas, pero no pueden cambiar las páginas aplicadas por otro miembro.
- Solo el miembro que aplicó una página o el propietario del dispositivo pueden cambiar esa página.