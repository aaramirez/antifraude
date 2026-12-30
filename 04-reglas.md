---
titulo: "Reglas: el conocimiento del experto escrito como condiciones"
curso: "Motores antifraude"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/antifraude/04-reglas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Reglas: el conocimiento del experto escrito como condiciones

*Lunes, 08:40. En la pantalla de Odalys suben decenas de compras de un dólar y pico, desde comercios que nadie conoce, con tarjetas de clientas que están en su trabajo. Antes de las diez tiene que haber una regla que las frene.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/04-reglas.html.

Lunes 6 de marzo de 2028, 08:40. **Odalys Montiel**, analista de fraude de Banco Ejemplo, abre su turno y ve algo raro en el tablero: muchas compras de montos entre 1,00 y 4,99, todas **no presentes** (*card not present*, sin la tarjeta en la mano) y en comercios pequeños del exterior. Los números de tarjeta son de Banco Ejemplo. **Los Halcones**, la banda que sigue este curso, están probando cuáles tarjetas de una filtración todavía sirven.

**Centinela**, la plataforma antifraude del banco, las aprueba una por una, porque cada una, mirada sola, es inofensiva. Lo sospechoso es la **repetición**, y eso se le puede decir a la máquina con una sola frase. Odalys la escribe: la regla `R-0418`.

## La analogía de la lista de instrucciones del portero: «si llega de noche y no lo conozco, pregunto»

> **Imagínalo así.** El portero nuevo recibe una hoja con instrucciones: «Si alguien llega después de las diez y no lo conozco, pregunto a quién visita. Si trae un paquete grande, anoto el nombre. Si es la señora del tercero, pasa». La hoja la escribió el portero anterior, con veinte años de oficio. Cualquiera puede leerla, discutirla y cambiarla. Pero con los años la hoja crece: nadie recuerda por qué está «no dejar entrar al repartidor del gas los jueves», y nadie se atreve a borrarlo.

Una **regla** (*rule*) es conocimiento de una persona experta escrito como «si pasa esto, haz aquello». Frente a un modelo (capítulo [6](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html)), tiene tres ventajas y dos defectos:

| Ventaja | Defecto |
|---|---|
| Se entiende: cualquiera lee la condición | La banda la aprende y la bordea |
| Se cambia en minutos | Con cientos de ellas, nadie sabe cuál sobra |
| Se audita: queda quién, cuándo y por qué | Solo ve lo que alguien pensó en escribir |

En Centinela, las reglas y los modelos conviven: el **modelo** (*model*, un programa que aprendió de operaciones pasadas cuánto pesa cada señal) pone una **puntuación** (*score*, un número de riesgo de 0 a 999) y las reglas actúan sobre ella y sobre hechos duros, como «la tarjeta está bloqueada». El reparto se ve en el capítulo [6](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html).

## La anatomía de una regla: condición, umbral, acción y prioridad

> **Imagínalo así.** Una receta de cocina tiene ingredientes, cantidades, pasos y un orden. Si falta la cantidad, cada cocinero hace lo que quiere. Una regla tiene las mismas piezas: qué mira, cuánto, qué hace y en qué turno le toca.

Esta es la regla que escribe Odalys, tal como se guarda en el catálogo de Centinela (formato simplificado y simulado):

```
{
  "id": "R-0418",  "version": 1,  "nombre": "pruebas de tarjeta con montos mínimos",
  "condicion": {
    "canal": "tarjeta_no_presente",
    "monto_menor_que": 5.00,
    "contador": {"clave": "tarjeta", "canal": "tarjeta_no_presente",
                 "ventana_min": 10, "monto_menor_que": 5.00},
    "contador_mayor_que": 3
  },
  "accion": ["rechazar", "bloquear_tarjeta_temporalmente", "avisar_clienta"],
  "prioridad": "alta",
  "duena": "Odalys Montiel",
  "activada": "2028-03-06T09:15:00-04:00",
  "caduca": "2028-09-02"
}
```

Cada parte responde una pregunta:

- **Condición** (*condition*): ¿cuándo aplica? Aquí, compra no presente, de menos de 5,00.
- **Umbral** (*threshold*): ¿cuánto es demasiado? Más de 3 en 10 minutos.
- **Acción** (*action*): ¿qué hace? Rechazar, bloquear la tarjeta temporalmente y avisar. Otras reglas solo **retan** (piden una prueba más), **mandan a revisión** o **suman puntos**.
- **Prioridad** (*priority*): ¿qué turno tiene frente a las demás?
- **Versión, dueña y caducidad** (*version*, *owner*, *expiry*): quién responde por ella y hasta cuándo vale sin que alguien la confirme.

*Diagrama: **Las piezas de `R-0418`.** A la izquierda, lo que mira (la condición y el umbral); en el centro, lo que decide (la acción); a la derecha, quién responde por ella. Sin la columna derecha, una regla es un cartel sin dueño.* ([ver el diagrama](https://aaramirez.github.io/antifraude/04-reglas.html#04-diagrama-1))

## Reglas de velocidad: cuántas veces, cuánto dinero y en qué ventana de tiempo

> **Imagínalo así.** Una persona que toca el timbre una vez es una visita. Si toca cinco veces en dos minutos en cinco puertas, está probando cuál abre. El portero no necesita saber quién es: le basta contar.

Una **regla de velocidad** (*velocity rule*) cuenta. Cuántas compras, cuánto dinero, cuántos comercios distintos o cuántos intentos fallidos hubo en un **intervalo** reciente de una misma **clave**: la tarjeta, el dispositivo, la dirección de red o el comercio. El intervalo es una **ventana deslizante** (*sliding window*): no empieza en punto, sino que siempre termina ahora y mira hacia atrás.

*Diagrama: **La ventana que se mueve.** Cuatro compras de la misma tarjeta. En cada una, la ventana de 10 minutos termina en esa compra y cuenta lo que queda dentro. En la cuarta, el contador llega a 4, que es más de 3: la regla se cumple. La primera compra ya salió de la ventana a las 10:11.* ([ver el diagrama](https://aaramirez.github.io/antifraude/04-reglas.html#04-diagrama-2))

Para contar en milisegundos no se relee la historia. El **almacén en memoria** (*in-memory store*, una base de datos que vive en la memoria del servidor y contesta en milisegundos) de Centinela guarda, por cada tarjeta, las horas de sus últimas compras pequeñas; al llegar una nueva, borra las más viejas que 10 minutos, agrega la nueva y cuenta. Redis, por ejemplo, ofrece los **conjuntos ordenados** (*sorted sets*) para esto, y los **motores de flujo** (*stream processing engines*, programas que procesan cada evento apenas llega) como Apache Flink ofrecen ventanas ya hechas. Muchos productos cuentan en **cubetas** (*buckets*) de unos minutos en vez de guardar cada hora, y entonces la ventana es aproximada: lo verás en la práctica con la documentación de un producto del mercado. Cómo se calcula en flujo se detalla en el capítulo [5](https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html).

El ataque del 6 de marzo fue así: **1 900 intentos** de 1,00 a 4,99 sobre **310 tarjetas** de Banco Ejemplo, entre las 08:00 y las 13:36. Cada compra pasaba por Centinela así:

*Diagrama: **Una prueba de tarjeta frente a `R-0418`.** Las columnas son los participantes y el tiempo baja. ① llega la compra por la red; ② Centinela pide el contador y lo actualiza; ③ evalúa las reglas; ④ responde `05` y bloquea la tarjeta, todo dentro de los 50 milisegundos.* ([ver el diagrama](https://aaramirez.github.io/antifraude/04-reglas.html#04-diagrama-3))

> **Laboratorio interactivo: Editor de reglas: escribe tres reglas sobre un flujo simulado**
>
> Arma hasta tres reglas, en orden de prioridad: la primera que se cumple decide. Antes de pulsar «Probar reglas», apuesta qué regla atrapará más fraude y cuál molestará a más clientas honestas. Los resultados solo aparecen al probar.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/04-reglas.html#04-lab-1

### Práctica (en la terminal): El ataque del 6 de marzo, con y sin la regla

En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado. El programa usa solo la biblioteca estándar y genera sus propios datos.

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af04_reglas.py`.

```
# El ataque del 6-3-2028 con y sin la regla R-0418. Todo es simulado.
import random
from collections import deque
from datetime import datetime, timedelta

random.seed(2028)
TARJETAS, INTENTOS = 310, 1900
INICIO = datetime(2028, 3, 6, 8, 0)
ACTIVA = datetime(2028, 3, 6, 9, 15)        # cuando entra R-0418

def generar_ataque():
    """1 900 intentos de 1,00 a 4,99 sobre 310 tarjetas."""
    cuantos = [6] * TARJETAS
    for i in range(INTENTOS - sum(cuantos)):
        cuantos[i] += 1
    for _ in range(600):                      # reparte desigual, sin cambiar el total
        a, b = random.sample(range(TARJETAS), 2)
        if cuantos[a] > 3 and cuantos[b] < 10:
            cuantos[a] -= 1
            cuantos[b] += 1
    eventos = []
    for tarjeta, n in enumerate(cuantos):
        t = INICIO + timedelta(seconds=random.randrange(5 * 3600))
        lenta = random.random() < 0.25        # la banda espacia parte de sus pruebas
        for _ in range(n):
            monto = random.randrange(100, 500)    # centavos
            eventos.append((t, tarjeta, monto))
            t += timedelta(seconds=random.randrange(240, 480) if lenta
                           else random.randrange(20, 90))
    return sorted(eventos)

def aplicar(eventos, desde, mas_de=3, ventana=timedelta(minutes=10)):
    recientes, bloqueadas = {}, set()
    pasan_antes = pasan_despues = rechazados = 0
    for t, tarjeta, monto in eventos:
        cola = recientes.setdefault(tarjeta, deque())
        cola.append(t)
        while t - cola[0] > ventana:
            cola.popleft()
        if t >= desde:
            if tarjeta in bloqueadas or (monto < 500 and len(cola) > mas_de):
                bloqueadas.add(tarjeta)
                rechazados += 1
                continue
            pasan_despues += 1
        else:
            pasan_antes += 1
    return pasan_antes, pasan_despues, rechazados, len(bloqueadas)

ataque = generar_ataque()
print(f"Ataque: {len(ataque)} intentos sobre {len({e[1] for e in ataque})} tarjetas")
print(f"Primer intento {ataque[0][0]:%H:%M} · último {ataque[-1][0]:%H:%M}")
antes, despues, rech, bloq = aplicar(ataque, ACTIVA)
print(f"\nR-0418 activa desde las {ACTIVA:%H:%M}")
print(f"  antes de la regla pasaron {antes}")
print(f"  después llegaron {despues + rech}: pasaron {despues}, rechazados {rech}")
print(f"  tarjetas bloqueadas: {bloq}")
a, d, r, b = aplicar(ataque, INICIO)
print(f"\nSi R-0418 hubiera estado desde el primer intento:")
print(f"  pasarían {a + d} y se rechazarían {r}; {b} tarjetas bloqueadas")
```

Ejecútalo:

```
python af04_reglas.py
```

1. Antes de ejecutar, apuesta: ¿qué parte de los intentos posteriores a las 09:15 rechazará la regla?
2. Cambia `ACTIVA` a las 08:30 y luego a las 11:00 y mira cómo cambia el total que pasa.
3. Cambia `mas_de=3` por `mas_de=2` en la definición de `aplicar`.

**Qué observar:** antes de las 09:15 pasaron **408** intentos. Después llegaron 1 492: la regla dejó pasar **945** y rechazó **547**, y bloqueó **165** tarjetas. Aun estando desde el primer intento, pasarían 1 195: las primeras 3 compras de cada tarjeta siempre pasan, y la banda espacia parte de sus pruebas más de lo que la ventana alcanza a ver. La regla no evita la prueba; lo que logra es que las tarjetas bloqueadas ya no sirvan para la compra grande que venía después. Las 310 tarjetas están comprometidas: por eso Odalys pide además reponerlas todas.

## Listas negras, listas blancas y listas de vigilancia

> **Imagínalo así.** El portero tiene tres papeles pegados junto a la puerta: «a estos no», «a estos siempre» y «a estos, míralos bien». Los tres son listas y los tres caducan: el repartidor vetado en 2024 puede haber cambiado de empresa.

- **Lista negra** (*blocklist*): lo que se rechaza siempre. Una tarjeta reportada robada, un comercio confirmado como fraudulento, una cuenta mula.
- **Lista blanca** (*allowlist*): lo que se aprueba sin más preguntas, o sin ciertas reglas. Un comercio donde la clienta compra cada mes. Es la lista más peligrosa: un fraude que logra entrar en ella pasa sin que nadie lo mire.
- **Lista de vigilancia** (*watchlist*): no decide; suma puntos o manda a revisión. Un comercio con dos reclamos esta semana.

Las listas cambian mucho más rápido que las reglas: cada caso confirmado puede agregar un elemento. Por eso viven en el almacén en memoria, con **fecha, motivo, autor y vencimiento**, y la regla solo pregunta si el dato está. Un producto del mercado como Stripe Radar, por ejemplo, permite crear listas y usarlas dentro de sus reglas. El **modo degradado** (*degraded mode*, cómo se decide cuando Centinela no contesta a tiempo) del capítulo [3](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html) se apoya en las dos listas más simples: tarjeta bloqueada y comercio en lista negra.

## El orden y el choque entre reglas: cuál gana cuando dos se contradicen

> **Imagínalo así.** Dos instrucciones: «la señora del tercero pasa siempre» y «a quien llegue sin documento, no lo dejes entrar». La señora llega sin documento. Alguien tuvo que decidir de antemano cuál pesa más, y si nadie lo hizo, decide el azar del turno.

Cuando dos reglas se cumplen con respuestas distintas, hay que tener un **orden**. Hay varias maneras comunes:

1. **La primera que se cumple gana**, en orden de prioridad. Simple y predecible; una regla mal puesta tapa a las demás.
2. **La más severa gana** (rechazar antes que retar, retar antes que aprobar). Segura, pero una lista blanca deja de servir.
3. **Por capas** (*layers*): primero los hechos duros (tarjeta bloqueada), después las excepciones, después las reglas de velocidad y al final la puntuación del modelo. Es lo habitual.

Los productos del mercado documentan su propio orden: por ejemplo, el manual de reglas de Stripe Radar dice que las reglas de «permitir» se evalúan antes que las de «bloquear», y las de «revisar» al final. Antes de usar un motor, hay que leer cómo resuelve el choque.

*Diagrama: **Las capas de una decisión.** La operación baja por las capas en orden; en cuanto una responde, se detiene. Los hechos duros van primero porque ninguna excepción debe levantar una tarjeta robada.* ([ver el diagrama](https://aaramirez.github.io/antifraude/04-reglas.html#04-diagrama-4))

> **Laboratorio interactivo: Choque de reglas: ordénalas hasta que la decisión sea la que quieres**
>
> Cuatro reglas que se contradicen y cinco operaciones con la respuesta que el banco quiere para cada una. Sube y baja las reglas hasta que las cinco coincidan.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/04-reglas.html#04-lab-3

## Probar antes de activar: correr la regla sobre el historial y medir su efecto

> **Imagínalo así.** Antes de cambiar la hoja del portero, se revisa el cuaderno de visitas del mes: con la instrucción nueva, ¿a cuántos habríamos parado? Si el número incluye a media cuadra de vecinos, se reescribe.

Esa prueba se llama **simulación retrospectiva** (*backtesting*): se corre la regla sobre las operaciones pasadas, con su etiqueta, y se cuenta a quién habría atrapado y a quién habría molestado. Sirve para elegir el umbral antes de activar. Sus trampas (usar datos que no estaban disponibles en ese momento, o medir con etiquetas todavía incompletas) se ven en el capítulo [10](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html).

Odalys no tiene una semana: el ataque está en curso. Corre la simulación en minutos sobre el último mes y activa con aprobación de **Maritza Colmenares**, gerenta de prevención de fraude. El camino normal, con una semana en **silencio** (*shadow mode*: la regla corre y se anota, pero no decide) antes de activarla, es el del capítulo [10](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html).

> **Laboratorio interactivo: Simulación sobre el historial: elige el umbral antes de activar**
>
> El último mes de compras pequeñas, simulado, con las pruebas de tarjeta ya identificadas. Cambia el número, la ventana y el monto, pulsa «Simular» y compara tus intentos en la tabla.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/04-reglas.html#04-lab-2

### Práctica (en la terminal): ¿Qué habría hecho la regla el mes pasado?

En la carpeta `antifraude`, con el entorno activado. Guarda como `af04_historial.py`. Las compras honestas incluyen juegos y aplicaciones que cobran varias microcompras seguidas.

```
# Probar R-0418 sobre el último mes (5-2 al 5-3-2028) antes de activarla. Simulado.
import random
from datetime import datetime, timedelta

random.seed(2028)
DESDE = datetime(2028, 2, 5)

def sesion(tarjeta, n, hueco, fraude):
    """n compras menores de 5,00 seguidas, con 'hueco' segundos en promedio."""
    t = DESDE + timedelta(seconds=random.randrange(30 * 86400))
    for _ in range(n):
        yield (t, tarjeta, fraude)
        t += timedelta(seconds=random.randrange(hueco // 2, hueco * 3 // 2))

eventos = []
for tarjeta in range(20000):                  # clientes honestos
    azar = random.random()
    if azar < 0.004:                          # juegos y aplicaciones con microcompras
        eventos += sesion(tarjeta, random.randint(4, 8), 120, False)
    elif azar < 0.03:
        eventos += sesion(tarjeta, random.randint(2, 3), 300, False)
    else:
        eventos += sesion(tarjeta, 1, 2, False)
for k in range(45):                           # pruebas de tarjeta del mes
    eventos += sesion(100000 + k, random.randint(3, 9), random.choice([45, 45, 45, 360]), True)
eventos.sort()

def probar(mas_de, minutos):
    recientes, marcadas = {}, {}
    for t, tarjeta, fraude in eventos:
        cola = [x for x in recientes.get(tarjeta, []) if t - x <= timedelta(minutes=minutos)]
        cola.append(t)
        recientes[tarjeta] = cola
        if len(cola) > mas_de:
            marcadas[tarjeta] = fraude
    fraudes = sum(marcadas.values())
    return fraudes, len(marcadas) - fraudes

print(f"{len(eventos)} compras menores de 5,00 en 30 días; 45 tarjetas probadas por la banda")
print(f"{'regla':<22}{'tarjetas de la banda':>22}{'clientas honestas':>19}")
for minutos in (5, 10, 60):
    for mas_de in (2, 3, 4, 5):
        f, h = probar(mas_de, minutos)
        print(f"más de {mas_de} en {minutos:>2} min   {f:>18} de 45{h:>19}")
```

Ejecútalo:

```
python af04_historial.py
```

1. Busca en la tabla la fila de `R-0418` (más de 3 en 10 minutos).
2. Compara con «más de 4 en 5 minutos».
3. Si tuvieras que dar una regla que no toque a ninguna clienta honesta, ¿cuál sería y qué perderías?

**Qué observar:** en el mes simulado, la regla de Odalys habría atrapado **24 de las 45** tarjetas probadas por la banda y tocado a **92** clientas honestas, unas tres al día. «Más de 4 en 5 minutos» casi no pierde fraude (23) y no toca a ninguna, porque las microcompras de los juegos van más espaciadas. Con 60 minutos se atrapa más (38 de 45), pero vuelven las 92 honestas. La mejor regla de ayer no es la mejor de mañana: la banda cambia de ritmo en cuanto la nota.

Odalys activa `R-0418` tal como la escribió: en pleno ataque prefiere molestar a unas pocas, con un bloqueo temporal que se levanta desde la app, a dejar que las 310 sigan probándose. Semanas después propondrá una segunda versión con una excepción para los comercios donde la tarjeta ya compraba antes.

## Versiones, dueños y fecha de caducidad: el jardín de reglas que hay que podar

> **Imagínalo así.** Un jardín que nadie poda no se vuelve más útil con más plantas. Las ramas viejas tapan la luz a las nuevas y nadie recuerda quién plantó cuál.

Cada regla nace para un fraude concreto, y el fraude cambia. Sin mantenimiento, las reglas viejas siguen molestando mientras ya no atrapan nada. Por eso cada regla tiene:

- **versión** (*version*): un cambio no borra la anterior; se puede volver atrás;
- **dueña o dueño**: una persona con nombre que responde por lo que hace;
- **fecha de caducidad**: si nadie la renueva, se apaga sola. `R-0418` caduca a los 180 días, el **2 de septiembre de 2028**;
- **registro de efecto**: cuántas veces disparó, cuánto fraude detuvo, a cuántas clientas molestó.

*Diagrama: **La vida de una regla.** Se escribe, se prueba con el historial, normalmente pasa un tiempo en silencio y entra a decidir. Desde ahí, en cada revisión se renueva, se corrige con una versión nueva o se retira. El camino punteado es el de urgencia, con la aprobación de la gerenta.* ([ver el diagrama](https://aaramirez.github.io/antifraude/04-reglas.html#04-diagrama-5))

En enero de 2028 Centinela tenía **412 reglas activas**, y alrededor de un tercio no tenía dueño conocido. El lunes 6 de marzo, Maritza abre la poda, con un plan hasta el **30 de junio**: quedarán **260**. Se retiran 152:

| Motivo del retiro | Reglas |
|---|---|
| No disparó ni una vez en 12 meses | 61 |
| Repetida o ya cubierta por otra regla o por el modelo | 54 |
| Molesta más de lo que detiene | 37 |

Las que se quedan reciben un dueño y una fecha. El control de cambios completo (quién propone, quién aprueba y cómo se vuelve atrás) es del capítulo [10](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html).

### Práctica (en el navegador): Lee las reglas de un producto del mercado

Abre la documentación pública de [Stripe Radar sobre el lenguaje de sus reglas](https://docs.stripe.com/radar/rules/reference) (Stripe es un ejemplo del mercado; no necesitas cuenta).

1. Busca el orden en que se evalúan las reglas según su acción.
2. Busca la sección de reglas de velocidad (*velocity rules*) y la línea sobre las cubetas de una ventana de una hora.
3. Escribe en papel cómo sería `R-0418` en ese lenguaje y qué le faltaría.

**Qué observar:** las acciones tienen un orden fijo (las de permitir antes que las de bloquear) y, dentro de la misma acción, no hay orden. Las ventanas cuentan por cubetas, así que «la última hora» puede llegar a 3 900 segundos (una hora y cinco minutos). Una ventana de 10 minutos exactos, como la de `R-0418`, es una decisión de diseño que no todos los productos ofrecen igual.

> **En la práctica.** Cuando una clienta llama porque le bloquearon la tarjeta, la pregunta útil para la persona que la atiende no es «¿fue el motor?», sino «¿qué regla, con qué versión y con qué dueña?». Si la pantalla muestra «`R-0418`, v1, Odalys Montiel», se desbloquea en minutos y la dueña se entera de que su regla molestó.

> **Un caso real.** Un banco mediano de la región descubrió, al hacer inventario, que una de sus reglas rechazaba toda compra en un país del que había salido un fraude años antes. Nadie recordaba haberla creado. Varias personas clientas habían tenido tarjetas frenadas en viajes, sin explicación. La regla se retiró y desde entonces ninguna entra sin dueño ni fecha de caducidad.

**Lo que te llevas:** Una regla es conocimiento explícito: fácil de explicar y de cambiar, pero cada una necesita dueño, prueba y fecha de retiro.

### Pruébate

- **¿Cuáles son las cuatro piezas básicas de una regla?**
  Respuesta: Condición, umbral, acción y prioridad (más versión, dueña y caducidad para gobernarla).
- **¿Por qué una compra de 1,00 aislada no dispara `R-0418`?**
  Respuesta: Porque la regla exige más de 3 compras pequeñas en 10 minutos con la misma tarjeta: una sola no cumple el contador.
- **¿Qué lista es la más peligrosa y por qué?**
  Respuesta: La blanca: lo que entra en ella se aprueba sin mirar, así que un fraude que la logre pasa sin control.
- **Dos reglas se cumplen: una aprueba y otra rechaza. ¿Quién decide?**
  Respuesta: El orden definido de antemano (prioridad o capas). Si no hay, el resultado es impredecible.
- **`R-0418` se activó el 6 de marzo de 2028 y caduca a los 180 días. ¿Qué pasa el 2 de septiembre si nadie la renueva?**
  Respuesta: Se apaga sola.
- **En el ataque, ¿cuántos intentos rechazó la regla y cuántas tarjetas bloqueó?**
  Respuesta: 547 intentos rechazados y 165 tarjetas bloqueadas, después de activarse a las 09:15.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuánta memoria cuesta guardar cada hora en un conjunto ordenado de Redis frente a contar en cubetas?
   Pista: busca «redis sorted set memory usage sliding window counter».
2. ¿Qué es un ataque de enumeración de tarjetas y en qué se diferencia de una prueba de tarjetas con datos robados?
   Pista: busca «card enumeration attack».
3. ¿Qué diferencia hay entre un motor de reglas y una serie de «si» escritos dentro del código de la aplicación?
   Pista: busca «business rules engine».
4. ¿Qué es una tabla de decisión y cuándo es más clara que una lista de reglas?
   Pista: busca «decision table DMN».

### Para saber más

- [Stripe Radar: reglas (inglés)](https://docs.stripe.com/radar/rules) · documentación de ejemplo
- [Stripe Radar: listas (inglés)](https://docs.stripe.com/radar/lists) · documentación de ejemplo
- [Redis: conjuntos ordenados (inglés)](https://redis.io/docs/latest/develop/data-types/sorted-sets/) · documentación
- [Apache Flink: ventanas sobre flujos (inglés)](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/) · documentación
- [Cómo funciona un banco, cap. 23: detección de fraude](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html) · el panorama
- [Pasarelas de pago, cap. 8: 3-D Secure](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html) · otro ataque de prueba de tarjetas
