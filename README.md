# Astra Dash — canal estable privado

Este repositorio es exclusivamente para los dispositivos de Ari. No contiene credenciales de actualización, contraseñas ni claves privadas de firma. No es el canal de Astra Launcher.

## Activación en el dispositivo
1. Instalar manualmente una versión firmada de Astra Dash que ya apunte al canal privado.
2. Desde GitHub, generar un token de acceso personal de grano fino, para **este repositorio únicamente** y con permiso **Contents: Read-only** (Metadata: Read-only es automático). No dar permisos de escritura ni acceso a otros repositorios. Elegir vencimiento y renovarlo cuando corresponda.
3. En Astra Dash → Ajustes → Sistema → Actualizaciones, introducir el token directamente en el campo privado y tocar Activar canal. No enviarlo por chat ni incorporarlo al archivo de compilación.
4. Las nuevas versiones aparecen en el aviso del inicio y en Comprobar actualizaciones. Android puede pedir confirmación para instalar.

## Publicación
El manifiesto `releases.json` contiene únicamente versiones normales verificadas. Cada versión dispone de su APK firmada, tamaño y SHA-256 exacto. El archivo firmado se sube primero; el manifiesto se modifica al final. El paquete es `ar.scantec.astradash`. Todas las versiones deben conservar el mismo certificado de firma permanente.

El código correspondiente se conserva en el repositorio privado de desarrollo de [Astra Dash](https://github.com/scantec77-diag/Astra-Launcher/tree/experiment/astra-dash-private/astra-dash), como parche reproducible sobre [LiteDash, revisión 182641d](https://github.com/IrvingGuerra/litedash/tree/182641d0a91fc12bc2341bfb0fa78ae12e2a2ed0) (GPLv3). Mantener licencia y atribuciones; no distribuir externamente sin facilitar el fuente correspondiente. Nunca incluir la clave privada de firma.

El canal no se anuncia como operativo hasta que haya una versión firmada publicada y se verifique su acceso desde la aplicación.

