---
titulo: "Casos y analistas: lo que la máquina marca y una persona decide"
curso: "Motores antifraude"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/antifraude/09-casos-y-analistas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Casos y analistas: lo que la máquina marca y una persona decide

*Miércoles, 08:00. Odalys abre su cola: un número, la puntuación, y el reloj corriendo. Antes de las 16:00 habrá decidido 46 casos y encontrado una jugada nueva de la banda.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/09-casos-y-analistas.html.

Miércoles 12 de julio de 2028, 08:00. **Odalys Montiel**, analista de fraude de Banco Ejemplo, se sienta, abre la consola de **Centinela** y ve una cola de alertas que dejó la noche. Cada línea tiene un número, un canal, un monto y un reloj. A las 16:00 habrá atendido **46 casos**, hablado con muchos clientes y encontrado algo que ayer nadie había visto.

Centinela no sustituye a Odalys: le dice **por dónde empezar**.

## La analogía de la sala de urgencias: no se atiende por orden de llegada sino por gravedad

> **Imagínalo así.** En una sala de urgencias, el que llegó primero con un esguince espera y el que acaba de entrar con un dolor de pecho pasa de inmediato. Una enfermera hace el **triaje** (*triage*): ordena por gravedad y por lo que se pierde si se espera. La cola de fraude es igual: primero lo que se puede salvar ahora y dejará de poder salvarse en minutos.

Un **caso** (*case*) es una operación o un conjunto de operaciones sospechosas que alguien tiene que revisar. Una **alerta** (*alert*) es el aviso que crea el motor; varias alertas de la misma clienta pueden juntarse en un caso. El programa que los guarda, ordena y sigue se llama **sistema de gestión de casos** (*case management system*).

*Diagrama: **El ciclo de vida de un caso.** De la alerta a la etiqueta: entra en cola, se asigna, se investiga, se habla con la clienta y se cierra de una de tres formas. La flecha punteada es la vuelta atrás: un reclamo posterior puede reabrir un caso ya cerrado.* ([ver el diagrama](https://aaramirez.github.io/antifraude/09-casos-y-analistas.html#09-diagrama-1))

## La cola de alertas: priorizar por riesgo, monto y tiempo para frenar

En Banco Ejemplo, Centinela crea unas **900 alertas al día** en todos los canales (cifras simuladas). Muchas se cierran solas porque la clienta contesta «fui yo» o «no fui yo» en la app; las demás, unas **540**, las reparten **12 analistas** en tres turnos: 5 de día, 4 de tarde y 3 de noche. El turno de día atiende unas 230, unas 46 por analista.

No todas tienen la misma prisa. Las metas son:

| Alerta | Plazo para decidir | Por qué |
|---|---|---|
| Pago inmediato (PagoAhora) | **5 minutos** | una vez acreditado, el pago es irrevocable |
| Tarjeta | **4 horas** | el ladrón puede volver a comprar, pero el dinero tarda en liquidarse |

Son metas generales: si hay señales de que el fraude sigue en curso, Centinela le pone a esa alerta un plazo más corto.

Ordenar por llegada es cómodo y caro. Una fórmula de ejemplo para la prioridad: (puntuación / 999 × monto en juego, con un mínimo de 50) ÷ minutos que quedan. El mínimo evita que una alerta sin monto, como un inicio de sesión, quede siempre al final. Un pago inmediato de 900,00 con 5 minutos pesa mucho más que una compra de 1 200,00 con 4 horas.

*Diagrama: **Llegada contra prioridad.** A la izquierda, las alertas tal como llegaron; a la derecha, reordenadas. El pago inmediato, que llegó cuarto, pasa primero. La sesión, sin monto, cuenta como 50 y vence pronto: pasa delante de las dos compras chicas.* ([ver el diagrama](https://aaramirez.github.io/antifraude/09-casos-y-analistas.html#09-diagrama-2))

Ponte a la cola.

> **Laboratorio interactivo: Turno de analista: 15 alertas, 60 minutos**
>
> Elige el orden, decide con la ficha o llama, y mira cuánto fraude frenaste a tiempo. La verdad de cada caso se ve al terminar.
>
> Turno de 60 minutos con 15 alertas. Las de tarjeta en línea con 640 puntos o más ya pasaron por un reto que la clienta no contestó o rechazó; por eso llegan a la analista. Revisar la ficha y decidir cuesta 2 minutos; llamar, 4. Cada alerta muestra cuánto le queda. Las metas generales son 5 minutos en PagoAhora y 4 horas en tarjeta, pero cuando hay señales de que el fraude sigue en curso, Centinela pone un plazo más corto. Un pago inmediato sin decidir al vencer su plazo se libera solo.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/09-casos-y-analistas.html#09-lab-1

### Práctica (en la terminal): Tres formas de ordenar la cola

Vas a simular una mañana de cuatro horas con tres analistas y comparar tres criterios. En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af09_cola.py`. Usa `heapq` (una cola de prioridad de la biblioteca estándar) para saber qué analista queda libre antes.

```
# Una mañana de la cola de alertas: tres formas de elegir el siguiente caso.
import heapq
import random

random.seed(2028)

# canal: (parte de las alertas, plazo en minutos, monto típico)
CANALES = {
    "PagoAhora": (0.15, 5, 400),
    "Tarjeta": (0.65, 240, 90),
    "Sesión": (0.15, 30, 0),
    "Apertura": (0.05, 480, 0),
}
ANALISTAS = 3
MINUTOS = 240

def generar():
    alertas = []
    t = 0.0
    while True:
        t += random.expovariate(1 / 2.0)          # una cada 2 minutos, de media
        if t > MINUTOS:
            return alertas
        canal = random.choices(list(CANALES), [c[0] for c in CANALES.values()])[0]
        _, plazo, tipico = CANALES[canal]
        puntos = random.randint(500, 980)
        monto = round(random.expovariate(1 / tipico), 2) if tipico else 0.0
        alertas.append({
            "llega": t, "vence": t + plazo, "canal": canal, "puntos": puntos,
            "monto": monto,
            "fraude": random.random() < puntos / 1400,
            "dura": random.uniform(2, 4) if canal == "PagoAhora" else random.uniform(4, 12),
        })

def prioridad(a, ahora, forma):
    """Menor número = se atiende antes."""
    if forma == "orden de llegada":
        return a["llega"]
    if forma == "puntuación":
        return -a["puntos"]
    if forma == "riesgo y plazo":
        quedan = a["vence"] - ahora
        if quedan < 2:
            quedan = 480                          # ya no se salva: que espere
        valor = a["puntos"] / 999 * max(a["monto"], 50)
        return -valor / quedan
    raise ValueError(forma)

def turno(alertas, forma):
    pendientes = list(alertas)
    libres = [0.0] * ANALISTAS                    # cuándo queda libre cada uno
    cola, a_tiempo, tarde = [], 0.0, 0.0
    n_tiempo = i = 0
    while i < len(pendientes) or cola:
        ahora = heapq.heappop(libres)
        while i < len(pendientes) and pendientes[i]["llega"] <= ahora:
            cola.append(pendientes[i])
            i += 1
        if not cola:
            heapq.heappush(libres, pendientes[i]["llega"])
            continue
        a = min(cola, key=lambda x: prioridad(x, ahora, forma))
        cola.remove(a)
        fin = ahora + a["dura"]
        heapq.heappush(libres, fin)
        if a["fraude"]:
            if fin <= a["vence"]:
                a_tiempo += a["monto"]
                n_tiempo += 1
            else:
                tarde += a["monto"]
    return n_tiempo, a_tiempo, tarde

alertas = generar()
fraudes = sum(a["fraude"] for a in alertas)
print(f"Alertas: {len(alertas)} en {MINUTOS // 60} horas, {fraudes} son fraude, "
      f"{ANALISTAS} analistas")
print(f"{'cómo se elige':18} {'fraudes a tiempo':>16} {'dinero a tiempo':>16} {'perdido':>9}")
for forma in ("orden de llegada", "puntuación", "riesgo y plazo"):
    n, ok, mal = turno(alertas, forma)
    print(f"{forma:18} {n:16} {ok:16,.0f} {mal:9,.0f}".replace(",", " "))
```

```
python af09_cola.py
```

1. Cambia `ANALISTAS` a 2 y a 4.
2. Cambia la fórmula de «riesgo y plazo» y busca una que pierda menos.

**Qué observar:** con 122 alertas y 58 fraudes, el orden de llegada frena 48 fraudes a tiempo y pierde 1 223 en dinero; la puntuación, 53 y 519; riesgo y plazo, 55 y 508. Con 4 analistas, ordenar solo por puntuación pierde 0 y la fórmula pierde 609: en esta muestra chica, ninguna gana siempre. Una regla de prioridad también se prueba con datos.

## La pantalla de la analista: la operación, el perfil, el dispositivo y las razones de la puntuación

Para decidir en minutos, Odalys necesita todo junto. Las buenas pantallas muestran:

- **La operación**: monto, comercio, canal, hora, puntuación.
- **El perfil**: lo que es normal para esa clienta ([cap. 5](https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html)).
- **El dispositivo y la sesión**: si el equipo se conoce, desde dónde se conecta, si hay un **emulador** (*emulator*, un programa que imita un teléfono).
- **Las razones**: las variables que más empujaron la puntuación ([cap. 6](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html)), en lenguaje claro.
- **La historia reciente**: qué pasó en las últimas horas y si hay reclamos.

A las 10:46 le llega una como esta. La recarga ya se aprobó: con **560** puntos quedó por debajo del corte de reto de 640 ([cap. 8](https://aaramirez.github.io/antifraude/08-falsos-positivos.html)), y Centinela la mandó a **revisar después**.

*Diagrama: **El caso de las 10:46, simplificado.** Arriba, la operación y su puntuación (560). Debajo, el perfil a la izquierda y el dispositivo a la derecha; luego las razones y la historia. Los cuatro botones de abajo son las salidas posibles.* ([ver el diagrama](https://aaramirez.github.io/antifraude/09-casos-y-analistas.html#09-diagrama-3))

Una analista nunca decide solo con el número. Lee las razones y pregunta: «¿Tiene sentido para esta persona?». Si las razones y el perfil se contradicen, hay que llamar.

## Hablar con la clienta: confirmar, bloquear, reponer y orientar

La llamada es la prueba que el motor no tiene. Un guion corto:

1. **Identificarse** y decir por qué se llama, sin pedir nada secreto.
2. **Confirmar**: «¿Recargaste 25,00 de saldo hace un rato?».
3. Si no fue ella: **bloquear** la tarjeta, abrir la reposición y explicar qué pasa con el dinero.
4. **Orientar**: qué revisar, cómo reconocer un mensaje falso.

*Diagrama: **Una llamada de fraude.** El caso pasa del motor a la analista, de la analista a la clienta y vuelve al banco para bloquear y reponer. La franja de abajo es la regla que protege a las dos partes.* ([ver el diagrama](https://aaramirez.github.io/antifraude/09-casos-y-analistas.html#09-diagrama-4))

El banco **nunca** pide claves, códigos ni que la clienta mueva dinero. Si alguien lo hace, aunque el número parezca el del banco, hay que cortar y llamar al **0800-555-0200** (Contacto Uno). El [cap. 12](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html) muestra qué pasa cuando los estafadores imitan esa llamada.

Si la clienta no contesta, se intenta de nuevo; si vence el plazo, se cierra «sin contacto» y la tarjeta queda con más vigilancia.

## Cerrar el caso: la etiqueta de fraude o de falsa alarma, y por qué importa escribirla bien

Cerrar es poner una **etiqueta** (*label*). Banco Ejemplo usa tres:

| Etiqueta | Cuándo | Qué hace después |
|---|---|---|
| **Fraude confirmado** (*confirmed fraud*) | la clienta lo niega o hay prueba | bloqueo, reposición, reembolso, denuncia si toca |
| **Legítima** (*genuine*) | la clienta la confirma | se libera; la molestia se anota |
| **Sin contacto** (*no contact*), dudosa | no se pudo confirmar | se decide por la evidencia y queda marcada |

La etiqueta es el dato que enseña: el modelo del [cap. 6](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html) se entrena con ellas. Cerrar rápido y mal es peor que no cerrar: si los «sin contacto» se guardan como «legítimas», el modelo aprende que ese patrón es seguro.

Buenas costumbres: motivo en una línea, evidencia adjunta, la analista y la hora, y que una segunda persona revise una muestra de los cierres.

> **Laboratorio interactivo: Etiqueta mal puesta: cierra mal diez casos y mira el modelo**
>
> El modelo de juguete aprende de 40 casos cerrados. Cambia las etiquetas de diez y mira qué pasa con lo que detecta y con las personas honestas que manda a revisar.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/09-casos-y-analistas.html#09-lab-2

## Reclamos y contracargos en una línea

Si la clienta reclama un cargo, se abre un reclamo y, en tarjeta, un **contracargo** (*chargeback*, la devolución que el emisor pide al banco del comercio); el proceso con la red está en [Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html). En Banco Ejemplo lo lleva **Rubí Tarazona**, del equipo de disputas, y la etiqueta del caso se corrige si el reclamo demuestra otra cosa.

## Del caso a la regla: los patrones nuevos que descubre la analista

Hasta las 11:20, Odalys ya cerró tres casos parecidos al de las 10:46: **recargas de saldo de Móvil Ejemplo en línea** desde tarjetas que el banco había **reemplazado hacía pocos días**. Tres clientas mencionan un mensaje que les pedía «activar» la tarjeta nueva en un enlace. No hay regla que lo cubra y el modelo las puntuó a media altura: la de las 10:46 quedó bajo el corte de reto y pasó.

Antes de proponer nada, consulta la historia de 30 días: hubo **41 recargas** de ese tipo desde tarjetas reemplazadas hacía menos de 7 días. **36** tienen etiqueta: **17 fraudes** y **19 legítimas**; 5 quedaron sin contacto. Casi la mitad es fraude, frente a una fracción diminuta en una compra normal.

*Diagrama: **Del turno al comité.** De tres casos sueltos a una consulta, una medida y una propuesta, que primero corre en **modo silencioso** (*shadow mode*: la regla se evalúa y se registra, pero no actúa). La flecha punteada es la vuelta: si la regla molesta demasiado, se reescribe.* ([ver el diagrama](https://aaramirez.github.io/antifraude/09-casos-y-analistas.html#09-diagrama-5))

A las 14:30 propone la regla `R-0451` ([cap. 4](https://aaramirez.github.io/antifraude/04-reglas.html) explica su anatomía):

```
regla: R-0451   versión 1 (propuesta)   dueña: Odalys Montiel   prioridad: media
SI    el canal es en línea
  Y   el comercio es la recarga de saldo de Móvil Ejemplo (MCC 4814)
  Y   la tarjeta fue reemplazada hace menos de 7 días
  Y   el monto es de 10,00 o más
ENTONCES  retar (aprobar en la app)
caducidad: 180 días si no se renueva
```

La recarga en la web de Móvil Ejemplo pasa por **3-D Secure** (*Three-Domain Secure*, el paso en que el emisor autentica al comprador en línea, [cap. 7](https://aaramirez.github.io/antifraude/07-la-decision.html)), así que el banco puede pedir la aprobación antes de autorizar.

El **MCC** (*Merchant Category Code*, código de la categoría del comercio) 4814 es el de servicios de telecomunicación. La acción es retar y no rechazar: quien solo robó los datos de la tarjeta no puede aprobar en la app, y la clienta honesta que se compró saldo toca un botón.

Con 17 fraudes entre 36 casos etiquetados, la regla acertaría en algo menos de la mitad de lo que marque. ¿Es suficiente? No lo decide Odalys sola: va al comité de reglas y primero corre en modo silencioso ([cap. 10](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html)).

## Medir al equipo: casos por hora, tiempo para frenar y calidad de la etiqueta

El turno de Odalys del 12 de julio, resumido (cifras simuladas):

| Medida | Valor |
|---|---|
| Casos atendidos | 46 (31 de tarjeta, 8 de PagoAhora, 5 de sesión, 2 de apertura) |
| Cierres | 15 fraude confirmado, 26 legítima, 5 sin contacto |
| Llamadas | 22 |
| Tiempo medio por caso | 8,5 minutos |
| PagoAhora dentro de 5 minutos | 7 de 8 |
| Regla propuesta | `R-0451` |

Tres cosas se miran en un equipo: **productividad** (casos por hora), **velocidad para frenar** (cuántos quedan dentro del plazo) y **calidad de la etiqueta** (cuántos cierres se reabren o se corrigen). La primera sola es peligrosa: si se premia cerrar muchos, se cierra mal. Se miden juntas, con la calidad por delante.

Los equipos usan sistemas de casos de proveedor o propios. Plataformas del mercado como FICO Falcon, NICE Actimize o SAS Fraud Management traen su gestión de casos; son solo ejemplos. Cuando un caso huele a lavado de dinero y no solo a robo, se escala a **Ramona Iturbe**, de cumplimiento (tema de [Prevención de lavado y sanciones](https://aaramirez.github.io/prevencion-de-lavado/temario.html)).

### Práctica (en el navegador): Las colas de revisión en una plataforma del mercado

Abre la documentación pública de Stripe sobre la [revisión manual de pagos](https://docs.stripe.com/radar/reviews) (un ejemplo del mercado; no necesitas cuenta).

1. Busca qué información muestra la vista de detalle de un pago en revisión.
2. Busca las acciones que puede tomar quien revisa.
3. Compara cada acción con las tres etiquetas de Banco Ejemplo.

**Qué observar:** hay una lista, una vista con riesgo, datos del medio de pago y pagos relacionados, y acciones como aprobar, reembolsar o reembolsar y marcar como fraude. La última es una etiqueta: alimenta las listas y el modelo. La documentación también advierte que un pago en revisión normalmente ya se procesó: por eso el plazo importa.

> **En la práctica.** Cuando una clienta dice «me bloquearon y nadie me llamó», busca en el caso tres marcas: hora de la alerta, hora del primer intento de contacto y etiqueta final. La diferencia entre las dos primeras es el tiempo para frenar; si la tercera es «sin contacto», el problema fue de teléfono, no de fraude.

> **Un caso real.** Un equipo de la región contaba casos cerrados como meta individual. Al revisar una muestra, una parte de los «legítimos» eran en realidad llamadas sin respuesta. Al separar la etiqueta «sin contacto» y medir los reabiertos, el modelo que se entrenaba con esas etiquetas dejó de aprender el error.

**Lo que te llevas:** El motor y la analista son un solo sistema: la máquina prioriza, la persona decide y su decisión es el dato que enseña a la máquina.

### Pruébate

- **¿Por qué la cola no se atiende por orden de llegada?**
  Respuesta: Porque los plazos y el dinero en juego son distintos: un pago inmediato se pierde en minutos.
- **¿Cuántas alertas al día ve Banco Ejemplo y cuántos analistas las trabajan?**
  Respuesta: Unas 900 alertas; 12 analistas en tres turnos, para las que no se cierran solas.
- **¿Qué muestra la pantalla además de la puntuación?**
  Respuesta: La operación, el perfil, el dispositivo y la sesión, las razones y la historia reciente.
- **¿Por qué es un error etiquetar «sin contacto» como «legítima»?**
  Respuesta: El modelo aprende que ese patrón es seguro.
- **¿Por qué R-0451 reta y no rechaza?**
  Respuesta: Porque acierta en menos de la mitad: retar frena a quien no puede aprobar en la app sin castigar a la clienta honesta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «efecto de retroalimentación» en los modelos que aprenden de sus propias alertas?
   Pista: busca «fraud model feedback loop selective labels».
2. ¿Cómo se diseña una interfaz para que una analista no decida por costumbre?
   Pista: busca «automation bias».
3. ¿Cuánto tiempo hay que guardar la evidencia de un caso en tu país?
   Pista: mira la norma del supervisor sobre registros.
4. ¿Qué es el triaje de cinco niveles que usan los hospitales?
   Pista: busca «Manchester triage».

### Para saber más

- [Procesadores de tarjetas, cap. 12: contracargos](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html) · el proceso con la red
- [Stripe Radar: revisión de pagos (inglés)](https://docs.stripe.com/radar/reviews) · documentación de ejemplo
- [Python: heapq, cola de prioridad](https://docs.python.org/es/3/library/heapq.html) · referencia de la práctica
- [Cómo funciona un banco, cap. 23: del caso al aprendizaje](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html) · el panorama
