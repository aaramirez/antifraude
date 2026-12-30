---
titulo: "Falsos positivos y su costo: dónde poner el umbral"
curso: "Motores antifraude"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/antifraude/08-falsos-positivos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Falsos positivos y su costo: dónde poner el umbral

*Lunes por la mañana. En el tablero de junio hay dos columnas que tiran en sentido contrario: el fraude que pasó y las clientas honestas que Centinela frenó. Maritza pide una sola cosa: ponerle precio a cada error.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/08-falsos-positivos.html.

Lunes 3 de julio de 2028, 09:00. **Maritza Colmenares**, gerenta de prevención de fraude, y **Odalys Montiel**, analista del turno de día, miran el tablero de junio. Centinela miró **2,1 millones** de compras sin tarjeta presente. Detuvo tres de cada cuatro intentos de fraude. También rechazó compras de gente honesta.

Odalys dice: «Podemos detener más fraude bajando el corte». Maritza responde: «¿Y cuántas clientas más vamos a molestar? Dime las dos cosas en la misma moneda». Sin un precio para cada error, la discusión no tiene fin.

## La analogía de la alarma de la casa que suena con el gato

> **Imagínalo así.** Instalas una alarma muy sensible. El ladrón no pasa, pero el gato tampoco: suena tres veces por noche, los vecinos se quejan y al mes la apagas. Ahora no detecta nada. Si la haces poco sensible, el gato duerme en paz y el ladrón también entra. Ningún ajuste es perfecto; el bueno es el que menos cuesta, contando las dos molestias.

En un motor antifraude, el «ajuste de sensibilidad» es el **umbral** (*threshold*): la puntuación a partir de la cual se actúa. Subirlo o bajarlo cambia cuántos fraudes pasan y cuántas personas honestas se frenan. No existe el umbral que haga las dos cosas en cero.

## Los cuatro resultados: fraude detenido, fraude escapado, falsa alarma y operación sana aprobada

Toda operación cae en una de cuatro casillas, según dos preguntas: ¿era fraude? y ¿la frenó el motor?

*Diagrama: **Los cuatro resultados.** Arriba, lo que hizo el motor; a la izquierda, lo que era. Las dos casillas «de error» son el fraude escapado y la falsa alarma. Las otras dos son aciertos, y la mayor de todas, con diferencia, es la de la operación sana aprobada.* ([ver el diagrama](https://aaramirez.github.io/antifraude/08-falsos-positivos.html#08-diagrama-1))

Los nombres que verás en inglés y en español: **verdadero positivo** (*true positive*, fraude detenido), **falso negativo** (*false negative*, fraude que se escapa), **falso positivo** (*false positive*, honesta frenada: la **falsa alarma**) y **verdadero negativo** (*true negative*, honesta aprobada). La palabra «positivo» quiere decir «el motor dio la alarma», no que sea algo bueno.

En este capítulo, **frenar** una operación honesta es **rechazarla**; los retos se cuentan aparte.

Las puntuaciones de unas y otras se parecen: la mayoría de las honestas saca muy poco, la mayoría de los fraudes saca mucho, pero hay un tramo en el que se mezclan. El corte no puede separarlas del todo.

*Diagrama: **Dos montañas que se solapan.** La montaña verde son las honestas y la roja, los fraudes (dibujada más alta de lo que es: en la realidad es diminuta). Todo lo que queda a la derecha del corte se frena. La cola verde a la derecha son las falsas alarmas; la parte roja a la izquierda, el fraude que se escapa.* ([ver el diagrama](https://aaramirez.github.io/antifraude/08-falsos-positivos.html#08-diagrama-2))

## Las métricas del negocio: tasa de detección, falsos positivos por fraude y pérdida en puntos básicos

Tres cifras resumen el tablero:

- **Tasa de detección** (*detection rate*): de cada 100 fraudes, cuántos se detienen. En junio: 3 000 intentos, se detienen 2 275: **75,8 %**.
- **Falsos positivos por fraude** (*false positive ratio*): cuántas honestas rechaza el motor por cada fraude que detiene. En junio: 1 580 / 2 275 = **0,69**.
- **Pérdida en puntos básicos** (*basis points*, **pb**, centésimas de punto porcentual: 1 pb es 0,01 %): el dinero perdido por fraude dividido por el volumen. En junio: 85 550 sobre 84,0 millones (2,1 millones de compras a 40 de promedio) = **10,2 pb**.

En todo 2027, las tarjetas de Banco Ejemplo perdieron **2,2 pb** contando todo (1,392 millones sobre 6 360 millones). La compra no presente pierde mucho más que el promedio: es donde se concentra el fraude.

Ojo con las definiciones: distintos equipos llaman «falso positivo» a cosas distintas (rechazadas, retadas o alertadas). Antes de comparar dos cifras, pregunta qué cuenta cada una. Las métricas de clasificación (**precisión**, *precision*; **exhaustividad**, *recall*; curva **ROC**, *Receiver Operating Characteristic*, característica operativa del receptor) a fondo están en [Aprendizaje automático, cap. 5](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html).

> **Imagínalo así.** Es como medir una panadería solo por el pan que no se quemó: puedes llegar a cero quemados no horneando nada. Cualquier métrica sola se puede «ganar» haciendo trampa; por eso se leen juntas.

## El costo de una falsa alarma: la compra perdida, la llamada y la clienta que cambia de tarjeta

Maritza y Odalys acuerdan los precios de junio (cifras simuladas):

| Error | Costo medio | Qué incluye |
|---|---|---|
| Fraude no presente que se escapa | **118,00** | el dinero perdido tras intentar recuperarlo |
| Falsa alarma rechazada | **9,00** | la llamada al centro de contacto (2,00), el margen de la venta perdida y el riesgo de que la clienta deje de usar la tarjeta |
| Un reto (a quien sea) | **0,40** | incluye que el 6 % se abandona |

El segundo número es el más difícil de fijar, porque casi nada de él aparece en una factura. ¿Cuánto vale una clienta que, frenada en la caja, guarda la tarjeta y paga con la de otro banco? Nadie lo sabe con exactitud; se estima, se anota el supuesto y se revisa. Un precio aproximado y escrito es mucho mejor que no tener ninguno.

Otra suposición que hay que declarar: no todo fraude retado se detiene. En la simulación, **10 de cada 100** logran pasar (engaño, SIM duplicada).

## El umbral óptimo: sumar pérdidas y molestias y buscar el mínimo

Con precios, la discusión se vuelve una suma:

> costo del mes = fraudes que escapan × 118,00 + honestas rechazadas × 9,00 + retos × 0,40

Cada corte mueve los sumandos a su manera. Al subir el de reto, crece el fraude que escapa y bajan los retos. Al subir el de rechazo, bajan las falsas alarmas, pero suben los retos (lo que ya no se rechaza pasa a retarse) y un poco el fraude que logra pasar el reto. Como unos costos suben mientras otros bajan, la suma frente al corte de reto tiene forma de U, y su fondo es el que menos cuesta.

*Diagrama: **La curva del costo.** La línea roja es lo que cuesta el fraude que escapa al volverse más permisivo el corte; la amarilla, lo que cuesta la molestia; la azul gruesa, la suma. Es un esquema sin cifras: las tuyas salen del laboratorio.* ([ver el diagrama](https://aaramirez.github.io/antifraude/08-falsos-positivos.html#08-diagrama-3))

Ahora busca tú el mínimo, con los dos cortes de la matriz del [cap. 7](https://aaramirez.github.io/antifraude/07-la-decision.html) (arrancan en 600 y 850).

> **Laboratorio interactivo: Umbral con precio: mueve los cortes y busca el costo más bajo**
>
> Cambia los precios si quieres. Cada vez que mueves un corte dejas un punto en la gráfica. Antes de ver la curva completa, apunta dónde crees que está el mínimo.
>
> La gráfica empieza vacía: cada vez que mueves un corte, dejas un punto. La gráfica solo muestra los puntos del «rechazar desde» actual: si lo mueves, los demás se ocultan hasta que vuelvas a ese valor. Explora y busca el costo más bajo.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/08-falsos-positivos.html#08-lab-1

### Práctica (en la terminal): Busca el mínimo con un programa

Vas a recalcular el mes de junio y a probar todas las parejas de cortes. En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af08_umbral.py`:

```
# Umbral con precio: junio de 2028, tarjeta no presente de Banco Ejemplo (simulado).
OPERACIONES = 2_100_000
MONTO_MEDIO = 40          # dólares por operación, para pasar a puntos básicos
PASA_EL_RETO = 0.10       # de cada 100 fraudes retados, 10 logran pasar

# Cuántas operaciones tienen puntuación igual o mayor que cada corte
CORTES = [0, 200, 400, 520, 600, 640, 700, 780, 850, 880, 920, 1000]
HONESTAS = [2_097_000, 997_000, 437_000, 221_780, 81_780, 41_780,
            17_780, 5_780, 1_580, 680, 320, 0]
FRAUDES = [3000, 2900, 2740, 2560, 2384, 2284, 2074, 1714, 1294, 1084, 724, 0]

def desde(tabla, corte):
    """Operaciones con puntuación >= corte (reparto parejo dentro de cada tramo)."""
    for i in range(len(CORTES) - 1):
        a, b = CORTES[i], CORTES[i + 1]
        if a <= corte <= b:
            return tabla[i] - (tabla[i] - tabla[i + 1]) * (corte - a) // (b - a)
    return 0

def medir(reto, rechazo, perdida=118.00, falsa=9.00, costo_reto=0.40):
    f_rechazados = desde(FRAUDES, rechazo)
    f_retados = desde(FRAUDES, reto) - f_rechazados
    h_rechazadas = desde(HONESTAS, rechazo)
    h_retadas = desde(HONESTAS, reto) - h_rechazadas
    escapan = 3000 - desde(FRAUDES, reto) + PASA_EL_RETO * f_retados
    detenidos = 3000 - escapan
    costo_fraude = escapan * perdida
    costo_falsas = h_rechazadas * falsa
    costo_retos = (h_retadas + f_retados) * costo_reto
    return {
        "escapan": escapan,
        "deteccion": detenidos / 3000,
        "rechazadas": h_rechazadas,
        "retadas": h_retadas,
        "falsas_por_fraude": h_rechazadas / detenidos if detenidos else None,
        "puntos_basicos": costo_fraude / (OPERACIONES * MONTO_MEDIO) * 10_000,
        "costo_fraude": costo_fraude,
        "costo_falsas": costo_falsas,
        "costo_retos": costo_retos,
        "total": costo_fraude + costo_falsas + costo_retos,
    }

def miles(x):
    return f"{x:,.0f}".replace(",", " ")

def informe(nombre, reto, rechazo, **costos):
    m = medir(reto, rechazo, **costos)
    print(f"{nombre}: retar desde {reto}, rechazar desde {rechazo}")
    print(f"  detección {m['deteccion']:.1%}  fraudes que escapan {miles(m['escapan'])}"
          f"  ({m['puntos_basicos']:.1f} puntos básicos)")
    print(f"  honestas rechazadas {miles(m['rechazadas'])} "
          f"({m['falsas_por_fraude']:.2f} por fraude detenido)"
          f"  retadas {miles(m['retadas'])}")
    print(f"  costo: fraude {miles(m['costo_fraude'])} + falsas alarmas "
          f"{miles(m['costo_falsas'])} + retos {miles(m['costo_retos'])}"
          f" = {miles(m['total'])}")
    return m

def mejor(**costos):
    pares = ((r, k) for r in range(300, 1001, 10) for k in range(r, 1001, 10))
    return min(pares, key=lambda p: medir(*p, **costos)["total"])

vieja = informe("Matriz vieja", 600, 850)
reto, rechazo = mejor()
nueva = informe("Mínimo de la búsqueda", reto, rechazo)
print(f"Ahorro del mes: {miles(vieja['total'] - nueva['total'])}")

for texto, costos in [("falsa alarma a 30,00", {"falsa": 30.0}),
                      ("fraude medio de 300,00", {"perdida": 300.0}),
                      ("reto a 2,00", {"costo_reto": 2.0})]:
    r, k = mejor(**costos)
    print(f"Con {texto}: el mínimo está en retar {r}, rechazar {k}")
```

```
python af08_umbral.py
```

1. Compara el mínimo con el que hallaste en el laboratorio.
2. Cambia `PASA_EL_RETO` a 0.30 (el reto protege peor) y mira qué se mueve.

**Qué observar:** la matriz vieja detiene el 75,8 % y cuesta 132 286 al mes. El mínimo de la búsqueda está en retar desde 640 y rechazar desde 880: detiene menos (72,1 %) y cuesta **121 688**, un ahorro de 10 598. Con la falsa alarma a 30,00 el mínimo manda no rechazar nunca (rechazar desde 1 000) y retar; con el fraude a 300,00 vuelve a retar desde 600; con el reto a 2,00, desde 700. El umbral no es del modelo: es de los precios. Con `PASA_EL_RETO` en 0.30, en cambio, los cortes del mínimo no se mueven, pero la detección cae a 64,1 % y el costo sube a 150 008: un reto débil se paga.

El mínimo, con los precios de junio, está en **retar desde 640 y rechazar desde 880**. El lunes 3-7-2028 la matriz cambia a: aprobar por debajo de **640**, retar de **640 a 879** y rechazar desde **880**.

|  | Matriz vieja (600 / 850) | Matriz nueva (640 / 880) |
|---|---|---|
| Detección | 75,8 % | 72,1 % |
| Fraudes que escapan | 725 | 836 |
| Pérdida | 10,2 pb | 11,7 pb |
| Honestas rechazadas | 1 580 | 680 |
| Rechazos falsos por fraude detenido | 0,69 | 0,31 |
| Honestas retadas | 80 200 | 41 100 |
| Fraude + falsas alarmas + retos | 85 550 + 14 220 + 32 516 | 98 648 + 6 120 + 16 920 |
| **Costo total del mes** | **132 286** | **121 688** |

Parece contradictorio: **se detiene menos fraude y se gana dinero**. Se pierden 13 098 más por fraude y se ahorran 8 100 en rechazos y 15 596 en retos. Puedes comprobarlo tramo por tramo. Entre 600 y 640 había 100 fraudes y 40 000 honestas retadas: esos retos costaban 16 040 y evitaban 90 fraudes (10 620). No valían la pena. Entre 850 y 880, pasar de rechazar a retar libera a 900 honestas (ahorro 7 740) y cuesta 2 562 en fraude y retos.

Además, en junio la puntuación ya no estaba **calibrada** (*calibration*: que cada puntaje corresponda a la frecuencia real de fraude) como al entrenar `TNP-2028`. En el [cap. 6](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html), 600 puntos eran 1 fraude por cada 50 legítimas; aquí, entre 600 y 640 había 1 por cada 400, aproximadamente. Esa **deriva** (*drift*) es otra razón para subir el corte, y la versión 2 del modelo, en el [cap. 10](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html), se recalibra.

Fíjate en lo que no dice la tabla: el precio de 9,00 y de 118,00 son estimaciones. Si cambian, el mínimo se mueve, así que el cambio se anuncia con sus supuestos y se vuelve a calcular cada trimestre.

## Medir por valor y no por cantidad: no es lo mismo frenar un café que un televisor

Un fraude no es igual a otro: unos son de pocos dólares y otros de cientos. Antes de seguir leyendo, haz tu apuesta.

> **Laboratorio interactivo: Café o televisor: el mismo umbral, medido de dos formas**
>
> Apuesta cuál de las dos medidas saldrá más alta y mueve el corte.
>
> Muestra ilustrativa: 100 000 compras honestas y 1 000 fraudes. Son de tres tamaños: cafés (6,00 en promedio), compras medias (90,00) y televisores (520,00). Antes de simular, apuesta: con un corte de 700, ¿qué detección saldrá más alta?
>
> Se usa en la página: https://aaramirez.github.io/antifraude/08-falsos-positivos.html#08-lab-2

Un motor que detiene 20 cafés de 5,00 y deja pasar un televisor de 600,00 parece excelente si cuentas operaciones y muy malo si cuentas dinero.

*Diagrama: **Cantidad contra monto.** Cada cuadrado pequeño es un fraude de 5,00; el rectángulo grande, uno de 600,00. La misma decisión da 95 % de detección por cantidad y 14 % por monto.* ([ver el diagrama](https://aaramirez.github.io/antifraude/08-falsos-positivos.html#08-diagrama-4))

Los fraudes pequeños suelen ser **pruebas de tarjeta** (*card testing*, ver [Pasarelas, cap. 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html)): fáciles de reconocer y baratos. Los grandes se disfrazan mejor. Además, si la puntuación es aproximadamente una probabilidad, el criterio natural es el **valor esperado** (*expected value*, el promedio ponderado por la probabilidad): actuar cuando probabilidad × monto supera lo que cuesta molestar. Con 0,1 de probabilidad, 5,00 en juego son 0,50; 600,00 en juego son 60,00. Misma puntuación, decisiones distintas.

## El tablero del motor: qué mira cada mañana el equipo de fraude

Un **tablero** (*dashboard*) es la pantalla con las cifras que se miran a diario. El de Centinela junta negocio y máquina:

- **Negocio**: detección, rechazos falsos por fraude, pérdida en pb, retos y abandono, llamadas de clientes frenados.
- **Máquina**: el tiempo de respuesta en el **percentil 99** (**p99**, el tiempo que solo 1 de cada 100 operaciones supera), los errores y cuántas veces entró el modo degradado.
- **Trabajo**: el tamaño de la cola de alertas y cuánto tardan en cerrarse ([cap. 9](https://aaramirez.github.io/antifraude/09-casos-y-analistas.html)).

*Diagrama: **El tablero de junio.** Son las cifras con la matriz vieja, la que estuvo vigente ese mes. Lee de izquierda a derecha y de arriba abajo, y fíjate en que el costo total es la suma de las tres pérdidas.* ([ver el diagrama](https://aaramirez.github.io/antifraude/08-falsos-positivos.html#08-diagrama-5))

Dos cuidados. Primero, el fraude de junio no está completo el 3 de julio: muchos reclamos llegan semanas después (el 55 % en 30 días, [cap. 6](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html)), así que la cifra de fraude que escapa del último mes siempre sube. Segundo, un promedio esconde: hay que ver el tablero por canal, por categoría de comercio y por segmento de clientes.

La matemática de fijar cortes, con la **discriminación** (*discrimination*, cuánto separa el puntaje a fraudes y honestas) y la calibración de un puntaje, está en [Matemática del riesgo financiero, cap. 10](https://aaramirez.github.io/mate-riesgo-financiero/10-scoring-y-validacion.html); el compromiso entre los dos tipos de error, en [Inferencia estadística, cap. 7](https://aaramirez.github.io/mate-inferencia/07-neyman-pearson.html).

### Práctica (en el navegador): Lee un informe público de fraude con ojos de tablero

Abre el comunicado conjunto de la Autoridad Bancaria Europea (**EBA**, *European Banking Authority*) y el Banco Central Europeo (**BCE**, *European Central Bank*) sobre fraude en pagos, [publicado el 15 de diciembre de 2025](https://www.eba.europa.eu/publications-and-media/press-releases/joint-eba-ecb-report-payment-fraud-strong-authentication-remains-effective-fraudsters-are-adapting) (en inglés, sin registro).

1. Busca el fraude total de 2023 y 2024 y la tasa de fraude sobre el valor de las transacciones.
2. Busca cuánto se perdió en tarjetas en 2024.
3. Busca cuántas veces mayor era el fraude en tarjeta cuando el receptor estaba fuera del Espacio Económico Europeo (**EEE**, *European Economic Area*).
4. Convierte la tasa en puntos básicos.

**Qué observar:** el fraude total pasó de 3 500 a 4 200 millones de euros (2023 a 2024) y la tasa siguió cerca del 0,002 % del valor, que es 0,2 pb. Las tarjetas perdieron 1 329 millones en 2024, y el fraude fue 17 veces mayor con receptores fuera de la zona donde la **autenticación reforzada** (**SCA**, *Strong Customer Authentication*) es obligatoria. No compares el 0,2 pb con los 10,2 pb de Banco Ejemplo: el europeo incluye transferencias enormes, y el nuestro es solo tarjeta no presente.

> **Un caso real.** Un banco mediano de la región celebraba cada trimestre su «detección récord» sin medir los rechazos falsos. Cuando los sumó, descubrió que buena parte de las llamadas de clientes al centro de atención eran por compras frenadas. Desde entonces el tablero muestra las dos columnas juntas, con el mismo tamaño de letra.

**Lo que te llevas:** Un umbral es una decisión de negocio: se elige sumando lo que cuesta el fraude y lo que cuesta molestar, no buscando cero alarmas.

### Pruébate

- **¿Qué es un falso positivo?**
  Respuesta: Una operación honesta que el motor trata como fraude: la falsa alarma.
- **Un motor detiene el 100 % del fraude. ¿Es necesariamente bueno?**
  Respuesta: No: rechazando todo se llega a 100 %. Hay que ver cuántas honestas frena.
- **¿Por qué la matriz nueva cuesta menos aunque detiene menos?**
  Respuesta: Porque ahorra más en rechazos y retos (23 696) de lo que pierde en fraude (13 098).
- **¿Cuántos puntos básicos son 85 550 perdidos sobre 84 millones?**
  Respuesta: 10,2 pb.
- **¿Por qué hay que decir qué cuenta una cifra de «falsos positivos»?**
  Respuesta: Porque unos cuentan rechazos, otros retos y otros alertas: no son comparables.
- **¿Por qué la pérdida de junio sube después?**
  Respuesta: Porque los reclamos de fraude siguen llegando durante semanas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la curva ROC y qué dice el área bajo ella?
   Pista: busca «ROC AUC explicación».
2. ¿Cómo se comprueba que una puntuación sigue calibrada y por qué importa para multiplicar probabilidad por monto?
   Pista: busca «probability calibration reliability diagram».
3. ¿Cómo estima un banco el valor de una clienta que deja de usar su tarjeta?
   Pista: busca «customer lifetime value churn banca».
4. ¿Cómo se mide en 3-D Secure el abandono de un reto?
   Pista: busca «3DS challenge abandonment rate».

### Para saber más

- [EBA y BCE: informe de fraude en pagos (inglés)](https://www.eba.europa.eu/publications-and-media/press-releases/joint-eba-ecb-report-payment-fraud-strong-authentication-remains-effective-fraudsters-are-adapting) · comunicado oficial
- [scikit-learn: ajustar el umbral según los costos (inglés)](https://scikit-learn.org/stable/modules/classification_threshold.html) · documentación
- [scikit-learn: un ejemplo con costos asimétricos (inglés)](https://scikit-learn.org/stable/auto_examples/model_selection/plot_cost_sensitive_learning.html) · tutorial
- [Cómo funciona un banco, cap. 23: detección de fraude](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html) · el panorama
- [Aprendizaje automático, cap. 5: métricas](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html) · precisión, exhaustividad y ROC
