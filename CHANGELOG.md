# ByteCam — historial de desarrollo

Fechas de archivo/entrega original en UTC, no fechas de publicación anterior. Todas las versiones enumeradas son experimentales. Se distinguen prototipos, builds entregadas y candidatas internas. Este historial no incluye descargas o etiquetas publicadas, ni acredita validación universal de rendimiento. Los artefactos históricos quedan sujetos a revisión de privacidad y licencia/fuente correspondiente antes de redistribuirlos.

## Antecedentes — 30/12/2026

| Versión original | Estado | Cambios documentados |
|---|---|---|
| ClassicCam-RS Windows 0.1.0 | Prototipo archivado | Primer archivo ZIP recuperado; cambios detallados no recuperados. |
| ClassicCam Android 0.1.0 / Windows 0.2.0 | Prototipo entregado | Android Camera2 experimental, GUI nativa Windows, USB/Wi-Fi JPEG, selector 30/60 FPS; inicialmente salida OBS. Sin validación física de 60 FPS ni cámara virtual. |
| ClassicCam Android 0.1.1 | Prueba | Corrección de arranque y compatibilidad de vista previa; identidad de firma de prueba distinta de la definitiva. |
| ClassicCam Windows 0.3.0 / Android 0.1.5 | Prueba | Cámara virtual independiente, herramientas ADB/FFmpeg, selector USB y vista previa; validación física aún pendiente en ese momento. |
| ByteCam Windows 0.3.1 | Prueba de setup | Verificación de DLL y detección USB; reutiliza Android 0.1.5. |

## Serie ByteCam 1.0.0 — 30/12/2026

| Versión | Cambios documentados |
|---|---|
| 1.0.0-beta.1 | Primera beta con nombre ByteCam y APK con firma permanente para Android 7+. Prototipo de conexión y cámara; accesorios AR en desarrollo. |
| 1.0.0-beta.2 | Detección USB, vínculo por cable simplificado, Legacy y controles de Windows. |
| 1.0.0-beta.3 | Corrección de compatibilidad del servidor ADB en Windows. Reutiliza Android Beta 2; no existe un APK Beta 3 recuperado ni se presupone uno. |
| 1.0.0-beta.4 | Archivos Windows y APK archivados, checkpoint de interfaz. No se recuperó el detalle exacto de cambios, por lo que no se inventa. |
| 1.0.0-beta.5 | Rediseño Control Studio, USB automático, Legacy persistente, controles integrados, orientación y correcciones de vídeo. |
| 1.0.0-beta.6 | Selección USB/protocolo, recarga de teléfonos, detener desde Android, JPEG alternativo, resolución efectiva, escala de vista previa, giro/espejo/decoder persistentes. Dos ZIP archivados para la misma versión; no son dos versiones distintas. |
| 1.0.0-beta.7 | Colas acotadas, descarte de cuadros obsoletos, bitrate adaptativo, reconexión controlada, foco/linterna, vista previa Android y actualizaciones de muestras. |
| 1.0.0-beta.8 | Servicio Android de cámara con pantalla bloqueada, cola JPEG acotada, Retrato más consistente, controles manuales y actualización de cámara virtual por componentes. |
| 1.0.0-beta.9 | H.264 integrado, ruta NV12 cuando es compatible, JPEG optimizado, reducción de copias/esperas, información de latencia y preprocesado experimental. |
| 1.0.0-beta.10 | Tiempo de cámara virtual DirectShow corregido, política de pausa de preview, preprocesado independiente, conversión y máscara Retrato mejoradas. No incluye Media Foundation. |

No se recuperó una serie 1.1: el historial salta de 1.0 a 1.2, conforme a las versiones originales.

## Serie ByteCam 1.2.0

| Versión | Fecha UTC | Cambios documentados |
|---|---|---|
| 1.2.0-beta.1 | 30/12/2026 | Cámara Media Foundation nativa Windows 11 junto con DirectShow, registro/vínculo USB automático, vista previa sin foco, bitrate/preprocesado/orientación. |
| 1.2.0-beta.2 | 30/12/2026 | Controles experimentales de resolución y tasa de cuadros, bitrate, Retrato y controles Classic. |
| 1.2.0-beta.3 | 30/12/2026 | Seguimiento Retrato, Rotar, opciones de preprocesado 4K→1080p/1440p, tope 40 Mbps y recuperación experimental a 30 FPS. |
| 1.2.0-beta.4 | 30/12/2026 | Descubrimiento Wi‑Fi TLS, reutilización del vínculo USB, bitrate adaptativo hasta 40 Mbps, fallback, Retrato y diagnóstico de lentes/conexión. |
| 1.2.0-beta.5 | 31/12/2026 | UI compacta, intento de 1080p60 con fallback, Legacy prioriza 1080p, latencia/Retrato, detección LAN y TLS privado. Se generó un paquete separado únicamente para revisión, no release. |
| 1.2.0-beta.6 | 31/12/2026 | Instalador offline, mejoras de UI, Retrato, descubrimiento/reconexión y diagnóstico TLS. Revisión de setup R2 mantiene la identidad y migra configuraciones autorizadas. |
| 1.2.0-beta.7 | 31/12/2026 | Iconos y efectos, selección efectiva de códec/decoder/FPS/resolución, filtros con seguimiento, captura PNG y diagnóstico. Aún sin VDO integrado. |
| 1.2.0-beta.8 | 31/12/2026 | Contornos y filtros refinados, reintentos USB y fuentes locales PNG/JPEG/MP4/WebM. Distingue el candidato base del paquete con medios integrados; sin multicámara ni VDO. |
| 1.2.0-beta.9 | 31/12/2026 | Orientación Android, descubrimiento Wi‑Fi, selección de códecs cifrados, recuperación de cola AVC y reset de efectos/zoom; sin VDO integrado. |
| 1.2.0-beta.10 | 31/12/2026 | Selector más adaptable, optimización de preview/rotación/Retrato, cola AVC acotada y métricas separadas de recepción/decodificación/efectos. Sin VDO integrado. |
| 1.2.0-beta.11 | 31/12/2026 | Candidato Windows con aceleración D3D11VA opcional y fallback software CPU, bitrate adaptativo y métricas. No se recuperó un APK Beta 11 correspondiente; no se inventa. |

## Serie ByteCam 1.2.1 — 31/12/2026

| Versión | Cambios documentados |
|---|---|
| 1.2.1-beta.1 | VDO por QR experimental dentro de la aplicación, receptor y diagnóstico por etapas. Vídeo remoto real no comprobado. |
| 1.2.1-beta.2 | UI con cuatro conexiones visibles, QR integrado y con marca, TLS local/privado unificado, optimización CPU de Retrato. Instalación privada verificada. |
| 1.2.1-beta.3 | Escáner dentro de la vista principal, diagnóstico de fallos por etapa, invitación de cinco minutos, optimización exacta de entrada/caché de seguimiento facial. Instalación privada verificada; 1080p30 es objetivo, no está sostenido en todos los filtros. Señalización VDO comprobada, vídeo entre redes aún pendiente. |

## Etiquetas que no constituyen releases históricas

- Los builds internos denominados 1.2 Beta 12 y 1.3 Beta 1 no fueron entregados/instalados como versiones oficiales. No se crearán etiquetas públicas bajo esos nombres a partir de paquetes internos.
- 1.2.1 Beta 4 es candidata de optimización CPU en revisión; no se incluye como release hasta que una versión oficial quede validada.
- Las pruebas aisladas de medios, efectos, señalización, diseño, compatibilidad y multicámara no son versiones comerciales independientes.

## Criterio para las futuras descargas

No adjuntar los originales privados. Cada paquete que llegue a publicarse debe tener fuente correspondiente y avisos aplicables, identidad interna y hash verificados, revisión de privacidad, advertencias de beta y estado de pruebas. Una reconstrucción que modifica código o binarios debe identificarse como una revisión de distribución, conservar el historial del original y tener su propio hash; no se debe presentar como el binario histórico exacto. No marcar versiones como estables ni publicar claves/configuraciones de infraestructura.
