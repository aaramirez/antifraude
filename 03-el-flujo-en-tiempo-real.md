---
titulo: "El flujo en tiempo real: evento, enriquecimiento, puntuación y decisión"
curso: "Motores antifraude"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El flujo en tiempo real: evento, enriquecimiento, puntuación y decisión

*Viernes, 19:00:04. Patricia pasa la tarjeta en La Plaza. En los cincuenta milisegundos que le dan, Centinela recibe la compra, le agrega lo que sabe, la puntúa y contesta. Gasta treinta y uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html.

Viernes 25 de febrero de 2028, 19:00:04. Es la hora pico de un viernes: Banco Ejemplo y su procesador llegan a unas **350 transacciones de tarjeta por segundo**. **Patricia** pasa su tarjeta terminada en **0181** por el terminal de **Supermercados La Plaza**, escribe su **PIN** (*Personal Identification Number*, la clave numérica de la tarjeta) y espera dos segundos. Son **73,15** dólares.

Esos dos segundos incluyen el viaje por varias redes. Dentro, una parte muy chica es de **Centinela**: **31 milisegundos**. En ese lapso recibió la compra, le agregó la historia de Patricia, aplicó reglas, calculó una puntuación y contestó: **38** de 999, aprobar. Este capítulo sigue esos 31 milisegundos por dentro, y luego se pregunta qué pasa cuando Centinela no contesta.

## El evento: qué datos trae un pago, una transferencia o un inicio de sesión

> **Imagínalo así.** Un formulario de recepción en una clínica trae lo que el paciente dice al llegar: nombre, motivo, hora. No trae su historia clínica. Con solo el formulario no se puede atender bien, pero sin él no hay nada que atender.

Un **evento** (*event*) es el mensaje que describe algo que está pasando. Viaja como un paquete de datos con nombres y valores, a menudo en **JSON** (*JavaScript Object Notation*, un formato de texto con parejas «nombre: valor»). La compra de Patricia, resumida:

```
{
  "tipo": "compra_tarjeta",
  "id": "evt-20280225-190004-000312",
  "hora": "2028-02-25T19:00:04-04:00",
  "tarjeta": "tkn_4555xxxxxxxx0181",
  "monto_centavos": 7315,
  "moneda": "840",
  "comercio": {"id": "LAPLAZA00000017", "mcc": "5411", "pais": "ZZ"},
  "canal": "presente",
  "lectura": "chip",
  "verificacion": "pin"
}
```

Cada línea dice algo: el **MCC** (*Merchant Category Code*, código de rubro del comercio) `5411` es supermercado; `840` es el código del dólar; los montos van en **centavos enteros** para que no haya errores de redondeo. La tarjeta no viaja con su número completo: se usa un identificador que no sirve fuera del banco. El motor no necesita el número real.

Cada canal trae su propio conjunto:

| Evento | Trae, entre otras cosas | Presupuesto |
|---|---|---|
| Compra con tarjeta | monto, comercio, país, canal, lectura (chip, sin contacto, en línea) | 50 ms |
| Transferencia por PagoAhora | monto, cuenta y alias destino, dispositivo, sesión | 150 ms |
| Inicio de sesión | usuario, dispositivo, red, hora, método de entrada | 100 ms |

El mensaje de tarjeta campo por campo (los campos numerados de ISO 8583) está en [Procesadores de tarjetas, cap. 6](https://aaramirez.github.io/procesadores-de-tarjetas/06-iso-8583-a-fondo.html).

*Diagrama: **La compra de 73,15, de punta a punta.** Las columnas son los participantes y el tiempo baja. Las tres flechas que salen de Centinela hacia sí mismo son su trabajo interno: reglas, modelo y decisión. Los milisegundos entre paréntesis suman 31.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-1))

## Enriquecer: cliente, cuenta, dispositivo, comercio, ubicación e historia

El evento dice qué pasó, no si es raro. Para saberlo hay que **enriquecerlo** (*enrichment*): pegarle datos que ya se tienen.

- **Cliente y cuenta**: cuánto suele gastar, en qué comercios, a qué horas.
- **Dispositivo**: si ya se vio antes (en una compra presente, casi no aplica).
- **Comercio**: su rubro, cuántos reclamos recibió hace poco, si está en una **lista negra** (*blocklist*, los bloqueados).
- **Ubicación**: a qué distancia está del último pago en persona.
- **Historia reciente**: cuántas compras hizo la tarjeta en los últimos diez minutos.

Esto no se calcula en el momento leyendo años de movimientos: se deja calculado por adelantado en un **almacén de variables** (*feature store*). Cuando llega la compra, se leen unos pocos valores ya listos. Cómo se construyen esos perfiles es el tema del capítulo 5.

*Diagrama: **El evento engorda.** Arriba, lo que llega del comercio; en el medio, las tres consultas que se piden a la vez (perfil, comercio y listas); debajo del perfil, la distancia, que lo necesita; abajo, el evento listo para puntuar.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-2))

Varias consultas pueden hacerse **en paralelo** (a la vez) cuando no dependen entre sí. Para la compra de Patricia, el enriquecimiento gastó **14 ms**: tres lecturas simultáneas (perfil, comercio y listas), de las que la más lenta tardó 8 ms, y después una, la distancia, que necesita el perfil y tardó 6.

## El presupuesto de milisegundos: cuánto tiempo le dan al motor y en qué se gasta

> **Imagínalo así.** Tienes un minuto para salir de casa. Buscar las llaves, los zapatos, el paraguas y el teléfono cabe si los tienes a mano; si cada cosa está en otra habitación y vas una por una, no. No se trata de correr: se trata de qué pides y en qué orden.

El **presupuesto de latencia** (*latency budget*) es el tiempo máximo que puede gastar una pieza. La **latencia** (*latency*) es lo que tarda en contestar. Centinela tiene 50 ms para tarjetas y, en esta compra, los repartió así:

| Paso | ms |
|---|---|
| Recepción y lectura del evento | 2 |
| Enriquecimiento | 14 |
| Reglas | 6 |
| Modelo | 7 |
| Decisión y registro | 2 |
| **Total** | **31** |

*Diagrama: **31 de 50.** El ancho de cada bloque es su tiempo. El margen de 19 ms no es desperdicio: es lo que permite que un día malo, o un pago complicado, todavía llegue.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-3))

Fuera de Centinela hay otros relojes. La red internacional espera a Procesadora Ejemplo **4 segundos**, y la procesadora tiene su propio reparto, con el antifraude como su porción más grande; está contado en [Procesadores de tarjetas, cap. 7](https://aaramirez.github.io/procesadores-de-tarjetas/07-la-autorizacion-paso-a-paso.html).

### El p99: la mayoría no es todos

El tiempo típico engaña. Si el motor contesta en 31 ms casi siempre pero uno de cada cien pagos tarda 70, en un viernes con 350 compras por segundo eso son **tres o cuatro personas cada segundo** esperando de más. Por eso se mide el **percentil 99** (*99th percentile*, **p99**): el tiempo que cumplen 99 de cada 100. En la primera práctica, con un reparto como el de arriba y variación al azar, el típico (**p50**, la mitad tarda menos) es de unos 33 ms y el p99 roza los 48.

Cuantos más datos pides a la vez, más probable es que uno llegue tarde y arrastre a todo el pago. El artículo [«The Tail at Scale»](https://research.google/pubs/the-tail-at-scale/) (Dean y Barroso, 2013) lo explica. Por eso cada consulta nueva tiene que ganarse su lugar: ¿cuánto fraude detecta por cada milisegundo que cuesta?

> **Laboratorio interactivo: Cronómetro de la autorización**
>
> Sigue un pago consulta por consulta, agrega más enriquecimientos y prueba a pedirlos en paralelo o uno tras otro, hasta pasarte del presupuesto.
>
> Consultas que puedes agregar (cada una tiene un costo en tiempo y un aporte inventado de fraudes detectados de cada 100):
>
> La raya vertical es el límite de 50 ms. Barras: tiempo típico (mediana). El p99 sale de 2 000 pagos simulados con variación.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-lab-1

### Práctica (en la terminal): Mide el p99 de una decisión

En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado, simulas 100 000 decisiones con tiempos que varían al azar.

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af03_presupuesto.py`.

```
# Los 50 milisegundos de una decisión, con tiempos simulados.
import math
import random

random.seed(2028)
PRESUPUESTO = 50

def tarda(mediana):
    """Un tiempo en ms: casi siempre cerca de la mediana y de vez en cuando mucho más."""
    return random.lognormvariate(math.log(mediana), 0.35)

def decision(en_paralelo, extra=0):
    recepcion = tarda(2)
    perfil, comercio, listas = tarda(8), tarda(5), tarda(3)
    primera = max(perfil, comercio, listas) if en_paralelo else perfil + comercio + listas
    viaje = tarda(6)            # necesita el perfil: va después
    reglas, modelo, cierre = tarda(6), tarda(7), tarda(2)
    mas = tarda(extra) if extra else 0
    return recepcion + primera + viaje + reglas + modelo + cierre + mas

def medir(nombre, en_paralelo, extra=0, n=100_000):
    t = sorted(decision(en_paralelo, extra) for _ in range(n))
    tarde = sum(x > PRESUPUESTO for x in t)
    print(f"{nombre:34} p50 {t[n // 2]:5.1f}  p99 {t[n * 99 // 100]:5.1f}  "
          f"fuera de 50 ms: {tarde:6d} de {n}")

medir("lecturas en paralelo", True)
medir("lecturas una tras otra", False)
medir("en paralelo y 1 consulta de 8 ms", True, extra=8)
medir("en paralelo y 1 consulta de 15 ms", True, extra=15)
```

```
python af03_presupuesto.py
```

1. Compara el p50 con el p99 de cada fila.
2. Cambia la consulta de 15 ms por una de 4: ¿cuánto cambia el número de pagos fuera de plazo?

**Qué observar:** en paralelo, p50 32,8 y p99 47,7, con 439 pagos de 100 000 fuera de plazo. Una tras otra, el p99 sube a 56,9 y los pagos tarde a 7 745. Con una consulta de 15 ms más en el camino, el típico todavía cabe (48,5) pero el 42 % de los pagos se pasa. El típico no avisa; el percentil sí.

## Sincrónico o asíncrono: decidir antes de aprobar o revisar después

> **Imagínalo así.** En un aeropuerto, el escáner de la puerta mira la maleta antes de dejarla subir. Si algo pide una investigación larga, se hace en otra sala: nadie detiene la fila de embarque para revisar el historial de tres años.

Una decisión **sincrónica** (*synchronous*) es la que el pago espera: el banco no contesta hasta tenerla. Una tarea **asíncrona** (*asynchronous*) se hace aparte: se deja en una **cola** (*queue*, una fila de mensajes pendientes) y alguien la toma cuando puede.

| Sincrónico (antes de aprobar) | Asíncrono (después) |
|---|---|
| Compra con tarjeta, transferencia antes de enviar, inicio de sesión | Actualizar perfiles y contadores, buscar redes de cuentas, crear casos, avisar a la clienta, revisar operaciones ya aprobadas |
| Tiene milisegundos | Puede tardar segundos, minutos u horas |
| Si falla, el pago se afecta | Si falla, se reintenta |

*Diagrama: **Dos carriles.** El de arriba bloquea la respuesta; el de abajo recibe una copia del evento y trabaja sin que nadie espere en la caja. Lo que descubre abajo cambia lo que verá arriba en la siguiente compra.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-4))

La regla práctica: arriba va solo lo que **cambia la decisión de este pago**. Buscar relaciones entre miles de cuentas es útil, pero tarda, y por eso se calcula abajo y se guarda como una variable que arriba se lee en un milisegundo.

## Si el motor no responde: aprobar por omisión o rechazar por omisión

Martes 14 de marzo de 2028, 10:12. Uno de los tres **nodos** (*nodes*, cada una de las computadoras que forman Centinela) se queda colgado: sigue encendido y contesta al **chequeo de salud** (*health check*, la pregunta periódica «¿estás vivo?»), pero no contesta a las compras. El repartidor de tráfico, el **balanceador** (*load balancer*), sigue mandándole un tercio. Hasta las 10:21, cuando alguien lo saca de la fila, las operaciones que le tocan se pasan del presupuesto.

No contestar no es una opción: el banco tiene que haber decidido de antemano qué hacer. Hay dos respuestas puras y ambas duelen:

- **Aprobar por omisión** (*fail open*, «fallar abierto»): todo pasa. No hay molestia; el fraude entra sin control.
- **Rechazar por omisión** (*fail closed*, «fallar cerrado»): nada pasa. No entra fraude; miles de clientas quedan sin poder pagar.

Banco Ejemplo usa un punto medio, el **modo degradado** (*degraded mode*): reglas mínimas que viven **fuera de Centinela**, en Procesadora Ejemplo para las tarjetas y en el ***switch*** del banco (el programa que enruta los pagos) para PagoAhora, porque de nada sirve un respaldo que depende de lo que se cayó.

| Operación | Regla de respaldo |
|---|---|
| Tarjeta bloqueada o comercio en lista negra | rechazar, sin importar el monto |
| Tarjeta, hasta 150,00 | aprobar |
| Tarjeta presente con chip, más de 150,00 | aprobar |
| Tarjeta no presente, más de 150,00 | rechazar |
| PagoAhora hasta 1 000,00 | enviar |
| PagoAhora de más de 1 000,00 | retener hasta que Centinela vuelva |

*Diagrama: **Tres estados.** El paso 1 lo dispara el tiempo, no que el nodo se apague: el que se colgó el 14 de marzo estaba encendido. El paso 2 no basta para volver a la normalidad: hay que revisar lo que pasó sin puntuar y liberar lo retenido.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-5))

En esos nueve minutos llegaron unas 4 860 compras con tarjeta; **1 620** cayeron en el nodo colgado y pasaron por el respaldo. Por PagoAhora, **540**. La segunda práctica reconstruye el reparto: de las 1 620 tarjetas, 1 488 aprobadas por ser de hasta 150,00, 94 aprobadas por ser presenciales con chip, 25 rechazadas (compras sin tarjeta por más de 150,00) y 13 rechazadas por lista. De los 540 pagos, 529 se enviaron y 11 quedaron retenidos, por 16 853,42. La lección que anotó el equipo: el chequeo de salud debe comprobar que el nodo **decide**, no solo que está encendido.

> **Laboratorio interactivo: El motor se cae**
>
> Elige qué hacer cuando Centinela no contesta, provoca una caída de diez minutos y compara el fraude que entra con las ventas sanas que se pierden.
>
> Con el tope, lo que pasa del monto se aprueba si la tarjeta está presente con chip y se rechaza si no.
>
> 5 400 pagos simulados (9 por segundo). El ataque multiplica por veinte el fraude. No se cuenta lo que se recupera después.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-lab-2

### Práctica (en la terminal): Reconstruye el modo degradado del 14 de marzo

Con el mismo entorno, guarda como `af03_degradado.py` y ejecútalo.

```
# El 14-3-2028 de 10:12 a 10:21: lo que decidió el modo degradado. Todo es simulado.
import random

random.seed(2028)
TOPE_TARJETA = 15_000       # 150,00 en centavos
TOPE_PAGOAHORA = 100_000    # 1 000,00 en centavos

def monto(mediana_centavos):
    return max(100, round(mediana_centavos * random.lognormvariate(0, 1.1)))

def tarjeta():
    return {"monto": monto(3_200), "presente": random.random() < 0.72,
            "bloqueada": random.random() < 0.004}

def regla_de_respaldo(op):
    if op["bloqueada"]:
        return "rechazada (lista)"
    if op["monto"] <= TOPE_TARJETA:
        return "aprobada hasta 150,00"
    return "aprobada con chip, sobre 150,00" if op["presente"] else "rechazada no presente"

cuenta = {}
rechazado = 0
for op in (tarjeta() for _ in range(1_620)):
    r = regla_de_respaldo(op)
    cuenta[r] = cuenta.get(r, 0) + 1
    if r == "rechazada no presente":
        rechazado += op["monto"]

envios = [monto(9_000) for _ in range(540)]
retenidos = [m for m in envios if m > TOPE_PAGOAHORA]

print("Tarjetas en modo degradado: 1620")
for nombre, n in sorted(cuenta.items()):
    print(f"  {nombre:34} {n:5d}")
print(f"  ventas no presentes rechazadas: {rechazado / 100:.2f}".replace(".", ","))
print(f"PagoAhora en modo degradado: {len(envios)}")
print(f"  enviadas {len(envios) - len(retenidos)}, retenidas {len(retenidos)} "
      f"({sum(retenidos) / 100:.2f})".replace(".", ","))
```

```
python af03_degradado.py
```

1. Cambia `TOPE_TARJETA` a `5_000` (50,00) y mira cuántas compras se rechazan.
2. Pon `TOPE_PAGOAHORA` en `20_000` y mira cuánto queda retenido.

**Qué observar:** con los topes del banco salen 1 488, 94, 25 y 13 para las tarjetas (las 25 rechazadas suman 6 544,23) y 11 pagos retenidos por 16 853,42. Un tope más bajo frena más compras honestas; uno más alto deja pasar más riesgo. El número correcto no sale de la técnica: lo decide Maritza.

## Por dentro: colas de eventos, almacenes en memoria y réplicas

Para contestar en milisegundos a cientos de pagos por segundo, hacen falta tres piezas de ingeniería:

- **Colas de eventos** (*event streaming*): los eventos se escriben en un registro ordenado y varios programas los leen a su ritmo. Kafka es un ejemplo del mercado. Se divide en **particiones** (*partitions*), trozos que se leen en paralelo; si se reparte por tarjeta, las compras de una misma tarjeta quedan en orden.
- **Almacenes en memoria** (*in-memory stores*): guardan las variables en la memoria del computador y no en el disco, porque la memoria contesta mucho más rápido. Redis es un ejemplo.
- **Réplicas** (*replicas*): una copia de los datos en un **segundo centro de datos**, para que la falla de un lugar no deje a Centinela sin historia.

Un detalle tiene nombre: ¿cuántas decisiones hay en curso a la vez? Por la **ley de Little** (*Little's law*), es la tasa de llegada por el tiempo de cada una: 350 por segundo por 0,031 segundos son unas **11** decisiones simultáneas. Si cada una pasara a tardar medio segundo, serían 175, y ahí empiezan las colas.

*Diagrama: **Por dentro.** El balanceador reparte entre nodos; los nodos leen variables de un almacén en memoria con su réplica; la cola recibe cada evento para lo que se hace después (línea punteada) y alimenta los almacenes.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-6))

Las réplicas y la consistencia entre centros de datos tienen sus propios problemas, que se estudian en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html). Los sistemas que actualizan los contadores conforme llegan los eventos se ven en el capítulo 5.

## Ejemplos del mercado: plataformas de proveedor frente a desarrollos propios

Un banco no suele escribir todo esto desde cero. Hay dos caminos, y muchos combinan ambos.

| Camino | Ejemplos públicos | A favor | En contra |
|---|---|---|---|
| Plataforma de un proveedor | [FICO Falcon](https://www.fico.com/en/products/fico-falcon-fraud-manager), Feedzai, NICE Actimize, SAS Fraud Management, Featurespace | llega con reglas, pantallas y modelos aprendidos de muchos bancos | depende del proveedor y de sus tiempos |
| Desarrollo propio | colas y almacenes como Kafka, [Flink](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/) y [Redis](https://redis.io/docs/latest/develop/data-types/sorted-sets/) | se ajusta a los datos y al banco | hay que mantenerlo y operarlo día y noche |

**Centinela** está en el medio: es una plataforma de proveedor con reglas del banco y modelos propios de Aurora encima. La puntuación que ofrece la red de tarjetas (por ejemplo, Visa Advanced Authorization o Mastercard Decision Intelligence) es otro servicio de terceros: el banco **emisor** (*issuer*, el que entregó la tarjeta) puede usarla como un dato más.

> **En la práctica.** Si te piden «una consulta más» para el antifraude, pide tres números: cuánto tarda en el p99, cuánto fraude detecta que hoy se escapa y qué hace el motor si esa consulta no contesta. Una consulta a un servicio externo sin tiempo límite puede tumbar a todo el motor el día que ese servicio se ponga lento.

> **Un caso real.** Un banco de la región tuvo una caída de su antifraude con una regla de respaldo escrita años antes para un volumen mucho menor, que nadie había probado. Rechazó casi todo lo que no era presencial y la atención se llenó de llamadas. Desde entonces, prueba el modo degradado a propósito cada pocos meses, en horas de poco movimiento y con un tope que se puede ajustar.

**Lo que te llevas:** La decisión tiene un presupuesto de tiempo fijo; cada dato que se agrega debe ganarse su lugar en esos milisegundos.

### Pruébate

- **¿En qué se gastaron los 31 ms de la compra de 73,15?**
  Respuesta: Recepción 2, enriquecimiento 14, reglas 6, modelo 7, decisión y registro 2.
- **¿Qué mide el p99 y por qué no basta con el tiempo típico?**
  Respuesta: El tiempo que cumplen 99 de cada 100; en un viernes con 350 compras por segundo, el 1 % lento son varias personas cada segundo.
- **¿Qué va en el carril sincrónico y qué en el asíncrono?**
  Respuesta: Arriba, lo que cambia la decisión de ese pago; abajo, perfiles, grafos, casos y avisos.
- **¿Por qué las reglas de respaldo viven fuera de Centinela?**
  Respuesta: Porque si dependieran de Centinela caerían con él.
- **¿Qué falló en el chequeo de salud del 14 de marzo?**
  Respuesta: Comprobaba que el nodo estaba encendido, no que decidiera.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un «fallo gris» (*gray failure*) y por qué es más difícil de detectar que un corte total?
   Pista: busca «gray failure» en sistemas en la nube.
2. ¿Cómo funciona un «cortacircuitos» (*circuit breaker*) entre un sistema y un servicio lento?
   Pista: busca «circuit breaker pattern».
3. ¿Qué pasa con el orden de las compras de una misma tarjeta si cambia el número de particiones?
   Pista: documentación de Apache Kafka.
4. ¿Qué es la «consistencia eventual» y qué efecto puede tener en un contador de compras?
   Pista: busca «eventual consistency».
5. ¿Cuánto tarda la memoria de un computador frente a un disco sólido?
   Pista: busca «latency numbers every programmer should know».

### Para saber más

- [Dean y Barroso: The Tail at Scale (inglés)](https://research.google/pubs/the-tail-at-scale/) · por qué pesa el percentil alto
- [Apache Kafka: documentación (inglés)](https://kafka.apache.org/documentation/) · colas y particiones
- [Google, libro de SRE: sobrecarga (inglés)](https://sre.google/sre-book/handling-overload/) · qué hacer cuando todo llega junto
- [Procesadores de tarjetas, cap. 9: stand-in](https://aaramirez.github.io/procesadores-de-tarjetas/09-stand-in.html) · cuando el que no contesta es el emisor
