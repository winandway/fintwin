# Pendientes de FinTwin

> Al día el 13 de noviembre de 2026. Se ejecuta en orden; lo marcado 👤 depende de Richard.

## Pedidos de Richard (10 nov 2026)

- [x] **Historial de quien paga** en el link de pago: cada captura con «En proceso» (barra gris), «Tu pago fue
  procesado» (verde, con tipo de pago e ID) o «No fue aprobado» (rojo, con el motivo). Candado C-HISTORIAL-PAGADOR-1.
  Guía en Docs «payment-status».
- [x] **Clave única para validar**: opcional; la crea el dueño o un validador, solo quien la crea la sabe y la
  cambia, y desde ahí aprobar/rechazar/poner en espera pide esa clave. Candado C-CLAVE-UNICA-1. Guía «validation-key».
- [x] **Selector de tipo de pago** en el link (13 nov 2026): Zelle, bolívares, dólares, transferencia, PayPal,
  tarjeta y «Otro» escrito; lo ve el equipo y quien pagó. Candado C-TIPO-PAGO-1. Guía en Docs «payment-type».
- [x] **Botón «Tomar foto»** junto a «Subir desde archivos» en toda casilla de imagen (13 nov 2026): link de
  pago, registrar en la cuenta, salidas, gastos de comisión y casos de ayuda. Candado C-CAMARA-1 (se pone en rojo
  si una casilla queda sin cámara). Guía en Docs «take-photo». La app de celular la toma sola (es la web adentro).

## Dinero (1 dic 2026)

- [x] Doble toque: la misma captura ya no entra dos veces en la misma cuenta (lo frena la base). Candado
  C-DOBLE-TOQUE-1, en vivo. Informe en `docs/REVISION-DOBLE-CONTEO.md`.
- [ ] La app vieja (Windoce Hub) tiene el mismo hueco: se arregla en su propia sesión (pasado a Gerencia).
- [ ] 👤 Autorizar leer la base de Windoce Hub para traer el historial a la app nueva (así la gente se cambia).

## Tiendas

- [ ] 👤 **Apple (iPhone) — RECHAZADA el 3 nov 2026, 11:58 am, por 4.3 Spam y 4.2.6** (mismo minuto que otras
  apps de la cuenta: motivo de cuenta). Apple pide NO reenviar y contestar nueve preguntas. Borrador listo en
  `docs/RESPUESTA-APPLE-4.3.md`; Richard confirma tres datos (clientes en Windoce Hub, lista de apps de la cuenta,
  si otra app usa el mismo armazón de iPhone) y se envía en «Responder al equipo de revisión de apps». La API
  pública no deja contestar ese mensaje: se hace con Chrome. Antes (3 nov, 0:42) se había reenviado con el video.
  **Orden de Richard (3 nov): nada sale hacia Apple** (ni respuesta, ni reenvío, ni compilación, ni cancelación)
  hasta que apruebe el estudio común de Gerencia. Tutorial para él: `docs/tiendas/TUTORIAL-RECHAZO-APPLE.md`.
  El video que grabó sirve; no hay que rehacerlo.
  **Plan de Richard (3 nov, vía Gerencia): FinTwin CONGELADA en Apple.** Va primero Divoox, después Bley en la
  cuenta del cliente; el resto espera. La respuesta de FinTwin NO sale y no se sube nada a Apple hasta que
  Gerencia avise. Si Apple escribe, se lee y se avisa a Gerencia, sin responder.
- [x] **Google Play — aprobada** (Richard lo confirmó el 3 nov 2026).
- [x] Menú de tres puntos del inicio completo (3 nov 2026): Actualizar, Nueva cuenta, Mi perfil, Ayuda, Docs y Cerrar sesión, también la primera vez. Candado C-MENUS-COMPLETOS-1.
- [x] **Llave de Gemini** (1 nov 2026): cargada como `GEMINI_API_KEY` en el sitio. Es la llave prepago del
  proyecto overbank (torplanet1@gmail.com); datos de recarga en `~/.config/fintwin/proveedores-ia.md`.
  Comprobada con una captura real de Wells Fargo: monto y confirmación leídos bien. La salud dice `lectura_ia: ok`.
- [x] Richard creó su propia cuenta, le llegó el correo con el código, subió una captura y borró la cuenta (3 nov 2026).
- [x] Entrada simple (1 nov 2026): el correo se confirma con un código de 6 números dentro de la app; el dueño
  agrega a quien sube o revisa con un código de acceso (sin correo); el link de pago pide solo el nombre. Guía en
  Docs «Agrega a tu equipo con un código de acceso». El guion del video de Apple quedó con este flujo.
- [x] Casos de ayuda en la app y puerta del gerente de correo (1 nov 2026). Guía pública en Docs.
- [x] **Igual al FinTwin original** (1 nov 2026): pantalla de la cuenta, repetidas con historial y «Aceptar igual»,
  puntos de colores, en espera, cancelar, bandeja «Por revisar», «Clientes que te pagan», exportar, comisión por
  día y por mes, link de pago con lectura al elegir la foto. Comparación completa en `docs/IGUAL-AL-ORIGINAL.md`.
- [x] Turnstile encendido (8 nov 2026) en entrar, registro y recuperar clave; guía pública en Docs (C-TURNSTILE-1).

## Cuenta del revisor (Apple y Google)

Correo y contraseña en `~/.config/windoce-hub/fintwin-reviewer`. Tiene la cuenta «Demo Store», PIN 1234,
un comprobante aprobado y uno pendiente. **No borrarla** ni grabar el video con ella.
