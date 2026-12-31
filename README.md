# ByteCam

Cliente independiente de cámara virtual para Windows y Android, desarrollado en Rust y Android nativo. Su propósito es usar un teléfono como cámara del PC sin depender de OBS. Desarrollo en beta; la compatibilidad de protocolos es experimental. El proyecto no está afiliado a DroidCam ni a su desarrollador.

## Estado actual: 1.2.1 Beta 3

- Captura USB, Wi-Fi cifrado y cámara virtual DirectShow/Media Foundation en Windows 11.
- H.264/JPEG, bitrate adaptativo y controles de cámara disponibles según hardware; fuentes locales de imagen y vídeo, Retrato y filtros.
- VDO remoto por QR es experimental. Se verificaron la señalización y caducidad de invitaciones, pero todavía no se ha validado un flujo de vídeo real entre redes.
- 1080p30 es el objetivo de rendimiento; no se garantiza con todos los filtros. 60 FPS depende del dispositivo, códec y carga. Multicámara todavía no está integrada.
- Android 7+ y Windows x64; la compatibilidad física varía por equipo.

## Historial

El [historial](CHANGELOG.md) recoge compilaciones privadas de desarrollo recuperadas. Sus fechas indican los hitos archivados en UTC, no publicaciones anteriores en GitHub. No existe release estable. Por ahora no se adjuntan ejecutables ni APK: primero hay que completar la revisión de privacidad, licencias y fuente correspondiente. No instalar builds históricas como versiones de producción.

## Licencias

Los metadatos del código Windows/cámara virtual/Retrato declaran GPL-2.0-only. Los avisos de licencia, fuente correspondiente e instrucciones de cada distribución se deberán incluir con los artefactos verificados. Las dependencias conservan sus propias licencias. No se distribuye software propietario de terceros, material de pruebas privadas ni infraestructura de desarrollo. Este repositorio documental no implica que los paquetes privados estén disponibles públicamente.

## Seguridad

Vinculación intencional de dispositivos propios o autorizados. TLS para conexiones cifradas. No se publicarán claves de firma, material de cuenta ni configuraciones privadas. La configuración remota pública tendrá una estrategia separada. Las futuras descargas deberán incluir hashes, avisos y requisitos concretos.
