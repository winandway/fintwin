# Revisión a fondo: el pago que se sumó dos veces (1 dic 2026)

> Richard registró un pago de 275 en la app vieja de FinTwin (el link de la cuenta que usa Ferremateriales Bley,
> dentro de Windoce Hub). Tocó «Aceptar» dos veces porque el botón no respondía y, al actualizar, el total ya no
> cuadraba (decía 400 cuando debía quedar en 275). Es la tercera vez que pasa algo así y el mes pasado hubo un
> faltante de unos 500 dólares. Aquí está qué falla, en cuál de las dos apps, y qué se hizo.

## 1. La causa: el doble toque registra dos veces

**En la app vieja (Windoce Hub), leído en su código, sin tocar nada:**

1. **El botón «Aceptar» de la ventana amarilla «ENTRADA de dinero» no se bloquea mientras guarda.** No se pone
   gris ni muestra que está trabajando. Si se toca dos veces, se mandan dos registros completos del mismo pago
   (`IncomeViewPage.tsx`, diálogo de confirmar subida, botón sin `disabled`).
2. **La revisión de repetidas se hace ANTES de guardar.** Dos envíos que salen casi juntos pasan los dos la
   revisión y los dos se guardan.
3. **El freno de repetidas de la base llega tarde.** Vive en el paso que guarda los datos que leyó la IA, que
   corre DESPUÉS de crear el registro. Si ese segundo paso no corre —la lectura con IA falló, se cortó el internet
   del celular entre un paso y otro, o la captura no tenía huella—, el registro repetido se queda vivo como
   pendiente. Después, al aprobar la bandeja, se aprueban los dos y el total sube dos veces.
4. **El total se calcula sumando todo lo aprobado.** No hay un saldo aparte que se pueda corromper: si el total
   sube de más es porque hay un registro de más aprobado (o una salida que no se restó). El número exacto (400
   contra 275) solo se puede explicar mirando los movimientos de esa cuenta en la base de Windoce Hub.
5. **El «caché feo»:** la pantalla vieja vuelve a pedir la lista después de guardar, pero entre el toque y la
   respuesta no hay ninguna señal en pantalla. Por eso parece que no hizo nada y uno vuelve a tocar.

**En la app nueva (FinTwin independiente):**

- Aprobar ya era seguro: solo cambia lo que sigue pendiente, así que aprobar dos veces no suma dos veces.
- Los botones muestran que están trabajando mientras guardan.
- **Pero tenía el mismo hueco de fondo:** la revisión de repetidas se hacía antes de guardar. Una prueba que cruza
  dos envíos iguales a propósito los dejó entrar a los dos.

## 2. Lo que se arregló hoy en la app nueva (publicado y comprobado en vivo)

- **La base de datos ya no deja entrar dos veces la misma captura en la misma cuenta**, ni el mismo número de
  confirmación, mientras el primero no esté rechazado. Ya no depende de que el código llegue a tiempo: lo frena la
  base misma. Si el segundo envío choca, se borra la imagen sobrante y la persona ve el aviso de «ya registrada».
- Entre cuentas distintas sigue funcionando «Aceptar igual» con la clave, como antes.
- Antes de ponerlo se comprobó en la base en vivo que no había ninguna repetida en ninguna cuenta.
- **Prueba en rojo:** sin el freno, dos envíos cruzados entraban los dos; con el freno, entra uno solo. Se
  comprobó dos veces. Queda escrito como candado C-DOBLE-TOQUE-1 en el documento de candados.

## 3. ¿Cuál es más segura?

**La nueva, y con diferencia.** Hoy:

| | App vieja (Windoce Hub) | App nueva (FinTwin) |
|---|---|---|
| Doble toque al registrar | Entra dos veces | La base lo frena |
| Botón mientras guarda | No da señal | Muestra que está trabajando |
| Aprobar dos veces | Seguro | Seguro |
| Clave para aprobar | Una por cuenta, guardada tal cual | Una por persona (o clave única), guardada cifrada |
| Escudo contra robots en la entrada | No | Sí |
| Pruebas automáticas del dinero | Pocas | Cada regla de dinero con su prueba |

**El problema real es que nadie se pasa a la nueva**, porque en la nueva se empieza de cero y el historial se queda
en la vieja. Mientras se siga usando la vieja, el hueco del doble toque sigue abierto allá.

## 4. Lo que falta

1. **Arreglar la app vieja**, en su propia sesión (es otro proyecto): bloquear el botón «Aceptar» mientras
   guarda, y poner el freno en la base al CREAR el registro (no después), igual que en la nueva.
2. **Revisar los movimientos de esa cuenta** en la base de Windoce Hub, solo para mirar: encontrar el registro de
   275 repetido y explicar el 400, y también el faltante del mes pasado. Anular un registro repetido es tocar
   datos reales de dinero: se hace con el visto bueno de Richard.
3. **Pasar el historial de la vieja a la nueva**, para que la gente se cambie sin empezar de cero. Es leer la base
   de otro proyecto: necesita la autorización de Richard nombrando Windoce Hub.

## 5. Cruce con las cuentas de la administradora (1 dic 2026, 10:13 am)

**Lo que ella dice (WhatsApp):** saldo 10.090 − retiro 10.009 − retiro 25 = 56; más el último pago de 275 = 331.

**Lo que muestra la app vieja (cuenta Bley Ferretería, diciembre):** saldo disponible 439,85 (neto tras comisiones y
retiros, todo el histórico); bruto del mes 1.011,64; comisión 3 % 30,35; debitado 10.034; cancelados 0.

**El cruce:**

- **Los retiros cuadran:** 10.009 + 25 = 10.034, igual a lo «debitado». Por ahí no se pierde nada.
- **Su cuenta no descuenta la comisión del 3 %.** La app suma cada pago ya sin la comisión: 275 entra como 266,75.
  Con esa regla, lo esperado es 56 + 266,75 = **322,75**, no 331.
- **La app muestra 439,85: sobran 117,10 netos** (unos 120,72 antes de la comisión).
- **No es el 275 contado dos veces.** Si se hubiera sumado dos veces, sobrarían 266,75 y el saldo diría unos 589,50.
  El segundo toque probablemente lo frenó la base vieja. El fallo del botón existe, pero no explica esta diferencia.
- **Lo que sobra es otro movimiento de unos 120 dólares** que la app cuenta y la administradora no. Puede ser un pago
  que se aprobó después de que ella vio los 10.090, uno que salió de «en espera», o uno repetido de otro monto. Para
  saber cuál hay que ver la lista de movimientos de diciembre, con fecha y hora, desde el retiro de 10.009.

**Cuentas usadas (para que cualquiera las repita):** saldo antes de diciembre = 439,85 − 981,29 + 10.034 = 9.492,56.
Lo que ella vio como 10.090 implica 597,44 netos entrados antes del retiro. El resto de diciembre son 383,85 netos;
ella reconoce solo 266,75 (el 275). La diferencia es 117,10.
