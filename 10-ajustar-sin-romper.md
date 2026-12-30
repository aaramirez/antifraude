---
titulo: "Ajustar el motor sin romperlo: pruebas, campeón y retador, gobierno"
curso: "Motores antifraude"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ajustar el motor sin romperlo: pruebas, campeón y retador, gobierno

*Lunes 7 de agosto de 2028. Odalys tiene una regla que promete frenar un fraude nuevo y ganas de encenderla ya. Maritza le pide una semana. Este capítulo muestra por qué ningún cambio entra directo a decidir y cómo se comprueba, con el tráfico real, que un cambio mejora lo que había sin romper nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html.

Lunes 7 de agosto de 2028, 09:00. El 12 de julio, **Odalys Montiel**, analista de fraude de Banco Ejemplo, encontró un dibujo en su cola: tarjetas **recién reemplazadas** usadas para **recargas de saldo de Móvil Ejemplo**. El dinero es poco por operación, pero se repite. Propuso una regla, la `R-0451` ([cap. 9](https://aaramirez.github.io/antifraude/09-casos-y-analistas.html)), y querría encenderla ya.

**Maritza Colmenares**, gerenta de prevención de fraude y dueña de Centinela, el motor del banco, le contesta con una pregunta: «¿Cuántas clientas honestas reemplazaron su tarjeta este mes y recargaron su teléfono?». Odalys no lo sabe. Nadie lo sabe todavía. Por eso la regla no entra hoy a decidir: entra a **mirar**.

La regla propuesta dice: compra en línea, recarga de Móvil Ejemplo, tarjeta reemplazada hace menos de 7 días y monto de 10,00 o más, **retar** (pedir una confirmación en la app). Es la versión 1, de prioridad media.

## La analogía de cambiar el motor de un avión en pleno vuelo

> **Imagínalo así.** Imagina que hay que cambiar un motor de un avión que no puede aterrizar, porque lleva pasajeros y el vuelo no termina nunca. No se saca el motor viejo y se pone el nuevo de golpe. Primero se prueba el nuevo en un banco de pruebas, en tierra. Después se lo cuelga al ala y se lo deja girar sin que empuje: se mide. Luego se le deja empujar un poco, con el viejo listo para hacerse cargo. Solo al final se le confía todo.

El motor antifraude es así: no se puede apagar. Cada minuto decide sobre compras, transferencias y entradas a la app. Un cambio mal hecho tiene dos maneras de doler, y las dos son rápidas:

- **Abre una puerta**: una condición mal escrita deja pasar un fraude que antes se frenaba, y la banda que lo descubre lo repite cientos de veces.
- **Cierra la calle**: una condición demasiado amplia frena a medio país. Si rechaza todas las recargas con tarjetas nuevas, miles de personas se quedan sin saldo un lunes.

La solución es la misma que en el avión: **pasar por etapas**, cada una con su vuelta atrás.

*Diagrama: **El camino de un cambio.** De arriba hacia abajo: la idea, la prueba con el pasado, el modo silencioso, una parte del tráfico y todo el tráfico. Las flechas anaranjadas vuelven atrás: un cambio que no convence regresa a la etapa anterior, y en producción hay un interruptor que quita el cambio en minutos.* ([ver el diagrama](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html#10-diagrama-1))

No todos los cambios recorren las cinco etapas. Agregar un número a una lista de tarjetas reportadas puede ir en minutos; cambiar el modelo que puntúa todas las compras sin tarjeta presente, no.

## Probar con el pasado: simulación retrospectiva y sus trampas

La primera prueba es barata: tomar las operaciones de un mes que ya pasó, aplicarles la regla nueva y mirar qué habría hecho. Se llama **simulación retrospectiva** (*backtest*, prueba contra el pasado). El capítulo [4](https://aaramirez.github.io/antifraude/04-reglas.html) la usa para una regla suelta; aquí importa dónde engaña.

| Trampa | Qué pasa | Cómo se evita |
|---|---|---|
| **Mirar el futuro** (*look-ahead bias*, sesgo por adelantar información) | la prueba usa un dato que en el momento de la compra todavía no existía, como un reclamo que llegó después | reconstruir cada variable con su valor **de ese instante** |
| **Lo que se rechazó no dice nada** (*selection bias*, sesgo de selección) | las compras que el motor viejo frenó no tienen resultado: no se sabe si eran fraude | guardar aparte una pequeña muestra revisada y leer los resultados con esa duda |
| **Etiquetas sin terminar** | el mes pasado todavía no recibió todos los reclamos | esperar la maduración o leer el resultado como mínimo ([cap. 6](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html)) |
| **El adversario se mueve** | la banda cambia de táctica cuando nota que algo la frena | repetir la medición en el tiempo |
| **Reglas que se pisan** | otra regla ya frenaba casi lo mismo | medir lo **adicional**, no el total |

La más dañina es la primera, porque produce resultados preciosos. Un **almacén de variables** (*feature store*) que guarda la historia de cada valor con su fecha permite reconstruirlo; sin eso, la simulación es una ilusión. Esa idea, llamada **corrección en el punto del tiempo** (*point-in-time correctness*), está en [IA en producción, cap. 4](https://aaramirez.github.io/mlops/04-feature-stores.html).

*Diagrama: **Lo que se sabía y lo que se supo.** La compra ocurre el 3 de julio y el motor decide con lo que tiene en ese instante. El reclamo llega cinco semanas después. Una simulación que usa ese reclamo, o que marca un comercio con datos posteriores, se hace trampa a sí misma.* ([ver el diagrama](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html#10-diagrama-2))

### Práctica (en la terminal): Con trampa y sin trampa

En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado. Solo biblioteca estándar.

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af10_retro.py`. El programa inventa un mes de compras en el que cuatro comercios son usados por la banda, y prueba la regla «retar en los comercios con 3 o más reclamos» de dos maneras.

```
# Simulación retrospectiva de una regla: con trampa y sin trampa.
import random
random.seed(2028)

compras = []
for i in range(20000):                       # un mes de compras sin tarjeta presente
    dia = random.randint(1, 30)
    comercio = random.randint(1, 200)
    malo = comercio <= 4                      # 4 comercios usados por la banda
    fraude = random.random() < (0.12 if malo else 0.002)
    # el reclamo llega entre 3 y 60 días después de la compra
    reclamo = dia + random.randint(3, 60) if fraude else None
    compras.append((dia, comercio, fraude, reclamo))

def comercios_marcados(hasta_dia):
    """Comercios con 3 o más reclamos ya recibidos al llegar ese día."""
    cuenta = {}
    for _, comercio, fraude, reclamo in compras:
        if fraude and reclamo < hasta_dia:
            cuenta[comercio] = cuenta.get(comercio, 0) + 1
    return {c for c, n in cuenta.items() if n >= 3}

def medir(nombre, marcados_en):
    retadas = fraudes = 0
    for dia, comercio, fraude, _ in compras:
        if comercio in marcados_en(dia):
            retadas += 1
            fraudes += fraude
    total = sum(c[2] for c in compras)
    print(f"{nombre:34} retadas={retadas:5}  fraudes={fraudes:3} de {total}  "
          f"detección={100 * fraudes / total:5.1f} %")

# trampa: usar todos los reclamos, incluso los que llegaron después
todo = comercios_marcados(10_000)
medir("Con trampa (mira el futuro)", lambda dia: todo)
# honrado: el día de cada compra, solo los reclamos ya recibidos
por_dia = {d: comercios_marcados(d) for d in range(1, 31)}
medir("Sin trampa (solo lo sabido)", por_dia.get)
```

```
# Windows
python af10_retro.py

# macOS y Linux
python3 af10_retro.py
```

1. Antes de correrlo, predice cuánto menos detecta la versión honrada.
2. Cambia el reclamo para que llegue entre 1 y 10 días y compara.

**Qué observar:** con trampa, la regla detiene 57 de 93 fraudes (61,3 %); sin trampa, 5 (5,4 %). La primera cifra es la que se presenta en una reunión; la segunda es la que habría pasado. Cuando los reclamos llegan pronto, la distancia se achica.

## Modo silencioso: la regla nueva que puntúa pero todavía no decide

> **Imagínalo así.** El practicante de la recepción escribe en una libreta, al lado de cada visitante, qué habría hecho él. No abre ni cierra ninguna puerta. A fin de semana se compara su libreta con lo que hizo el portero y con lo que de verdad pasó.

En **modo silencioso** (*silent mode*; en otras partes se llama **modo sombra**, *shadow mode*, como en [Banca, cap. 23](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html)) la regla se ejecuta sobre las operaciones reales, con las variables reales y en el instante real, y **anota** lo que habría hecho. La decisión sigue siendo la de las reglas activas. Como no hay reconstrucción, desaparece la trampa de mirar el futuro.

Hace falta cuidar dos cosas. La primera es el **presupuesto de tiempo**: la regla nueva consume milisegundos aunque no decida, así que conviene calcularla por una copia del evento, fuera del camino de la respuesta. La segunda es que el registro tiene que guardar lo mismo que la decisión real, para poder compararlos operación por operación.

*Diagrama: **Quién decide y quién anota.** El evento ① llega a las reglas activas, que deciden ③ y lo registran ④; una copia ② llega a la regla en silencio, que solo anota ⑤. Semanas después llegan las etiquetas ⑥ y se compara lo real con lo que habría pasado ⑦.* ([ver el diagrama](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html#10-diagrama-3))

Una semana de `R-0451` en silencio (del lunes 7 al domingo 13 de agosto) ya permite discutir. Juega a ser el comité de reglas: elige cómo se escribe la condición, mira lo que se sabe el martes 15 y decide.

> **Laboratorio interactivo: Modo silencioso**
>
> Una semana de `R-0451` sin decidir. Cambia cuántos días cuenta como «recién reemplazada» y el monto mínimo, mira cuántas recargas habría retado, cuántas ya frenaban las reglas de hoy y cuántas quedan sin contacto, y decide antes de ver las etiquetas de 60 días después.
>
> Semana del 7 al 13 de agosto, en silencio: R-0451 solo anota. Elige cómo se escribe la condición y mira lo que se sabe el martes 15 de agosto.
>
> Como comité de reglas, decide:
>
> Se usa en la página: https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html#10-lab-1

El comité de reglas de Banco Ejemplo se reúne los martes. El **martes 15 de agosto** mira la versión propuesta (7 días y 10,00): en una semana habría retado **10** recargas. El equipo había confirmado **4 fraudes** y **5 operaciones legítimas**, y en **1** no logró hablar con la clienta. Las reglas de ese momento ya frenaban 1 de esos fraudes, así que `R-0451` sumaba **3 fraudes** y molestaba a **5** clientas honestas más en la semana. Acierta en menos de la mitad, como anticipó Odalys; con un reto de 0,40 (notificación que se aprueba con la huella), la molestia cuesta poco frente a lo que frena. El comité la aprueba: **pasa a producción ese mismo martes**, con acción de reto y caducidad a los 180 días (11 de febrero de 2029).

Fíjate en lo que el comité **no** sabía. La que quedó sin contacto se cerró como dudosa, no como honesta: contarla como falsa alarma habría castigado a la regla, y contarla como fraude la habría premiado. Una etiqueta dudosa se guarda como dudosa.

## Campeón y retador: dos estrategias sobre una parte del tráfico

El modo silencioso dice qué **habría** frenado algo. No dice qué pasa cuando frena: la clienta que abandona el reto, el ladrón que prueba otra cosa, la llamada al centro de contacto. Para eso hace falta que la estrategia nueva decida de verdad, sobre una porción pequeña. Se llama **campeón y retador** (*champion/challenger*): el **campeón** es lo que hoy decide; el **retador**, lo nuevo.

> **Imagínalo así.** Una panadería quiere probar otra receta de pan. No cambia toda la hornada: durante unas semanas, una de cada diez bandejas sale con la receta nueva, y cuenta cuántas se venden y cuántas vuelven. Las otras nueve siguen como siempre.

Antes del 4 de septiembre, la segunda versión del modelo de compras sin tarjeta presente ya pasó la simulación con el pasado y corrió en silencio. En septiembre de 2028, **Aurora Salcedo**, científica de datos del equipo, pone como retador esa versión, `TNP-2028` v2, contra la v1 en producción desde el 2 de mayo ([cap. 6](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html)). Del lunes 4 al viernes 29 de septiembre, el **10 %** de las tarjetas pasa por el retador.

Dos detalles de tecnología:

- **El reparto es por tarjeta, no por operación.** Se calcula una huella (*hash*) del identificador y se mira en qué tramo cae: la misma clienta siempre queda del mismo lado. Repartir operación por operación mezclaría decisiones de las dos estrategias en la misma persona.
- **Todo lo demás es igual.** Mismas reglas, mismos cortes de la matriz (aprobar por debajo de 640, retar de 640 a 879, rechazar desde 880), mismos datos. Si cambian dos cosas a la vez, no se sabe cuál hizo la diferencia.

*Diagrama: **El repartidor.** Cada compra cae en un lado según la tarjeta: el 90 % la decide el campeón y el 10 %, el retador. Los dos lados se miden con las mismas métricas. La vuelta atrás es bajar el reparto a 0 %.* ([ver el diagrama](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html#10-diagrama-4))

### ¿Cuándo hay datos suficientes?

El fraude es poco, así que el 10 % acumula pocos casos. Una diferencia de tres puntos en una semana puede ser pura suerte. La herramienta es comparar dos proporciones y mirar el **intervalo de confianza** (*confidence interval*), el rango donde razonablemente está la diferencia verdadera:

$$
\text{diferencia} \;\pm\; 1{,}96 \sqrt{\frac{p_c(1-p_c)}{n_c} + \frac{p_r(1-p_r)}{n_r}}
$$

Aquí $p_c$ y $p_r$ son la proporción de fraudes detenidos por el campeón y el retador, y $n_c$ y $n_r$, cuántos fraudes le tocaron a cada uno. Si el rango incluye el cero, todavía no se puede decir quién gana. La teoría de estas pruebas está en [Inferencia estadística, cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html) y [cap. 8](https://aaramirez.github.io/mate-inferencia/08-razon-de-verosimilitudes.html).

Pruébalo: avanza los días, cambia el reparto y declara un ganador cuando creas que puedes.

> **Laboratorio interactivo: Campeón y retador**
>
> Tres escenarios con la verdad oculta. Mueve el porcentaje de tráfico del retador y los días transcurridos, mira cómo se achica el intervalo y declara ganador cuando haya al menos 50 fraudes por lado. Atención: en alguno de los escenarios no hay ninguno.
>
> Cuando creas tener datos suficientes, declara:
>
> Se usa en la página: https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html#10-lab-2

El resultado real de septiembre de 2028, simulado: unas 1 820 000 compras sin tarjeta presente (cerca de 2 600 intentos de fraude), de las cuales el 10 % (182 000) fueron al retador.

| Medida | Campeón (v1) | Retador (v2) |
|---|---|---|
| Fraudes detectados (reclamos llegados al 3-10) | 1 685 de 2 340 (**72,0 %**) | 206 de 260 (**79,2 %**) |
| Clientas honestas retadas o rechazadas | 19,9 por cada 1 000 compras | 19,4 por cada 1 000 compras |
| Fraude que se escapó por cada 100 000 compras | 40,0 | 29,7 |

La diferencia es de **7,2 puntos**, con un intervalo del 95 % entre 2,0 y 12,5: no incluye el cero. El **valor p** (*p-value*), la probabilidad de ver una diferencia así si no hubiera ninguna, ronda 0,013. El retador, además, no molesta más. Hay una sombra: el 3 de octubre las cifras cuentan solo los reclamos que ya llegaron. A 30 días se reclama cerca del 55 % de los fraudes ([cap. 6](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html)) y los que el motor detuvo se conocen antes que los que se le escaparon, así que la detección real de los dos lados será menor que la de la tabla. Como ambos se miden igual y en las mismas semanas, lo que se compara es la **diferencia**. El martes **3 de octubre**, el comité pone la v2 como campeón en todo el tráfico, deja la v1 puntuando en silencio por si hay que volver y agenda confirmar el resultado a fines de noviembre, cuando los reclamos de septiembre hayan tenido cerca de 60 días para llegar.

### Práctica (en la terminal): ¿Es real la diferencia de septiembre?

En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado.

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af10_campeon.py`:

```
# Campeón y retador: ¿es real la diferencia de septiembre?
import math
import random
random.seed(2028)

def comparar(d1, n1, d2, n2):
    """Dos proporciones: diferencia, intervalo del 95 % y valor p."""
    p1, p2 = d1 / n1, d2 / n2
    dif = p2 - p1
    junta = (d1 + d2) / (n1 + n2)
    z = dif / math.sqrt(junta * (1 - junta) * (1 / n1 + 1 / n2))
    p = math.erfc(abs(z) / math.sqrt(2))
    h = 1.96 * math.sqrt(p1 * (1 - p1) / n1 + p2 * (1 - p2) / n2)
    return dif, dif - h, dif + h, p

dif, bajo, alto, p = comparar(1685, 2340, 206, 260)
print(f"Campeón {1685 / 2340:.1%}  Retador {206 / 260:.1%}")
print(f"Diferencia {100 * dif:.1f} puntos (IC 95 %: {100 * bajo:.1f} a {100 * alto:.1f}), p = {p:.3f}")

def detectados(n, tasa):
    return sum(random.random() < tasa for _ in range(n))

N_RETADOR = 260                             # fraudes que le tocan al retador en el mes

def cuantas_veces_gana(tasa_retador, n_retador, repeticiones=2000):
    gana = 0
    for _ in range(repeticiones):
        d1 = detectados(2340, 0.72)
        d2 = detectados(n_retador, tasa_retador)
        d, b, _, _ = comparar(d1, 2340, d2, n_retador)
        gana += b > 0                    # todo el intervalo por encima de cero
    return 100 * gana / repeticiones

print(f"Si el retador es 7 puntos mejor, se ve en el {cuantas_veces_gana(0.79, N_RETADOR):.0f} % de los meses")
print(f"Si fueran iguales, «gana» por azar en el {cuantas_veces_gana(0.72, N_RETADOR):.1f} %")
```

```
# Windows
python af10_campeon.py

# macOS y Linux
python3 af10_campeon.py
```

1. Cambia `N_RETADOR` a `520` (un 20 % de tráfico) y compara. Las tres primeras líneas no cambian: describen lo que pasó.
2. Cambia `repeticiones` a 500 y mira cuánto se mueven los porcentajes.

**Qué observar:** la diferencia sale 7,2 puntos, con intervalo de 2,0 a 12,5 y p de 0,013. Con un 10 % de tráfico, un retador que de verdad es 7 puntos mejor se distingue en cerca de 7 de cada 10 meses, y uno igual «gana» por azar en cerca de 3 de cada 100. Con `N_RETADOR` en 520, el mejor se distingue en cerca de 94 de cada 100 meses y el igual «gana» en menos de 3; con 500 repeticiones, los porcentajes se mueven unos pocos puntos (75 % y 2,0 % con 260). Ver que hay un ganador no basta: también hay que saber cuántas veces la prueba lo habría pasado por alto.

## El control de cambios: quién propone, quién aprueba y cómo se vuelve atrás

Un motor con muchas manos necesita reglas sobre las reglas. El **control de cambios** (*change management*) de Centinela tiene tres papeles y ninguno puede saltarse al otro:

| Paso | Quién | Qué deja escrito |
|---|---|---|
| **Propone** | la analista (Odalys) o la científica (Aurora) | qué cambia, por qué, resultado de las pruebas, cómo se revierte |
| **Aprueba** | la gerenta de fraude (Maritza) en el comité de los martes | decisión, fecha y condiciones |
| **Revisa** | riesgo operacional, un área que no es la que propone | que se haya probado, que exista la vuelta atrás y que se explique a la auditoría |

La **ficha del cambio** viaja con la regla. Así se ve la de `R-0451` (formato simplificado, identificadores ficticios):

```
{
  "regla": "R-0451", "version": 1,
  "condicion": "canal = 'en_linea' AND comercio = 'MOVIL_EJEMPLO_RECARGA' AND dias_desde_reemplazo < 7 AND monto >= 10.00",
  "accion": "retar",
  "propone": "O. Montiel", "aprueba": "M. Colmenares", "revisa": "riesgo operacional",
  "silencio": "2028-08-07 a 2028-08-13",
  "en_produccion": "2028-08-15", "caduca": "2029-02-11",
  "vuelta_atras": "interruptor R-0451 = apagado"
}
```

La **vuelta atrás** (*rollback*) tiene una meta concreta en Banco Ejemplo: **menos de 5 minutos**. Se logra porque la regla y el modelo se activan con un **interruptor de función** (*feature flag*), un dato de configuración que el motor lee sin volver a desplegar el programa, y porque la versión anterior sigue guardada y lista. Cambiar un interruptor es rápido; redactar y desplegar una corrección, no.

Los modelos tienen su propio registro de versiones: qué datos los entrenaron, con qué código, y quién los aprobó. Eso es un **registro de modelos** (*model registry*), de [IA en producción, cap. 6](https://aaramirez.github.io/mlops/06-desplegar-modelos.html). La vigilancia de que las operaciones de hoy se parezcan a las que el modelo aprendió, en [el capítulo de monitoreo](https://aaramirez.github.io/mlops/07-monitoreo.html).

*Diagrama: **Un cambio con nombre y apellido.** ① La propuesta, ② la aprobación pide revisión, ③ vuelven las observaciones, ④ se activa la versión nueva, ⑤ se vigilan las métricas y, si algo va mal, ⑥ se apaga con el interruptor: ⑦ la versión anterior vuelve en menos de 5 minutos.* ([ver el diagrama](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html#10-diagrama-5))

> **Un caso real.** Un operador de pagos de la región suele tener una regla de emergencia: durante un ataque, el equipo de turno puede activar un bloqueo estrecho sin esperar el comité, con la obligación de justificarlo y de que el comité lo confirme o lo quite en la siguiente sesión. La vía rápida existe para no romper el control cuando el fraude corre, y por eso se registra igual que la lenta.

## Gobierno y auditoría: explicar cada decisión, revisar sesgos y guardar la evidencia

Tres meses después de una compra rechazada, una clienta reclama, y alguien pregunta: «¿por qué?». La respuesta no puede ser «porque lo dijo el modelo». El **registro de decisiones** (*decision log*) guarda, junto a cada operación, el evento que llegó, el valor de las variables **en ese momento**, las reglas que dispararon, la versión de cada regla y del modelo, la puntuación, sus razones y la acción.

*Diagrama: **La evidencia de una decisión.** Cinco piezas se guardan juntas y con su hora. Con ellas se puede repetir el cálculo meses después, aunque las reglas y el modelo ya hayan cambiado.* ([ver el diagrama](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html#10-diagrama-6))

Guardar la evidencia choca con otra obligación: los datos personales se guardan solo lo necesario, con acceso limitado y por un plazo definido ([Protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html)). La regla práctica es anotar el plazo al diseñar el registro, no después.

Hay además preguntas de **sesgo** (*bias*): una regla que frena «pagos desde barrios con muchos reclamos» puede castigar a quienes viven allí sin haber hecho nada. Se revisa periódicamente a quién reta y rechaza el motor, por grupo de clientes, y se corrige la condición cuando la diferencia no la explica el riesgo. Cómo se mide, en [IA responsable, cap. 2](https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html), y el gobierno de los sistemas en [el cap. 7](https://aaramirez.github.io/ia-responsable/07-gobierno.html).

Como referencias públicas: el **RGPD** (Reglamento General de Protección de Datos; en inglés **GDPR**, *General Data Protection Regulation*; Reglamento (UE) 2016/679, artículo 22) da a las personas derechos frente a decisiones basadas solo en tratamiento automatizado con efectos importantes. Y el **reglamento europeo de inteligencia artificial** (Reglamento (UE) 2024/1689) trata como de alto riesgo la evaluación de solvencia de las personas, pero **excluye** los sistemas usados para detectar fraude financiero de esa categoría (anexo III). El país de Banco Ejemplo no está en la Unión, pero son los textos que más se citan.

> **En la práctica.** Antes de pedir «encender ya» un cambio, lleva a la reunión cuatro cosas: qué dijo la prueba con el pasado, cuánto habría molestado en silencio, a quién le toca apagarlo si falla y qué número, mirado cada hora, diría que falla. Si falta alguna, el cambio no está listo.

La matemática a fondo del contraste de hipótesis está en los capítulos de Inferencia estadística ya enlazados, y la vigilancia de la **deriva** (*drift*, el cambio de los datos o del fraude con el tiempo) en [IA en producción, cap. 7](https://aaramirez.github.io/mlops/07-monitoreo.html).

**Lo que te llevas:** ningún cambio entra directo a decidir: primero se prueba con el pasado, luego en silencio y después sobre una parte del tráfico.

### Pruébate

- **¿Qué es la trampa de «mirar el futuro» en una simulación retrospectiva?**
  Respuesta: Usar en la prueba un dato que no existía en el instante de la operación, como un reclamo posterior.
- **¿Qué diferencia el modo silencioso de una simulación con el pasado?**
  Respuesta: El silencio corre sobre operaciones reales y en el momento, con las variables que hay; no hay que reconstruir nada.
- **¿Por qué se reparte por tarjeta y no por operación en un campeón y retador?**
  Respuesta: Para que una misma clienta reciba siempre la misma estrategia y no se mezclen los efectos.
- **En el caso, ¿qué hizo el comité con la recarga sin contacto?**
  Respuesta: La dejó como dudosa: no la contó ni como fraude ni como falsa alarma.
- **¿Por qué un intervalo que incluye el cero no permite declarar ganador?**
  Respuesta: Porque la diferencia verdadera podría ser nula o incluso ir al revés.
- **¿Qué permite volver atrás en menos de 5 minutos?**
  Respuesta: Un interruptor de función que el motor lee y la versión anterior guardada.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un despliegue canario (*canary release*) en el desarrollo de software y en qué se parece a un campeón y retador?
   Pista: busca «canary release».
2. ¿Qué significa que una prueba estadística tenga «potencia» del 80 % y cómo se calcula el tamaño de muestra?
   Pista: busca «statistical power sample size two proportions».
3. ¿Qué problema aparece si se mira el resultado todos los días y se detiene la prueba apenas parece ganar?
   Pista: busca «peeking problem A/B testing».
4. ¿Cuánto tiempo exige tu país guardar los registros de operaciones financieras?

### Para saber más

- [Martin Fowler: interruptores de función (inglés)](https://martinfowler.com/articles/feature-toggles.html) · artículo
- [Martin Fowler: despliegue canario (inglés)](https://martinfowler.com/bliki/CanaryRelease.html) · artículo
- [RGPD, Reglamento (UE) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · norma
- [Reglamento (UE) 2024/1689 de inteligencia artificial](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) · norma
- [NIST: marco de gestión de riesgos de IA (inglés)](https://www.nist.gov/itl/ai-risk-management-framework) · referencia
