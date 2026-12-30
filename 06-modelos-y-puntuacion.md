---
titulo: "Modelos y puntuación de riesgo: del umbral fijo a la probabilidad"
curso: "Motores antifraude"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelos y puntuación de riesgo: del umbral fijo a la probabilidad

*Martes 2 de mayo. Aurora cambia un interruptor y, desde ese momento, cada compra en línea de Banco Ejemplo recibe un número de 0 a 999 calculado por un modelo entrenado con fraudes que tardaron meses en conocerse.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html.

Martes 2 de mayo de 2028. **Aurora Salcedo**, científica de datos del equipo antifraude, pone en producción **`TNP-2028`**, el modelo propio de Banco Ejemplo para compras con **tarjeta no presente** (**CNP**, *card not present*). Es un **ensamble** (*ensemble*, muchos modelos pequeños que responden juntos) de **árboles potenciados** (*gradient boosted trees*: árboles de preguntas pequeños, cada uno corrigiendo el error de los anteriores) que miró las compras en línea desde enero de 2027 hasta febrero de 2028. Hasta ese día, en tarjeta no presente solo puntuaba el modelo del proveedor de Centinela. `TNP-2028` corre encima de él, y desde hoy su número es el que usa la **matriz de decisión** (*decision matrix*, la tabla que convierte la puntuación en aprobar, retar o rechazar).

**Odalys** le pregunta lo que preguntaría cualquiera: «¿Por qué le da 700 a una compra?». Este capítulo contesta de dónde sale el número, qué lo sostiene y por qué el modelo de hoy conoce el fraude de ayer con retraso.

## La analogía del médico que no mira un síntoma sino el cuadro completo

> **Imagínalo así.** Con fiebre sola, el médico no diagnostica nada. Fiebre, tos, un viaje reciente y una radiografía rara, juntos, cambian la respuesta. Cada dato pesa poco; la combinación pesa mucho. Y un buen médico, además, sabe decir qué le hizo pensar eso.

Una regla mira una condición. Un **modelo** (*model*) es un programa que aprendió, a partir de millones de operaciones pasadas, cuánto pesa cada señal y cómo se combinan. Ese resumen es una **puntuación de riesgo** (*risk score*): un solo número donde había muchas pistas.

## La puntuación: un número de 0 a 999 que resume muchas variables

Centinela puntúa de **0 a 999**; más alto, más riesgo. El número no es un porcentaje. En Banco Ejemplo, para la tarjeta no presente, la escala de `TNP-2028` está fijada así (convención simulada del curso): **600 puntos significan 1 fraude por cada 50 compras legítimas** con esas mismas características, y **cada 100 puntos duplican** esa proporción.

| Puntuación | Fraude por cada legítima | Qué pasaba en enero |
|---|---|---|
| 400 | 1 por 200 | aprobar |
| 500 | 1 por 100 | aprobar |
| 600 | 1 por 50 | empieza el reto |
| 712 | 1 por 23 | retar |
| 850 | 1 por 9 | empieza el rechazo |

La matriz de enero de 2028 para tarjeta no presente aprueba por debajo de **600**, reta de **600 a 849** y rechaza desde **850**; con la **tarjeta presente** (*card present*, la tarjeta en la mano en el terminal) y chip no se reta y se rechaza desde 900. La matriz es el capítulo [7](https://aaramirez.github.io/antifraude/07-la-decision.html); moverla, el [8](https://aaramirez.github.io/antifraude/08-falsos-positivos.html).

La fórmula que convierte una probabilidad $p$ de fraude en puntuación es:

$$
S = 600 + 100\,\log_2\!\left(50\,\frac{p}{1-p}\right)
$$

recortada a 0 y 999. Una compra corriente queda muy abajo en la escala. El 412 del cargo de 89,00 de enero lo puso el modelo del proveedor, el único que había entonces para tarjeta no presente. El logaritmo hace que multiplicar el riesgo por dos sume siempre lo mismo. Las **tarjetas de puntuación** de crédito (*credit scorecards*, tablas de puntos para decidir préstamos) usan la misma idea: [Matemática del riesgo financiero, cap. 10](https://aaramirez.github.io/mate-riesgo-financiero/10-scoring-y-validacion.html).

*Diagrama: **La escala de la puntuación.** Arriba, los puntos; abajo, cuántos fraudes hay por cada compra legítima en ese nivel. Los colores son la matriz de enero de 2028. Cada 100 puntos ocupan lo mismo en la barra, pero en cada uno el riesgo se duplica.* ([ver el diagrama](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html#06-diagrama-1))

> **Laboratorio interactivo: Puntuación por partes: mueve la compra y mira las razones**
>
> Cambia monto, hora, país, dispositivo y comercio de una compra. La barra muestra cuántos puntos suma cada señal y las razones que la explican.
>
> Puntos simulados. En el modelo real, las combinaciones las aprenden los árboles; aquí, además de sumar, hay un recargo cuando país y dispositivo son nuevos a la vez.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html#06-lab-1

## Aprender de casos etiquetados: qué fue fraude y qué no

> **Imagínalo así.** Se aprende a reconocer billetes falsos mirando muchos billetes donde alguien ya dijo «este es falso». Sin esa respuesta escrita, no hay lección.

El modelo aprende de ejemplos con su respuesta, la **etiqueta** (*label*): «fraude» o «legítima». Las variables de cada operación son las que se conocían **en ese momento**: los contadores del capítulo [4](https://aaramirez.github.io/antifraude/04-reglas.html) y los perfiles del capítulo [5](https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html). `TNP-2028` usa unas 120 (cifra simulada).

Su entrenamiento (cifras simuladas):

- unos **29 millones** de compras no presentes, de enero de 2027 a febrero de 2028;
- unos **11 000** fraudes confirmados entre ellas: **4 de cada 10 000**;
- se usan todos los fraudes y solo una muestra de las legítimas, y luego se corrige la proporción para que la probabilidad vuelva a ser la real;
- los dos últimos meses se apartan para medir el modelo en compras que no vio.

Cómo funcionan los árboles potenciados de `TNP-2028` está en [Aprendizaje automático, cap. 7](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html). Un ejemplo más simple, la **regresión logística**, suma un peso por cada señal; se ve en la práctica y en [Modelos lineales, cap. 11](https://aaramirez.github.io/mate-modelos-lineales/11-regresion-logistica-y-glm.html).

En los meses apartados, para compararlos, con cada modelo se marca el mismo **0,5 %** de las compras: así, `TNP-2028` atrapa el **62 %** del fraude por cantidad y el modelo del proveedor solo, el **44 %** (cifras simuladas).

*Diagrama: **Del evento al modelo en producción.** ① las operaciones y sus variables se guardan como se vieron; ② los reclamos y los casos cerrados ponen las etiquetas; ③ se entrena; ④ se mide con meses que no vio; ⑤ se prueba sin decidir y ⑥ entra a puntuar. La línea punteada recuerda que el ciclo vuelve a empezar.* ([ver el diagrama](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html#06-diagrama-2))

Antes de que su número decidiera, `TNP-2028` corrió en **silencio** (*shadow mode*: puntúa cada compra, pero la respuesta sigue saliendo del modelo del proveedor); el paso de una versión a la siguiente es el capítulo [10](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html).

## El problema de las etiquetas: llegan tarde, son pocas y algunas nunca llegan

> **Imagínalo así.** El agricultor sabe si la cosecha salió bien meses después de sembrar. Si hoy decide qué sembrar, decide con los resultados del año pasado, no de la semana pasada.

Una compra fraudulenta se descubre cuando la clienta mira su estado de cuenta, o semanas después. En Banco Ejemplo (simulado), de los fraudes con tarjeta no presente:

| Días desde la compra | Ya reclamados |
|---|---|
| 30 | 55 % |
| 60 | 85 % |
| 120 | 97 % |

Por eso el modelo de `TNP-2028` se armó con fraudes de hasta febrero, con reclamos esperados hasta abril. Entrenar con los de abril a fin de ese mes sería enseñarle que casi todo lo reciente fue legítimo.

Hay dos problemas más. Las etiquetas son **pocas**: 4 fraudes por cada 10 000 operaciones. Y algunas **nunca llegan**: la clienta no nota un cargo de 1,00, y una compra **rechazada** no genera reclamo, así que el motor no sabe si tenía razón. Los rechazos se revisan con los casos (capítulo [9](https://aaramirez.github.io/antifraude/09-casos-y-analistas.html)) y con una pequeña muestra de operaciones que se dejan pasar para medir.

### Práctica (en la terminal): Cuánto fraude conoces el día en que entrenas

En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado.

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af06_etiquetas.py`.

```
# Cuánto fraude conoce el banco el día en que entrena: las etiquetas tardías. Simulado.
import random
from datetime import date, timedelta

random.seed(2028)
# (días desde la compra, proporción de los fraudes ya reclamados)
CURVA = [(0, 0.0), (30, 0.55), (60, 0.85), (120, 0.97), (180, 1.0)]

def demora():
    """Sorteo de los días que tarda en llegar el reclamo, según la curva."""
    u = random.random()
    for (d0, p0), (d1, p1) in zip(CURVA, CURVA[1:]):
        if u <= p1:
            return d0 + (d1 - d0) * (u - p0) / (p1 - p0)
    return 180

ENTRENA = date(2028, 4, 30)
MESES = [(2027, 11), (2027, 12), (2028, 1), (2028, 2), (2028, 3), (2028, 4)]
print(f"Fraudes de cada mes que ya estaban reclamados el {ENTRENA:%d-%m-%Y}")
print(f"{'mes de la compra':<18}{'fraudes':>9}{'conocidos':>11}{'faltan':>8}")
for anio, mes in MESES:
    primero = date(anio, mes, 1)
    dias_mes = (date(anio + mes // 12, mes % 12 + 1, 1) - primero).days
    total = 780
    conocidos = 0
    for _ in range(total):
        compra = primero + timedelta(days=random.randrange(dias_mes))
        if compra + timedelta(days=demora()) <= ENTRENA:
            conocidos += 1
    print(f"{anio}-{mes:02d}{'':<11}{total:>9}{conocidos:>8} {conocidos / total:>4.0%}{total - conocidos:>6}")
```

Ejecútalo:

```
python af06_etiquetas.py
```

1. Antes de ejecutar, apuesta qué parte de los fraudes de abril ya se conocerá el 30 de abril.
2. Cambia `ENTRENA` a `date(2028, 6, 30)`.

**Qué observar:** al 30 de abril se conoce el **87 %** de los fraudes de febrero, el **70 %** de los de marzo y solo el **27 %** de los de abril. Con un entrenamiento dos meses más tarde, marzo y abril mejoran mucho, pero el modelo habrá tardado dos meses más en reaccionar. No hay salida gratis.

*Diagrama: **Lo que se sabe de cada mes el 30 de abril.** Barras: la parte de los fraudes de cada mes ya reclamada ese día, según la práctica de arriba. Abril apenas muestra un cuarto de lo que tendrá.* ([ver el diagrama](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html#06-diagrama-3))

> **Laboratorio interactivo: Etiquetas tardías: mira llegar los reclamos**
>
> Sigue semana a semana los reclamos de los fraudes de una sola semana. Después elige cuánto tiempo esperar antes de usar un fraude para entrenar, y mira qué ganas y qué pierdes.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html#06-lab-2

## Explicar la puntuación: las razones que ve la analista y que se le pueden decir a la clienta

> **Imagínalo así.** «Le negaron el crédito» no sirve de nada. «Su ingreso no alcanza para esa cuota» permite hacer algo. Una puntuación sin razones es lo primero.

Junto al número, Centinela entrega **códigos de razón** (*reason codes*): las señales que más lo subieron. En `TNP-2028` se muestran en lenguaje claro; entre otras:

- dispositivo nuevo;
- país nuevo;
- comercio con reclamos recientes;
- monto atípico para la clienta;
- hora atípica.

En un modelo de árboles, cuánto sumó cada variable se calcula con métodos como **SHAP** (*SHapley Additive exPlanations*, reparto del resultado entre las variables), de los que trata [Aprendizaje automático, cap. 11](https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html). La analista ve las razones completas; a la clienta se le dice lo que le sirve («esta compra salió de un equipo que no reconocemos; confírmala en tu app»), sin revelar reglas que la banda podría aprovechar. Cómo se le contesta un rechazo está en el capítulo [7](https://aaramirez.github.io/antifraude/07-la-decision.html).

### Práctica (en la terminal): Un modelo de juguete con sus razones

Entrena una regresión logística sobre compras simuladas y mira cuántos puntos suma cada señal. Con el entorno activado (como arriba), guarda como `af06_modelo.py`.

```
# Un modelo de juguete: regresión logística, puntuación 0 a 999 y razones. Simulado.
import math
import random

random.seed(2028)
NOMBRES = ["dispositivo nuevo", "país nuevo", "comercio con reclamos recientes",
           "monto atípico para la clienta", "hora atípica"]

def compra(fraude):
    """Señales de una compra no presente; en el fraude aparecen más seguido."""
    p = [0.62, 0.45, 0.35, 0.40, 0.30] if fraude else [0.07, 0.04, 0.02, 0.05, 0.10]
    return [1 if random.random() < q else 0 for q in p]

# 2 000 fraudes y 1 000 000 de compras legítimas (0,2 %, más de lo real para que se vea).
FRAUDES, LEGITIMAS = 2000, 1_000_000
MUESTRA = 0.02                       # de las legítimas, se entrena con una de cada 50
datos = [(compra(True), 1) for _ in range(FRAUDES)]
datos += [(compra(False), 0) for _ in range(int(LEGITIMAS * MUESTRA))]
random.shuffle(datos)

pesos, sesgo = [0.0] * 5, 0.0
for vuelta in range(300):            # descenso por gradiente
    grad, gsesgo = [0.0] * 5, 0.0
    for x, y in datos:
        z = sesgo + sum(w * v for w, v in zip(pesos, x))
        error = 1 / (1 + math.exp(-z)) - y
        gsesgo += error
        for i in range(5):
            grad[i] += error * x[i]
    sesgo -= 3 * gsesgo / len(datos)
    pesos = [w - 3 * g / len(datos) for w, g in zip(pesos, grad)]

# Se entrenó viendo demasiado fraude: hay que devolver el sesgo a la proporción real.
sesgo_real = sesgo + math.log(MUESTRA)

def puntuar(x):
    """600 = 1 fraude por cada 50 legítimas; cada 100 puntos duplican esa razón."""
    logodds = sesgo_real + sum(w * v for w, v in zip(pesos, x))
    s = 600 + 100 * math.log2(math.exp(logodds) * 50)
    return max(0, min(999, round(s))), 1 / (1 + math.exp(-logodds))

print("Peso de cada señal (cuántos puntos suma):")
for nombre, w in zip(NOMBRES, pesos):
    print(f"  {nombre:34} {w:5.2f}  {100 * w / math.log(2):+5.0f}")

casos = {"compra de siempre": [0, 0, 0, 0, 0],
         "hora rara": [0, 0, 0, 0, 1],
         "país nuevo y monto atípico": [0, 1, 0, 1, 0],
         "equipo, país y comercio con reclamos": [1, 1, 1, 0, 0],
         "todo junto": [1, 1, 1, 1, 1]}
print()
for nombre, x in casos.items():
    s, p = puntuar(x)
    decision = "aprobar" if s < 600 else "retar" if s < 850 else "rechazar"
    aportes = sorted(((w * v, n) for w, n, v in zip(pesos, NOMBRES, x) if v), reverse=True)
    razones = ", ".join(n for _, n in aportes[:3]) or "ninguna"
    print(f"{nombre:38} {s:3d}  p={p:7.3%}  {decision:8} razones: {razones}")
```

Ejecútalo (tarda unos segundos):

```
python af06_modelo.py
```

**Qué observar:** una señal sola no basta para rechazar: una compra con solo la hora rara queda en **85** (la señal suma 176; la compra de siempre queda en 0). País nuevo y monto atípico juntos dan **698** (retar) y las tres señales de equipo, país y comercio llevan la compra a **999**. El **sesgo** del programa es el término de partida (*intercept*) al que se suman los pesos, no un sesgo de trato injusto; se corrige al final porque el entrenamiento vio 1 de cada 50 compras legítimas.

Si quieres probar árboles potenciados (opcional, necesita scikit-learn), instálalo y guarda como `af06_arboles.py`:

```
pip install scikit-learn
```

```
# Lo mismo con árboles potenciados de scikit-learn. Es opcional: necesita scikit-learn.
import random

from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.metrics import average_precision_score
from sklearn.model_selection import train_test_split

random.seed(2028)

def compra(fraude):
    p = [0.62, 0.45, 0.35, 0.40, 0.30] if fraude else [0.07, 0.04, 0.02, 0.05, 0.10]
    return [1 if random.random() < q else 0 for q in p]

X = [compra(True) for _ in range(2000)] + [compra(False) for _ in range(100_000)]
y = [1] * 2000 + [0] * 100_000
Xa, Xp, ya, yp = train_test_split(X, y, test_size=0.3, random_state=2028, stratify=y)

modelo = HistGradientBoostingClassifier(max_iter=60, max_depth=3, random_state=2028)
modelo.fit(Xa, ya)
prob = modelo.predict_proba(Xp)[:, 1]
print(f"compras de prueba: {len(yp)} · fraudes: {sum(yp)}")
print(f"precisión media: {average_precision_score(yp, prob):.3f} (al azar sería {sum(yp) / len(yp):.3f})")
casos = [[0, 0, 0, 0, 0], [0, 1, 0, 1, 0], [1, 1, 1, 0, 0]]
for caso, p in zip(casos, modelo.predict_proba(casos)[:, 1]):
    print(caso, f"probabilidad {p:.1%}")
```

```
python af06_arboles.py
```

**Qué observar:** la **precisión media** (*average precision*, qué tan bien ordena los fraudes arriba) ronda 0,56, frente a 0,02 al azar. Es la medida habitual cuando los fraudes son muy pocos; más en [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html).

## Reglas y modelos juntos: el modelo puntúa, la regla decide y frena lo evidente

> **Imagínalo así.** El portero con experiencia «siente» que alguien es raro. La hoja de la puerta dice qué hacer con esa sensación: si es mucha, no entra; si es poca, pregunta. Y la hoja tiene un par de órdenes que no admiten sensaciones.

El modelo no decide: **puntúa**. La compra pasa por el orden del capítulo [4](https://aaramirez.github.io/antifraude/04-reglas.html): primero los hechos duros (tarjeta bloqueada, listas negras), después las excepciones (lista blanca), después las reglas de velocidad, como `R-0418`, y las demás; si ninguna responde, entran la puntuación del modelo y la matriz. Así, un fraude nuevo que el modelo todavía no conoce se frena con una regla en minutos.

*Diagrama: **Quién hace qué en una compra.** La compra baja en orden: hechos duros, excepciones, reglas de velocidad y demás. Si una de esas capas responde, se termina ahí; si no, el modelo puntúa y la matriz decide con ese número.* ([ver el diagrama](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html#06-diagrama-4))

## Modelos del consorcio frente a modelos propios del banco

> **Imagínalo así.** Un médico de consultorio ve sus pacientes; un laboratorio ve las muestras de miles de consultorios. El primero conoce tu historia, el segundo sabe qué brote está empezando.

Un **consorcio** (*consortium*) es un grupo de entidades que juntan datos de fraude para aprender de todos.

|  | Del consorcio o del proveedor | Propio del banco |
|---|---|---|
| Ve | fraudes de muchos bancos y redes | a sus clientas, productos y canales |
| Sirve contra | una banda que ya atacó a otros | lo particular del país y del negocio |
| Se cambia | cuando el proveedor publica versión | cuando el banco quiere |

Banco Ejemplo usa los dos: el modelo del proveedor de Centinela y, encima, los de Aurora: desde 2022 en otros canales y, desde el 2 de mayo de 2028, `TNP-2028` en tarjeta no presente. Qué datos juntan los proveedores, y en qué condiciones, depende de cada producto y contrato; compartir señales entre bancos es del capítulo [12](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html).

## Cuando el fraude cambia: deriva y reentrenamiento

> **Imagínalo así.** El mapa de la ciudad del año pasado sigue sirviendo, hasta que abren una avenida. No falló de golpe: envejeció.

El modelo aprendió un fraude; la banda cambia. Cuando la relación entre las señales y el fraude cambia, o los datos se ven distintos, hay **deriva** (*drift*). Se vigila sin esperar etiquetas: cómo se reparten las variables y las puntuaciones hoy frente al entrenamiento. Y cuando llegan las etiquetas, se compara la detección. Cuando cae, toca **reentrenar** (*retraining*, entrenar de nuevo con datos más recientes). Todo eso está en [IA en producción, cap. 7](https://aaramirez.github.io/mlops/07-monitoreo.html) y [cap. 8](https://aaramirez.github.io/mlops/08-reentrenamiento.html).

*Diagrama: **Deriva: vigilar sin etiquetas.** Cada semana se comparan las puntuaciones y variables de hoy con las del entrenamiento; si se alejan, se revisa y, cuando las etiquetas maduran, se decide si reentrenar.* ([ver el diagrama](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html#06-diagrama-5))

> **En la práctica.** Una alerta de deriva no dice que el modelo falle. Puede ser una campaña de ventas, una fecha de quincena o un cambio de un campo del mensaje. Antes de reentrenar, se revisa el dato.

> **Un caso real.** Un banco de la región notó que la puntuación media de las compras en línea subió de golpe un fin de semana. No había ataque: un cambio en el sistema que enviaba el país del comercio lo mandaba vacío, y el modelo lo leía como «país nunca visto». Desde entonces vigilan también cuántos campos llegan vacíos.

**Lo que te llevas:** Un modelo convierte muchas señales débiles en una sola puntuación; la regla sigue ahí para lo evidente y para decidir qué hacer con el número.

### Pruébate

- **¿Qué significa que una compra tenga 700 puntos en `TNP-2028`?**
  Respuesta: Que de compras como esa hay 1 fraude por cada 25 legítimas, aproximadamente (600 es 1 por 50 y 100 puntos duplican).
- **¿Por qué no se entrena con los fraudes de la semana pasada?**
  Respuesta: Porque casi ninguno se ha reclamado todavía: el modelo aprendería que casi todo era legítimo.
- **¿Qué etiquetas no llegan nunca?**
  Respuesta: Las de las compras rechazadas y las de fraudes que la clienta no nota.
- **¿Para qué se entrega un código de razón?**
  Respuesta: Para que la analista investigue y para explicarle algo útil a la clienta.
- **¿Por qué se mantienen las reglas si hay modelo?**
  Respuesta: Para hechos duros, para un fraude que el modelo aún no vio y para decidir qué hacer con la puntuación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el índice de estabilidad de la población (PSI) y cómo se interpreta?
   Pista: busca «population stability index».
2. ¿Qué es una curva de calibración y cómo se comprueba?
   Pista: busca «reliability diagram calibration curve».
3. ¿Qué es la inferencia de rechazados en el crédito y se parece al problema de las compras rechazadas?
   Pista: busca «reject inference».
4. ¿Qué es un valor de Shapley y de qué juego viene?
   Pista: busca «Shapley value cooperative game».

### Para saber más

- [Manual de detección de fraude: validación de modelos (inglés)](https://fraud-detection-handbook.github.io/fraud-detection-handbook/Chapter_5_ModelValidationAndSelection/ValidationStrategies.html) · libro abierto
- [scikit-learn: ensambles (inglés)](https://scikit-learn.org/stable/modules/ensemble.html) · documentación
- [XGBoost: introducción a los árboles potenciados (inglés)](https://xgboost.readthedocs.io/en/stable/tutorials/model.html) · documentación
- [SHAP (inglés)](https://shap.readthedocs.io/en/latest/) · biblioteca
- [FICO Falcon Fraud Manager (inglés)](https://www.fico.com/en/products/fico-falcon-fraud-manager) · producto de ejemplo
- [IA en producción, cap. 7: monitoreo](https://aaramirez.github.io/mlops/07-monitoreo.html) · el curso
