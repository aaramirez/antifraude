---
titulo: "Perfiles de comportamiento: lo normal de cada cliente"
curso: "Motores antifraude"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Perfiles de comportamiento: lo normal de cada cliente

*Lunes, 11:40 en Madrid. Patricia compra un libro por 21,80 euros. En el banco son las 05:40, el país es nuevo para su tarjeta y el perfil tiene que saber que ella avisó que viajaba.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html.

**Patricia Rojas** vuela el sábado 8 de abril de 2028 a Madrid a ver a su hermano **Agustín**. El miércoles 5 marcó en la app de Banco Ejemplo «viajo a España, del 8 al 22 de abril». El lunes 10, a las 11:40 de allá, paga con su tarjeta **0181** un libro en una librería: **21,80 euros**, que a la tasa de referencia del curso de banca (1,1000 USD por euro) son **23,98 dólares**.

Para Centinela, esa compra tiene dos rarezas: un país que la tarjeta nunca vio y una hora, las **05:40** del banco, en la que Patricia no compra. Para ella es lo más normal del mundo. La diferencia la hace su **perfil**.

## La analogía del vecino que siempre sale a las ocho: lo raro depende de quién es

> **Imagínalo así.** El vecino del segundo sale a las ocho, todos los días, con su maletín. Si una mañana lo ves salir a las tres, te preocupas. El enfermero del tercero, que hace turnos de noche, sale a las tres sin que nadie piense nada. La hora no es rara ni normal: es rara o normal **para él**.

Un **perfil de comportamiento** (*behavioral profile*) es el resumen de lo que una persona, un comercio o un dispositivo suele hacer. No guarda cada operación para releerla: guarda números que la describen. Con esos números, el motor pregunta una sola cosa: ¿**cuánto se aleja** esta operación de lo habitual?

## Del dato a la variable: monto promedio, comercios habituales, horas, países y canales

> **Imagínalo así.** El médico no memoriza cada día de tu vida: anota tu presión habitual, tu peso, si fumas. De esos pocos datos saca que la presión de hoy es alta **para ti**.

Del **dato** (una compra con su monto, comercio, hora y lugar) se saca una **variable** (*feature*): un número o una categoría que resume muchos datos. Estas son algunas de las variables de Patricia, calculadas con sus compras con la tarjeta 0181, que le llegó el miércoles 12 de enero, hasta el 9 de abril: unos 90 días (datos simulados). Lo que se cuenta por tarjeta empieza con la 0181; el perfil de la clienta, en cambio, viene de la 4417 y sigue:

| Variable | Valor de Patricia | Para qué sirve |
|---|---|---|
| Compras al mes con la 0181 | unas 38 | velocidad normal |
| Monto medio | 34,50 | ¿es un monto habitual? |
| Proporción de compras en el país | 92 % | ¿de dónde suele comprar? |
| Hora habitual | 08:00 a 21:00 | ¿a qué hora? |
| Comercios en línea habituales | 3 | ¿conoce ese comercio? |
| Países vistos | su país y comercios del exterior en línea | ¿es un lugar nuevo? |

Otras variables salen del mismo modo: el canal más usado (chip, sin contacto, en línea), el monto mayor de los últimos tres meses, los días desde la primera compra con ese comercio. El motor no decide cuál importa: las guarda en el **almacén de variables** (*feature store*) y las reglas y modelos las consultan dentro de los pocos milisegundos del enriquecimiento (capítulo [3](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html)).

*Diagrama: **El perfil de Patricia, la clienta.** Cada bloque es un grupo de variables. No están las 114 compras, sino lo que dicen de ella. El perfil es **de la clienta**: al cambiar de tarjeta, como en enero, su historia sigue; solo los contadores por tarjeta vuelven a empezar.* ([ver el diagrama](https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html#05-diagrama-1))

> **Laboratorio interactivo: Constructor de perfiles: alimenta un mes de compras y mete una de la banda**
>
> Avanza semana a semana y mira cómo se forman las variables. Después aparece una compra de la banda: antes de pulsar «Comprobar», marca las variables que crees que se van a disparar.
>

>
> Se usa en la página: https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html#05-lab-1

## Ventanas de tiempo: la última hora, el último día, los últimos noventa días

> **Imagínalo así.** Cuando preguntas «¿ha estado llegando tarde?», la respuesta cambia según mires la última semana o el último año. El portero mira las dos: lo de hoy, para lo urgente; lo de meses, para lo habitual.

La misma variable significa cosas distintas según la **ventana** (*window*) en que se calcule:

| Ventana | Ejemplo | Qué caza |
|---|---|---|
| Última hora | compras en la última hora | pruebas de tarjeta, uso apresurado de una tarjeta robada |
| Último día | monto gastado en 24 horas | vaciado de la línea |
| Últimos 90 días | monto medio, horas y países | lo que es normal para ella |

*Diagrama: **Tres ventanas sobre la misma historia.** La línea es el tiempo; las tres ventanas terminan en la operación de ahora. Las cortas reaccionan rápido y olvidan pronto; la larga cambia despacio.* ([ver el diagrama](https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html#05-diagrama-2))

Las ventanas cortas detectan lo que pasa ahora; las largas definen la normalidad. Se guardan por separado, porque cambian a ritmos distintos.

## Perfiles de la clienta, del comercio, del dispositivo y de la cuenta destino

> **Imagínalo así.** En el barrio no solo se conoce a la gente: también se sabe qué tienda cierra temprano, qué moto pasa de noche y a qué casa se le dejan paquetes que nadie recoge.

Centinela mantiene perfiles de cuatro cosas, y cruzarlos dice más que cada uno por separado:

| Perfil de | Variables de ejemplo | Lo raro |
|---|---|---|
| **Clienta** | monto medio, horas, países, comercios | una compra que no se le parece |
| **Comercio** | monto típico, reclamos en 30 días, porcentaje de rechazos | un comercio con reclamos recientes |
| **Dispositivo** | cuántas cuentas lo han usado, desde cuándo se conoce | un teléfono que aparece en muchas cuentas |
| **Cuenta destino** | antigüedad, cuántos le han enviado, cuánto sale y en cuánto tiempo | una cuenta nueva que recibe de muchos y vacía de inmediato |

El cuarto es el que sirve contra las **cuentas mula** (*money mule accounts*, cuentas prestadas o alquiladas para recibir y sacar dinero robado; capítulo [12](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html)) y el tercero contra la **toma de cuenta** (*account takeover*, que un extraño entre en la cuenta de la clienta como si fuera ella; capítulo [11](https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html)). Cómo se ven las relaciones entre ellos como una red está en [Aprendizaje automático, cap. 13](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html).

*Diagrama: **Cuatro perfiles para una compra.** La compra del libro consulta los cuatro: cada uno responde desde su lado. Ninguno decide solo; el motor junta las respuestas.* ([ver el diagrama](https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html#05-diagrama-3))

## Calcular en flujo: actualizar el perfil con cada evento sin releer toda la historia

> **Imagínalo así.** Para saber tu saldo, el banco no suma todos tus movimientos desde que abriste la cuenta: tiene un saldo y le aplica el último. El perfil hace igual con sus números.

El perfil se **actualiza en flujo** (*streaming*): cada evento entra por la **cola de eventos** (*event queue*, la fila donde se anotan las operaciones para procesarlas en orden), un proceso lee el perfil guardado, lo ajusta con ese evento y lo vuelve a guardar. No se relee la historia.

Para el monto medio se usa un **promedio móvil exponencial** (**EWMA**, *exponentially weighted moving average*): la media nueva es una mezcla de la compra nueva y de la media anterior.

$$
m_{\text{nueva}} = \alpha\,x + (1-\alpha)\,m_{\text{anterior}}
$$

Aquí $x$ es el monto de la compra, $m$ la media guardada y $\alpha$ el peso de lo nuevo. Centinela usa $\alpha = 0{,}05$ para los montos de la clienta: la memoria efectiva es de unas $2/\alpha - 1 = 39$ compras, casi un mes de Patricia. Lo viejo pesa cada vez menos, sin tener que borrar nada. La dispersión (cuánto suelen variar los montos) se lleva del mismo modo, con la **varianza** (*variance*, el promedio de las distancias a la media al cuadrado) $v$:

$$
v_{\text{nueva}} = (1-\alpha)\,\bigl(v_{\text{anterior}} + \alpha\,(x-m_{\text{anterior}})^2\bigr)
$$

Con dos números por variable, la media y la varianza, el motor sabe qué es habitual y cuánto suele moverse. La raíz de la varianza es la **desviación típica** (*standard deviation*, cuánto se suele alejar un monto de la media) $s=\sqrt{v}$.

*Diagrama: **Actualizar sin releer.** ① la operación entra por la cola de eventos; ② el proceso de flujo lee el perfil; ③ calcula la media y los contadores nuevos; ④ los guarda en el almacén; ⑤ la siguiente autorización los lee. La cola permite que esto ocurra sin demorar la respuesta a la compra.* ([ver el diagrama](https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html#05-diagrama-4))

Así se hace con un motor de flujo como Apache Flink o con un programa propio sobre Kafka (dos ejemplos del mercado). Hay que cuidar que la variable con la que se entrenó un modelo sea la misma que se calcula en vivo, algo que resuelven los **almacenes de variables** como Feast; el detalle está en [IA en producción, cap. 4](https://aaramirez.github.io/mlops/04-feature-stores.html).

## La clienta nueva sin historia y la que se va de viaje

> **Imagínalo así.** El portero nuevo no sabe nada de la familia que se mudó ayer. Al principio se guía por lo que hacen los demás del edificio; con las semanas, aprende los horarios de cada uno.

Una **clienta nueva** no tiene perfil: se llama **arranque en frío** (*cold start*). Se usa lo que se sabe de clientas parecidas (su tipo de cuenta, su región) como punto de partida y se le da peso a lo propio según crece la historia. Mientras tanto el motor es más prudente: retos, límites más bajos y vigilancia.

El **viaje** es el caso contrario: hay historia, pero de repente deja de servir. Patricia avisó el 5 de abril, y el aviso cambia tres cosas del perfil del 8 al 22:

1. **España** se trata como país habitual.
2. La hora se mira en la hora local de allá, no en la del banco: 11:40 en Madrid es una hora normal aunque en el banco sean las 05:40.
3. Al terminar el viaje, el permiso **caduca solo**.

El aviso no apaga el motor. Un fraude en otro país, o una compra enorme, sigue siendo raro. Y si la clienta no avisa, el motor no la debe castigar sin más: en una compra en línea puede **retar** (pedirle que confirme en la app) en lugar de rechazar; con chip no se reta y solo se rechaza desde 900 puntos (capítulo [7](https://aaramirez.github.io/antifraude/07-la-decision.html)).

> **Laboratorio interactivo: La clienta de viaje: avísale al motor o no**
>
> Ocho compras entre el 8 y el 23 de abril, algunas de Patricia y otras no. Elige si el banco recibió el aviso y pulsa «Evaluar»: ¿qué compras marca como raras cada versión? Antes de pulsar, anota tu apuesta.
>
> Regla de juguete: solo cuenta señales (ninguna: «sin señales»; una: «para mirar»; dos o más: «muy rara»). No es la decisión real: Centinela puntúa y aplica su matriz, y una compra con chip no se reta.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html#05-lab-2

### Práctica (en la terminal): El perfil de Patricia, con dos números por variable

En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado.

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af05_perfil.py`. Los datos son simulados.

```
# El perfil de Patricia en 90 días y tres compras del viaje a Madrid. Simulado.
import math
import random
from collections import Counter
from datetime import datetime, timedelta

random.seed(2028)
ALFA = 0.05                                   # peso de la compra nueva
INICIO = datetime(2028, 1, 12)                # le llega la 0181
FIN = datetime(2028, 4, 10)                   # primera compra en Madrid

def historia():
    n = 114                                   # unas 38 compras al mes
    montos = [random.lognormvariate(3.3, 0.65) for _ in range(n)]
    factor = 34.50 * n / sum(montos)
    compras = []
    for i, m in enumerate(montos):
        dia = INICIO + timedelta(days=random.randrange((FIN - INICIO).days))
        hora = random.choices(range(8, 22), weights=[3, 4, 5, 6, 9, 8, 6, 5, 6, 9, 10, 8, 5, 3])[0]
        cuando = dia.replace(hour=hora, minute=random.randrange(60))
        pais = "ZZ" if i % 13 else "ext"      # 1 de cada 13 compras, en comercios de fuera
        compras.append((cuando, round(m * factor, 2), pais))
    return sorted(compras)

def perfil_en_flujo(compras):
    """Actualiza media, varianza, horas y países con cada compra, sin releer nada."""
    media, var, horas, paises = compras[0][1], 0.0, Counter(), Counter()
    for cuando, monto, pais in compras:
        d = monto - media
        media += ALFA * d
        var = (1 - ALFA) * (var + ALFA * d * d)
        horas[cuando.hour] += 1
        paises[pais] += 1
    return media, var, horas, paises

compras = historia()
media, var, horas, paises = perfil_en_flujo(compras)
total = len(compras)
print(f"{total} compras · media simple {sum(c[1] for c in compras) / total:.2f}")
print(f"media móvil exponencial (alfa={ALFA}) {media:.2f} · desviación típica {math.sqrt(var):.2f}")
print(f"en el país {paises['ZZ'] / total:.0%} · entre las 08:00 y las 21:59 "
      f"{sum(horas.values()) and sum(v for h, v in horas.items() if 8 <= h <= 21) / total:.0%}")
ultimos30 = [c for c in compras if c[0] >= FIN - timedelta(days=30)]
print(f"en los últimos 30 días: {len(ultimos30)} compras por {sum(c[1] for c in ultimos30):.2f}")

def evaluar(nombre, monto, hora_local_alli, hora_del_banco, pais, aviso):
    z = (monto - media) / math.sqrt(var)
    cubre = aviso and pais == "ES"            # el aviso fue para España
    pais_conocido = pais in paises or cubre
    hora = hora_local_alli if cubre else hora_del_banco
    senales = []
    if z > 3:
        senales.append(f"monto muy alto (z={z:.1f}, {monto / media:.1f} veces la media)")
    if not pais_conocido:
        senales.append("país nunca visto")
    if not 8 <= hora <= 21:
        senales.append(f"hora rara ({hora:02d}h)")
    print(f"  {nombre:34} z={z:5.1f}  señales: {', '.join(senales) or 'ninguna'}")

for aviso in (False, True):
    print(f"\n{'Con' if aviso else 'Sin'} aviso de viaje:")
    evaluar("Librería en Madrid, 23,98", 23.98, 11, 5, "ES", aviso)
    evaluar("Cena en Madrid, 46,20", 46.20, 21, 15, "ES", aviso)
    evaluar("Inventada: 410,00 en otro país", 410.00, 4, 22, "XX", aviso)
```

Ejecútalo:

```
python af05_perfil.py
```

1. Compara la media simple con la media móvil: ¿por qué no coinciden?
2. Cambia `ALFA` por 0,3 y mira cuánto cambia la media.
3. Cambia en la compra inventada el monto de 410,00 a 60,00.

**Qué observar:** salen 114 compras con media simple **34,50** y media móvil **32,20**, porque la móvil pesa más las últimas semanas; desviación típica **17,85**; **92 %** en el país. Sin aviso, la librería de Madrid dispara dos señales (país nunca visto y hora rara, las 05h) y la cena, una; con aviso, ninguna. La compra inventada de 410,00 sigue saliendo con `z=21,2`, unas 13 veces la media, avisara o no: el aviso explica el país, no el monto.

## Desviación del perfil: cuánto se aleja esta operación de lo normal de ella

> **Imagínalo así.** Que alguien mida dos metros llama la atención en un salón de clases y no en un equipo de baloncesto. Lo raro es la distancia al grupo al que pertenece, medida en lo que ese grupo suele variar.

Para que la distancia sea comparable, se mide en desviaciones típicas. Es la **puntuación z** (*z-score*):

$$
z = \frac{x - m}{s}
$$

Con la media móvil 32,20 y la desviación 17,85 de la práctica, la librería de 23,98 da $z = -0{,}5$ (normal) y una compra de 410,00 da $z = 21$. No es lo único: también cuentan el **cociente** (cuántas veces la media: 410,00 es 13 veces), si el país o el comercio son **nuevos** (sí o no) y cuántas compras hubo hace poco. El motor combina muchas de estas desviaciones; el modelo del capítulo [6](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html) las pesa.

Los montos tienen una forma muy inclinada (muchos pequeños y pocos grandes), así que en la práctica se suele calcular el $z$ sobre el logaritmo del monto, que la suaviza. Y hay que poner un piso a la desviación: con solo dos compras iguales, $s=0$ y $z$ se dispara sin sentido.

*Diagrama: **Lejos de lo normal.** La curva es el comportamiento habitual de Patricia (simplificado) y las marcas son dos operaciones. La librería cae en el centro; la de 410,00, muy fuera. La distancia se cuenta en desviaciones típicas.* ([ver el diagrama](https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html#05-diagrama-5))

Otros caminos para «lo raro» son aprender la forma normal de los datos sin etiquetas, como el **agrupamiento** (*clustering*, juntar operaciones parecidas para ver cuáles no caen en ningún grupo) o los **autocodificadores** (*autoencoders*, redes que aprenden a copiar lo normal y copian mal lo raro): [Aprendizaje automático, cap. 9](https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html) y [Aprendizaje profundo, cap. 8](https://aaramirez.github.io/aprendizaje-profundo/08-representaciones-y-generacion.html).

> **En la práctica.** El perfil se vuelve viejo y se contamina. Si la banda compra varias veces con una tarjeta y el perfil aprende de esas compras, al cabo de un rato las ve como normales. Por eso muchos sistemas no actualizan la media con operaciones retadas y no confirmadas, y la corrigen cuando llega la etiqueta de fraude.

> **Un caso real.** Un operador de pagos de la región notó que las tarjetas de viajeras frecuentes se bloqueaban en cada salida. Su motor comparaba la hora del comercio extranjero con las horas habituales en la zona del banco, sin convertirla. Bastó calcular la hora local de cada compra antes de compararla para bajar esos bloqueos.

**Lo que te llevas:** Lo sospechoso no es absoluto: es la distancia entre esta operación y lo que esa clienta suele hacer.

### Pruébate

- **¿Por qué el perfil guarda números y no todas las compras?**
  Respuesta: Porque hay que responder en milisegundos y actualizar sin releer la historia.
- **¿Qué hace el peso $\alpha$ en el promedio móvil exponencial?**
  Respuesta: Decide cuánto pesa la compra nueva; con $\alpha$ pequeña la memoria es larga, con $\alpha$ grande, corta.
- **¿Por qué un monto de 410,00 es raro para Patricia y quizá no para otra clienta?**
  Respuesta: Porque su media es 32,20 con desviación 17,85; otra con montos habituales de cientos tendría un $z$ bajo.
- **¿Qué cambia el aviso de viaje y qué no?**
  Respuesta: Cambia el país y la hora habitual durante unas fechas; no cambia que un monto enorme sea raro.
- **¿Qué es el arranque en frío?**
  Respuesta: La situación de una clienta o comercio sin historia: se usan clientas parecidas y más prudencia.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo de Welford y por qué es más estable que sumar cuadrados?
   Pista: busca «Welford online variance».
2. ¿Cómo sabe un filtro de Bloom si un comercio ya se vio sin guardar la lista completa?
   Pista: busca «Bloom filter».
3. ¿Qué es la «fuga de información del futuro» al calcular variables para entrenar un modelo?
   Pista: busca «point in time correct feature join».
4. ¿Qué pide la protección de datos personales sobre los perfiles automatizados?
   Pista: busca «RGPD decisiones automatizadas perfilado».

### Para saber más

- [NIST: cartas de control EWMA (inglés)](https://www.itl.nist.gov/div898/handbook/pmc/section3/pmc324.htm) · manual de estadística
- [Tony Finch: cálculo incremental de media y varianza ponderadas (inglés, PDF)](https://fanf2.user.srcf.net/hermes/doc/antiforgery/stats.pdf) · nota técnica
- [Manual de detección de fraude: transformaciones de variables (inglés)](https://fraud-detection-handbook.github.io/fraud-detection-handbook/Chapter_3_GettingStarted/BaselineFeatureTransformation.html) · libro abierto
- [Feast: almacén de variables de código abierto (inglés)](https://docs.feast.dev/) · documentación
- [Apache Flink: ventanas sobre flujos (inglés)](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/) · documentación
- [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html) · el curso
