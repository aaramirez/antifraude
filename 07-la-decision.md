---
titulo: "La decisión: aprobar, retar o rechazar"
curso: "Motores antifraude"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/antifraude/07-la-decision.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La decisión: aprobar, retar o rechazar

*Sábado, 22:10. Patricia compra un televisor de 640,00 y Centinela le pone 712 puntos: ni tan bajo como para dejar pasar ni tan alto como para frenar. El banco le pide una prueba más.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/07-la-decision.html.

Sábado 20 de mayo de 2028, 22:10. **Patricia Rojas** está en su casa, con el teléfono en la mano, comprando en la tienda en línea **Hogar Ejemplo** un televisor de **640,00** con su tarjeta de crédito terminada en **0181**. **Centinela**, la plataforma antifraude de Banco Ejemplo, ve dos cosas raras: el monto es unas **18 veces** su compra promedio (34,50) y en esa tarjeta no había nada de esta categoría. Todo lo demás es normal: es su teléfono de siempre. La puntuación sale en **712**.

El [capítulo anterior](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html) terminó con un número de 0 a 999. Un número no hace nada por sí solo: alguien tiene que decidir qué se hace con él. Eso es este capítulo. A los pocos segundos el teléfono de Patricia vibra con una notificación. Ella apoya el dedo y a los **40 segundos** la compra está aprobada.

## La analogía del semáforo con luz amarilla

> **Imagínalo así.** Un semáforo con solo verde y rojo obligaría a elegir entre pasar y frenar en seco. La luz amarilla crea un tercer momento: «todavía no decidas, mira mejor». En el banco, el amarillo es pedirle algo más a la persona: que confirme desde su app, que escriba un código, que conteste una llamada. La duda no la resuelve el motor: la resuelve una prueba.

Los tres colores tienen nombre técnico. **Aprobar** (*approve*) deja seguir la operación. **Retar** (*challenge*, o *step-up*, subir un escalón de seguridad) pide una prueba más antes de decidir. **Rechazar** (*decline*) la detiene. Hay un cuarto camino, que no es un color: **revisar después** (*review*), que aprueba la operación y deja una alerta para que una persona la mire.

La analogía se rompe en un punto: el amarillo de la calle dura segundos para todos igual; el reto lo contesta una persona, que puede tardar, equivocarse o no estar.

## La matriz de decisión: puntuación, monto y canal

La **matriz de decisión** (*decision matrix*) es la tabla que dice, para cada combinación de puntuación, canal y situación, qué se hace. No la escribe el modelo: la escribe el negocio. En Banco Ejemplo, la dueña es **Maritza Colmenares**, gerenta de prevención de fraude.

En mayo de 2028, la matriz para tarjeta es esta:

| Canal | Aprobar | Retar | Rechazar |
|---|---|---|---|
| Compra en línea (**tarjeta no presente**, *card not present*) | menos de 600 | 600 a 849 | 850 o más |
| Compra con chip en una tienda (**tarjeta presente**, *card present*) | menos de 900 | no se reta | 900 o más |

*Diagrama: **Los mismos puntos, dos respuestas.** La barra de arriba es la compra en línea y la de abajo, la compra con chip. El televisor de Patricia (712) cae en la franja amarilla de arriba; si la misma puntuación saliera de una compra con chip, se aprobaría.* ([ver el diagrama](https://aaramirez.github.io/antifraude/07-la-decision.html#07-diagrama-1))

¿Por qué con el chip no se reta? Porque el chip ya es una prueba fuerte (firma cada compra, ver [Banca, cap. 12](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html)) y en el mostrador no hay forma cómoda de pedir otra: la fila espera. Por eso el corte de rechazo sube a 900.

**El canal** cambia mucho más que el número: en otros canales las tres palabras significan cosas distintas.

| Canal | Lo que suele ser «retar» | Lo que suele ser «rechazar» |
|---|---|---|
| Pago inmediato (PagoAhora) | aviso que explica el riesgo, confirmación y pausa | no enviar |
| Inicio de sesión | pedir un factor más | bloquear la sesión |
| Apertura de cuenta | pedir otro documento o una videollamada | no abrir |

No asumas que un 884 en una transferencia y un 884 en una compra llevan a la misma acción: cada canal tiene sus cortes, y los de PagoAhora y de la app los verás en los capítulos [11](https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html) y [12](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html).

¿Y el **monto**? En Centinela entra por dos puertas: es una de las variables que mueven la puntuación (el televisor de 640,00 pesa justo por ser grande para Patricia) y aparece en reglas duras encima de la matriz (por ejemplo, el **modo degradado**, *degraded mode*, aprueba hasta 150,00 si el motor no contesta, [cap. 3](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html)). Algunos bancos escriben además cortes distintos por tramo de monto; en una versión **ilustrativa** (no es la de Centinela) se vería así:

| Monto (ejemplo) | Retar desde | Rechazar desde |
|---|---|---|
| menos de 20 | 750 | 920 |
| de 20 a 300 | 600 | 850 |
| más de 300 | 500 | 800 |

La idea es la de siempre: cuanto más hay en juego, menos duda se tolera. El [cap. 8](https://aaramirez.github.io/antifraude/08-falsos-positivos.html) le pone precio a esa idea.

Antes de mirar los números, prueba a ser tú quien pone los cortes.

> **Laboratorio interactivo: Semáforo: mueve los cortes y mira cuántas compras caen en cada color**
>
> Son 10 000 compras simuladas. Mueve los cortes, cambia de canal y el porcentaje de retos que se abandonan. Al final puedes revelar cuáles eran de la banda.
>
> Cada barra es un grupo de compras con puntuación parecida; la altura es cuántas hay (en escala comprimida para que se vean las pocas de la derecha).
>
> Se usa en la página: https://aaramirez.github.io/antifraude/07-la-decision.html#07-lab-1

### Práctica (en la terminal): Aplica la matriz a 10 000 compras

Vas a escribir la matriz como código y contar qué pasa con cada compra, incluido el televisor. En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda este programa como `af07_matriz.py`. Solo usa la biblioteca estándar y no envía nada a la red.

```
# La matriz de decisión sobre 10 000 compras simuladas de Patricia y sus vecinos.
import random
from collections import Counter

random.seed(2028)

# Matriz vigente en mayo de 2028: (retar desde, rechazar desde)
MATRIZ = {
    "en línea": (600, 850),
    "chip": (None, 900),      # con la tarjeta en la mano no se reta
}

def decidir(puntos, canal):
    reto, rechazo = MATRIZ[canal]
    if puntos >= rechazo:
        return "rechazar"
    if reto is not None and puntos >= reto:
        return "retar"
    return "aprobar"

def puntuacion():
    """Casi todo es tranquilo; unas pocas operaciones salen altas."""
    tramo = random.choices([(0, 199), (200, 399), (400, 599), (600, 849), (850, 999)],
                           weights=[520, 290, 150, 36, 4])[0]
    return random.randint(*tramo)

def reto(puntos):
    """Cómo termina un reto: respuesta, medio de aviso y su costo."""
    medio = "app" if random.random() < 0.96 else "sms"
    costo = 0.02 if medio == "sms" else 0.00
    if random.random() < 0.06:
        return "abandonado", medio, costo
    return "respondido", medio, costo

# El caso de la noche del sábado 20 de mayo
print("Televisor de 640,00 en línea, puntuación 712:", decidir(712, "en línea"))
print("La misma puntuación con chip en la tienda:  ", decidir(712, "chip"))

cuenta = Counter()
medios = Counter()
costo_total = 0.0
for _ in range(10_000):
    canal = "en línea" if random.random() < 0.40 else "chip"
    puntos = puntuacion()
    accion = decidir(puntos, canal)
    cuenta[canal, accion] += 1
    if accion == "retar":
        resultado, medio, costo = reto(puntos)
        cuenta["reto", resultado] += 1
        medios[medio] += 1
        costo_total += costo

for canal in MATRIZ:
    total = sum(n for (c, _), n in cuenta.items() if c == canal)
    print(f"\n{canal}: {total} compras")
    for accion in ("aprobar", "retar", "rechazar"):
        n = cuenta[canal, accion]
        print(f"  {accion:9} {n:5}  ({n / total:.1%})")

retos = cuenta["reto", "respondido"] + cuenta["reto", "abandonado"]
print(f"\nRetos: {retos}, abandonados: {cuenta['reto', 'abandonado']}"
      f" ({cuenta['reto', 'abandonado'] / retos:.1%})")
print(f"Por app: {medios['app']}, por SMS: {medios['sms']}, "
      f"costo de mensajes: {costo_total:.2f}".replace(".", ","))
```

Ejecútalo y después juega con los cortes:

```
python af07_matriz.py
```

1. Baja el corte de reto en línea de 600 a 500 y vuelve a ejecutar.
2. Cambia la línea `"chip"` de `MATRIZ` a `(700, 900)`: ¿qué significaría retar en una tienda?

**Qué observar:** el televisor da `retar` en línea y `aprobar` con chip. De 4 013 compras en línea, 3 833 se aprueban (95,5 %), 170 se retan (4,2 %) y 10 se rechazan (0,2 %); de 5 987 con chip, 22 se rechazan (0,4 %). De los 170 retos se abandonan 8 (4,7 %: el 6 % es un promedio, y con pocos casos se desvía). Los mensajes cuestan 0,10 en total: el costo de un reto no está en el aviso, está en la venta que se cae.

## Retar: autenticación escalonada, código por mensaje, llamada o confirmación en la app

La **autenticación escalonada** (*step-up authentication*) es pedir más pruebas solo cuando el riesgo lo justifica, en vez de pedirlas siempre. Dos formas muy comunes son un **código de un solo uso** (**OTP**, *one-time password*) que llega por **SMS** (*Short Message Service*, servicio de mensajes cortos) y una **aprobación en la app**. El mensaje viaja a la línea del celular, identificada por su **SIM** (*Subscriber Identity Module*, el chip de la línea). Los factores y por qué unos resisten el engaño mejor que otros están en [Banca digital, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html), y el protocolo que lo lleva a las compras en línea, en [Pasarelas de pago, cap. 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html).

Lo que más pesa es que quien contesta sea quien debe contestar. Prueba las dos caras.

> **Laboratorio interactivo: Sigue un reto: contéstalo como la clienta y como la banda**
>
> Elige quién está al otro lado y cómo llega el reto. Piensa qué pasará antes de enviarlo.
>
> Antes de enviar el reto, piensa qué pasará. Luego elige qué hace quien está al otro lado.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/07-la-decision.html#07-lab-2

Estas son las formas habituales y su punto débil.

| Forma de retar | Cómo funciona | Punto débil |
|---|---|---|
| **Código por mensaje** (OTP por SMS) | se envía un número que hay que escribir | llega a quien tenga la línea: SIM duplicada, engaño telefónico |
| **Aprobación en la app** (notificación con huella o rostro) | la clienta ve monto y comercio y confirma con su propio equipo | exige app instalada y señal de datos |
| **Llamada** automática o de una persona | se confirma por voz | lenta y cara; y los estafadores también llaman |
| **Llave de acceso** (*passkey*) | una clave ligada al equipo y al sitio | requiere que el equipo la admita |

El **NIST** (*National Institute of Standards and Technology*, Instituto Nacional de Estándares y Tecnología de Estados Unidos) publica una guía de identidad digital, [SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) (**SP**, *Special Publication*, publicación especial), donde la red telefónica para enviar códigos figura como **autenticador restringido** (*restricted authenticator*) y pide mirar señales como un cambio de SIM antes de usarla. Por eso Banco Ejemplo manda primero la notificación a la app y deja el SMS como respaldo: la notificación cuesta 0,00 y el SMS, **0,02**.

El televisor siguió este camino. La compra en línea se pregunta **antes** de la autorización, con **3-D Secure** (*Three-Domain Secure*, el protocolo de **EMVCo**, la organización de las normas de las tarjetas con chip, **EMV**, iniciales de Europay, Mastercard y Visa): el **ACS** (*Access Control Server*, el servidor del emisor que autentica al comprador, operado por Procesadora Ejemplo) consulta a Centinela, este contesta retar y el ACS pide la aprobación en la app. Después llega la autorización con la prueba adjunta.

*Diagrama: **El reto del televisor.** Las columnas son los participantes y el tiempo baja. La parte ③ y ④ es lo que dura milisegundos; la ⑥, los 40 segundos que se toma Patricia. La tienda nunca ve la huella.* ([ver el diagrama](https://aaramirez.github.io/antifraude/07-la-decision.html#07-diagrama-2))

No todos los pagos admiten preguntar antes. Si un comercio en línea no usa 3-D Secure, la autorización llega sola y en el mensaje de autorización **no hay forma de hacerle una pregunta** a la clienta. Entonces el banco solo puede aprobar o rechazar. En Banco Ejemplo, una compra así cuya puntuación cae en la franja de reto **se rechaza con `05`**: se avisa a la clienta y ella reintenta.

Un reto termina en uno de cuatro finales, y cada uno le enseña algo al motor.

*Diagrama: **Cuatro finales de un reto.** Desde «reto enviado» salen cuatro flechas: aprueba, niega, no contesta o abandona. Debajo de cada final está lo que hace el banco.* ([ver el diagrama](https://aaramirez.github.io/antifraude/07-la-decision.html#07-diagrama-4))

## Rechazar con cuidado: el código de respuesta y lo que ve la clienta

Cuando el motor rechaza, la respuesta viaja al comercio como un **código de respuesta** (*response code*), dos dígitos del mensaje de autorización (**ISO 8583**, el idioma de las tarjetas, de la **ISO**, *International Organization for Standardization*, Organización Internacional de Normalización; campo por campo en [Procesadores, cap. 6](https://aaramirez.github.io/procesadores-de-tarjetas/06-iso-8583-a-fondo.html)). Algunos que ya conoces:

| Código | Significado |
|---|---|
| `00` | aprobada |
| `05` | no aprobar (*do not honor*), sin más detalle |
| `43` | tarjeta robada |
| `59` | sospecha de fraude |
| `61` / `65` | límite de monto o de frecuencia |

La norma tiene un código `59` para «sospecha de fraude», pero Banco Ejemplo **no se lo manda al comercio**: responde `05`. Si dijera «fraude», le daría al atacante una pista para saber qué probar después, y a la clienta un rótulo injusto en la caja.

*Diagrama: **Un rechazo de ida y vuelta.** El comercio solo recibe `05`. La explicación llega por otro canal: la app de la clienta, que además puede decir «sí, fui yo» y dejar pasar un reintento.* ([ver el diagrama](https://aaramirez.github.io/antifraude/07-la-decision.html#07-diagrama-3))

El mensaje a la clienta importa tanto como la decisión:

- **Rápido**: en segundos, por la app, no al día siguiente.
- **Claro y sin acusar**: «Frenamos una compra de 320,00 en una tienda del exterior. ¿Fuiste tú?».
- **Con salida**: un botón «fui yo» y otro «no fui yo», y un teléfono al que llamar.
- **Sin enlaces ni pedidos de claves**: un correo o mensaje con enlace es justo lo que imita un estafador ([Banca digital, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html)).

## Acciones después de decidir: bloquear la tarjeta, avisar, retener o abrir un caso

La respuesta de la autorización se envía en milisegundos. Lo demás se hace por la **vía lenta** (*asynchronous path*, lo que corre después sin que nadie espere), con eventos en una cola:

- **Avisar**: notificación de la compra o del rechazo.
- **Bloquear**: la tarjeta, la sesión o el dispositivo, hasta que se aclare.
- **Retener** (*hold*): dejar un pago pendiente unos minutos u horas; en pagos inmediatos, el dinero todavía no salió.
- **Abrir un caso** (*case*): llevar la operación a la cola de una analista ([cap. 9](https://aaramirez.github.io/antifraude/09-casos-y-analistas.html)).

No toda rareza merece una persona: abrir un caso cuesta tiempo, así que solo entran las que pueden mover dinero o delatar un patrón.

*Diagrama: **La decisión y lo que dispara.** Arriba, los tres colores. Abajo, las acciones de la vía lenta, que pueden combinarse. Todo termina en el registro: sin él no se puede explicar ni aprender.* ([ver el diagrama](https://aaramirez.github.io/antifraude/07-la-decision.html#07-diagrama-5))

Cada decisión queda registrada con el evento, las variables que usó, la puntuación, las razones, la acción y la versión de las reglas. Es lo que se muestra cuando la clienta pregunta «¿por qué me rechazaron?» y lo que sirve para probar cambios sin adivinar ([cap. 10](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html)).

## Decidir distinto por segmento: la clienta de siempre, la nueva y la empresa

Dos personas con la misma puntuación no son el mismo riesgo. Un **segmento** (*segment*) es un grupo de clientes al que se le aplica una política propia.

| Segmento | Qué sabe el motor | Cómo se suele decidir (ilustrativo) |
|---|---|---|
| Clienta de siempre | años de historia, equipos conocidos | se le reta menos: su perfil ya explica mucho |
| Clienta nueva | casi nada | cortes más exigentes y límites bajos al principio |
| Empresa | muchos montos grandes, varios usuarios | doble aprobación y límites por rol ([Banca digital, cap. 13](https://aaramirez.github.io/banca-digital/13-banca-para-empresas.html)) |

El peligro está en el sesgo: si la política trata peor a un grupo por dónde vive o cuántos años tiene, eso es un problema de equidad y de regulación, no solo de fraude. La matriz por segmento se revisa como cualquier cambio ([cap. 10](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html)) y lo de equidad está en el curso sobre **IA** (*Artificial Intelligence*, inteligencia artificial) [IA responsable](https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html).

## Cuánto cuesta cada reto: abandono, llamadas al centro de atención y comisiones

El amarillo parece gratis: no frena a nadie. No lo es.

- **Abandono** (*abandonment*): el **6 %** de los retos no se completa. De cada 1 000, 60 ventas se caen, y algunas eran de la clienta honesta.
- **Mensajes**: la notificación cuesta 0,00 y el SMS de respaldo 0,02. Con miles de retos al día, el SMS también se suma.
- **Llamadas**: quien no entiende el reto llama a Contacto Uno, y cada llamada cuesta.
- **Comisiones y servicios**: el proveedor del mensaje y el del servicio de autenticación cobran.
- **Confianza**: una clienta retada en cada compra termina usando otra tarjeta.

El [cap. 8](https://aaramirez.github.io/antifraude/08-falsos-positivos.html) junta todo en un solo precio de **0,40** por reto y lo compara con lo que cuesta un fraude y una falsa alarma.

La matemática que convierte una puntuación en una decisión (cortes, probabilidad de incumplimiento, calibración) está en [Matemática del riesgo financiero, cap. 10](https://aaramirez.github.io/mate-riesgo-financiero/10-scoring-y-validacion.html).

### Práctica (en el navegador): Cómo escribe los tres colores una pasarela del mercado

Abre la documentación pública de Stripe Radar (un ejemplo del mercado; no necesitas cuenta), las páginas sobre [evaluación de riesgo](https://docs.stripe.com/radar/risk-evaluation) y sobre [reglas](https://docs.stripe.com/radar/rules).

1. En la primera, busca el rango de la puntuación de riesgo y desde qué valor se considera «elevado» y «alto».
2. En la segunda, busca una regla que pida 3-D Secure según el nivel de riesgo y el monto.
3. Compara su semáforo con el de Centinela: ¿qué canal o qué dato le falta?

**Qué observar:** a diciembre de 2026 la puntuación iba de 0 a 99, con riesgo elevado desde 65 y alto desde 75; las reglas combinan nivel de riesgo y monto para pedir 3-D Secure o bloquear. La estructura es la de la matriz, con otros números: cada plataforma tiene su escala y su corte, así que un 700 de un sistema no se compara con un 70 de otro.

> **En la práctica.** Cuando una clienta reclama «me rechazaron», la pregunta no es «¿por qué el banco es desconfiado?», sino «¿qué decisión, con qué puntuación, qué razones y qué versión de reglas?». Con eso, atención responde en minutos y el equipo de fraude sabe si hay que ajustar algo.

**Lo que te llevas:** Entre aprobar y rechazar hay un tercer camino: retar, que traslada la duda a una prueba más y cuesta menos que el error.

### Pruébate

- **¿Qué distingue a «retar» de «revisar después»?**
  Respuesta: Retar detiene la operación hasta que la persona pruebe quién es; revisar la deja pasar y crea una alerta para una analista.
- **¿Por qué el televisor de 712 se retó y una compra con chip de 712 se habría aprobado?**
  Respuesta: Porque con chip no se reta y el corte de rechazo es 900: la tarjeta en la mano ya es una prueba.
- **¿Por qué Banco Ejemplo responde `05` y no `59`?**
  Respuesta: Para no revelar la sospecha al comercio ni darle pistas al atacante; la explicación va por la app a la clienta.
- **¿Qué gana la banda si el reto es un código por SMS y duplicó la SIM?**
  Respuesta: Que el código le llega a ella: el SMS prueba que se tiene la línea, no que se es la clienta.
- **¿Qué pasa si un comercio en línea no usa 3-D Secure y Centinela duda?**
  Respuesta: No puede preguntar durante la autorización: si la puntuación cae en la franja de reto, rechaza con `05`, avisa y la clienta reintenta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son el método 3DS y el flujo «sin fricción», y qué datos usan para no retar?
   Pista: busca «EMV 3DS frictionless flow».
2. ¿Cómo falsifica alguien una notificación de aprobación y qué es la «fatiga de notificaciones»?
   Pista: busca «MFA fatigue push bombing».
3. ¿Qué exige la norma de tu país sobre la autenticación de pagos en línea?
   Pista: busca la circular del supervisor bancario sobre banca electrónica.
4. ¿Por qué el SMS viaja sin cifrado de extremo a extremo?
   Pista: busca «SS7 SMS interception».

### Para saber más

- [Pasarelas de pago, cap. 8: 3-D Secure](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html) · el protocolo del reto en línea
- [Banca digital, cap. 4: autenticación fuerte](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html) · factores y sus engaños
- [NIST SP 800-63B: autenticación y ciclo de vida de autenticadores (inglés)](https://pages.nist.gov/800-63-4/sp800-63b.html) · guía oficial
- [Stripe Radar: reglas (inglés)](https://docs.stripe.com/radar/rules) · documentación de ejemplo
- [EMVCo: 3-D Secure (inglés)](https://www.emvco.com/emv-technologies/3-d-secure/) · norma
