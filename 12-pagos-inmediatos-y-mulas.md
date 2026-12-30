---
titulo: "Pagos inmediatos, ingeniería social y cuentas mula"
curso: "Motores antifraude"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pagos inmediatos, ingeniería social y cuentas mula

*Viernes 17 de noviembre de 2028, 16:05. A Patricia la llaman desde un número que parece el del banco. Le dicen que su cuenta está en peligro y que debe pasar el dinero a una «cuenta segura». Este capítulo sigue esa llamada y la red que espera el dinero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html.

Viernes 17 de noviembre de 2028, 16:05. Suena el teléfono de **Patricia Rojas**. En la pantalla aparece **0800-555-0200**, el número de Banco Ejemplo, que la banda **los Halcones** puede imitar. La voz es amable y preocupada: «Señora Rojas, hay movimientos sospechosos. Su cuenta está comprometida. Para protegerla tiene que pasar su dinero a una cuenta segura. Yo la guío».

La «cuenta segura» está en **Banco Ribereño**, a nombre de un tercero, y el monto que le pide son **2 400,00**. A las **16:11**, sin colgar, Patricia abre la app. Agrega el destinatario, escribe el monto y llega a la última pantalla: **Enviar**.

Nada de lo que hizo falló. Es su teléfono, su rostro, su clave, su red y su ciudad. La puerta funcionó perfectamente. ¿Qué puede hacer el banco antes de que ella toque el botón? Ese es el capítulo.

## La analogía del billete que no vuelve: el pago inmediato no tiene marcha atrás

> **Imagínalo así.** Con una tarjeta, pagar es como dejar un vale en la tienda: durante días se puede discutir, anular o devolver. Con un pago inmediato, es como entregar un billete en la calle a alguien que sale corriendo. En el momento en que sale de tu mano, ya es suyo.

**PagoAhora**, la red de pagos inmediatos del país, acredita en segundos y la orden es **irrevocable** una vez acreditada (la red por dentro está en [Switch transaccional y pagos inmediatos](https://aaramirez.github.io/switch-transaccional/07-pagos-inmediatos.html)). Banco Ejemplo aplica límites para personas de **5 000 de día y 1 000 de 20:00 a 06:00**: los 2 400,00 de las 16:14 caben dentro.

*Diagrama: **Dos tiempos para corregir.** Con la tarjeta quedan días y existe el **contracargo** (*chargeback*, la devolución que el banco reclama al del comercio). Con el pago inmediato, el dinero llega antes de que la víctima cuelgue: solo se puede actuar **antes** de enviar, y después, con suerte, avisando al banco que recibe.* ([ver el diagrama](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html#12-diagrama-1))

## La estafa con pago autorizado: falso empleado del banco, falsa inversión, falso familiar

El **fraude de pago autorizado** (**APP**, *authorised push payment fraud*) es el que la propia víctima ejecuta. La **ingeniería social** (*social engineering*) no rompe sistemas: convence a las personas. El [cap. 2](https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html) lo ubica en el mapa; aquí importa cómo se desarrolla.

| Guion | Lo que despierta | Ritmo | Una frase típica |
|---|---|---|---|
| **Falso empleado** del banco | miedo | minutos, con prisa | «su cuenta está comprometida» |
| **Falsa inversión** | codicia | semanas de paciencia | «duplica tu dinero» |
| **Falso familiar** | afecto | urgencia en el día | «cambié de número, ayúdame hoy» |

Los tres terminan en la misma orden: la víctima envía con su propio teléfono.

Los ingredientes se repiten: **autoridad** (es el banco, la policía, un jefe), **urgencia** («tiene que ser ahora»), **aislamiento** («no cuelgue, no avise a nadie, los empleados pueden estar implicados») y **guion**. Los estafadores ensayan qué responder a las preguntas y los avisos que la víctima verá.

Hay dos hechos que conviene contar a cualquier persona: el banco **nunca** pide mover el dinero a una «cuenta segura», y el número que se ve en la pantalla **se puede falsificar**. Ante la duda, se cuelga y se llama al número impreso en la tarjeta.

En el Reino Unido, desde el **7 de octubre de 2024** los bancos deben reembolsar a muchas víctimas de APP, hasta **85 000 libras** por reclamo, repartiendo el costo entre quien envía y quien recibe (la norma la fija el **PSR**, *Payment Systems Regulator*, regulador de sistemas de pago). Eso cambia el cálculo: el banco que recibe también tiene un motivo para no abrir cuentas a mulas.

## Las señales en la sesión: llamada en curso, prisa, beneficiario nuevo, monto inusual

La víctima autoriza todo, pero la **sesión** no es como las demás. Centinela mira, con un presupuesto de **150 ms** en PagoAhora:

| Señal | Qué mide | Por qué pesa |
|---|---|---|
| **Llamada en curso** | el teléfono informa que hay una llamada activa mientras se opera | muchas estafas se hacen por teléfono |
| **Beneficiario nuevo** | la cuenta destino nunca recibió un pago de esta persona; pesa más si tampoco de otros clientes | el dinero va a alguien que ella no conoce |
| **Monto inusual** | cuánto se aleja de lo que suele enviar a alguien nuevo | aquí, unas 7 veces la mayor transferencia que hizo a alguien nuevo en 90 días (343,00); su arriendo de 650,00 va siempre a la misma persona |
| **Prisa y guion** | pantallas saltadas, pasos en otro orden | alguien le dicta qué tocar |
| **Dudas** | borra, repite, se queda quieta y luego escribe | está recibiendo instrucciones |

*Diagrama: **Muchas señales débiles, una fuerte.** Cada señal por separado ocurre todos los días a gente honesta. Las cinco juntas, mientras alguien envía un monto grande a una cuenta desconocida, casi nunca.* ([ver el diagrama](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html#12-diagrama-2))

Ninguna permite acusar. Una persona puede estar hablando con su pareja mientras paga el alquiler. Por eso la respuesta no es «prohibir», sino **graduar**: una puntuación que sube con cada señal y una acción proporcional. Cómo se calculan las variables sobre lo «habitual» está en el [cap. 5](https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html).

## Mensajes que hacen pensar: avisos dinámicos y pausas de seguridad

> **Imagínalo así.** Un letrero fijo de «cuidado» en la puerta se vuelve invisible a la semana. Un conserje que se acerca y dice «¿usted conoce a quien le está pidiendo que baje a la calle a esta hora?» no se ignora igual.

Un **aviso genérico** («Cuidado con los fraudes») aparece siempre y se cierra sin leer. Un **aviso dinámico** (*dynamic warning*) habla de lo que está pasando: usa las razones que el motor detectó. Para esta llamada, uno diría: **«El banco nunca te pide mover tu dinero a una cuenta segura»**.

Una **pausa de seguridad** (*cooling-off period*, período de enfriamiento) retiene la orden un tiempo. No es un rechazo: es darle a la clienta lo único que el estafador le quita, **tiempo** para colgar y preguntar. Otras herramientas:

- **verificar el nombre del beneficiario** (*confirmation of payee*): antes de confirmar, la app muestra a nombre de quién está la cuenta y avisa si no coincide. En la zona euro es obligatoria en las transferencias desde el **9 de octubre de 2025** (Reglamento (UE) 2024/886);
- **preguntas dirigidas** («¿alguien te está pidiendo hacer esto ahora?»);
- **llamada del equipo** para montos altos.

Cada fricción tiene un costo: la misma pantalla la ve la gente honesta. ¿Dónde y con qué intervenir? Decídelo tú.

> **Laboratorio interactivo: La llamada del falso empleado**
>
> Sigue la transferencia de Patricia paso a paso. En cada momento ves lo que hace ella y lo que ve el sistema. Elige cuándo intervenir y con qué, y mira cuánto dinero se salva y a cuántos clientes honestos alcanza la medida. Cuanto más avanza la llamada, más sabe el sistema, pero menos escucha ella.
>
> Las tasas son simuladas: sirven para comparar, no para medir a ningún banco. Prueba la misma medida en momentos distintos: el sistema sabe más a cada paso, pero ella escucha menos.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html#12-lab-1

Lo que hizo Centinela: en PagoAhora tiene sus propios cortes, distintos de los de tarjeta ([cap. 7](https://aaramirez.github.io/antifraude/07-la-decision.html)): **envía** por debajo de 700, **avisa, confirma y pausa** de 700 a 949 y **no envía** desde 950. Al tocar «Enviar», a las 16:14, puntuó **884** y respondió con **aviso dinámico y pausa de 30 minutos**. La orden no salió a PagoAhora. A las 16:15, el caso entró en la cola de pagos inmediatos, que tiene una meta de atención de 5 minutos. Ese viernes Odalys cubre por rotación el turno de 10:00 a 18:00, así que le toca a ella, e intentó llamar: la línea de Patricia estaba ocupada con el falso empleado. A las **16:19**, Patricia leyó el mensaje otra vez, **colgó y llamó al 0800** ella misma. A las 16:22 canceló la orden. No se envió nada.

*Diagrama: **La estafa del falso empleado, de la llamada al bloqueo.** Los participantes van arriba y el tiempo baja. ① a ⑥ son la llamada y la sesión: la puntuación sube con cada pantalla (285, 540, 790 y 884). ⑦ a ⑩ son el freno: aviso, pausa, caso y la llamada de Patricia al banco. ⑪ a ⑬ cierran: se cancela la orden, se avisa al banco que iba a recibir y ese banco bloquea la cuenta. La línea punteada es un intento o una respuesta. Los avisos entre bancos se ven más adelante.* ([ver el diagrama](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html#12-diagrama-3))

## La cuenta mula: quién la abre, cómo se recluta y cómo se mueve el dinero en cadena

Del otro lado hay una **cuenta mula** (*money mule account*): una cuenta que recibe dinero robado y lo reenvía. La abre alguien que presta su nombre por una comisión, alguien engañado («trabajo desde casa moviendo pagos») o alguien que no existe (una identidad sintética, [cap. 11](https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html)). La agencia policial europea **Europol** advierte que la mayoría de las transferencias de mulas que identifican sus operaciones está vinculada con el delito informático.

La cadena suele ser corta y rápida: la primera cuenta recibe, reparte a otras dos y en minutos el dinero sale como efectivo o a otro país.

*Diagrama: **La cadena.** Cada salto parte el dinero y lo aleja. El banco de la víctima solo ve el primer salto; los siguientes pasan por otros bancos. Cuanto antes se avise, más queda en alguna cuenta.* ([ver el diagrama](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html#12-diagrama-4))

Lo que puede hacer el banco que **recibe**: vigilar las cuentas nuevas o dormidas que de golpe reciben y reenvían, y **retener unos minutos el primer pago saliente** cuando el perfil se parece al de una mula. Mira lo que esos minutos valen.

> **Laboratorio interactivo: Cadena de mulas**
>
> Imagina que los 2 400,00 salieron. Retrasa el primer pago saliente de la primera cuenta, mueve cuánto tarda el aviso en congelar las cuentas, apuesta cuánto retraso hace falta y corre la cadena.
>
> Supón que los 2 400,00 salieron a las 16:14. Antes de correr: con el aviso a los 20 minutos, ¿cuánto retraso hace falta para recuperarlo todo?
>
> Se usa en la página: https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html#12-lab-3

## Redes de fraude: ver las relaciones entre cuentas, dispositivos y teléfonos como un grafo

Una mula sola parece un cliente cualquiera. Lo que delata a la red es lo que sus cuentas **comparten**: un teléfono de contacto, un dispositivo, una dirección. Eso se dibuja como un **grafo** (*graph*): **nodos** (*nodes*; cosas: cuentas, teléfonos, dispositivos) unidos por **aristas** (*edges*; relaciones: «usa», «le transfirió»). La matemática y las medidas de importancia están en [Aprendizaje automático, cap. 13](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html), con otra red simulada.

*Diagrama: **De registros sueltos a relaciones.** Las cuentas A, B y C no se conocen entre sí, pero C comparte un dispositivo con quien comparte un teléfono con las otras dos. Mirada fila por fila, la tabla no lo dice.* ([ver el diagrama](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html#12-diagrama-5))

Aurora estudia la red de los Halcones: **31 cuentas mula en 4 bancos** (Banco Ejemplo, Banco Ribereño, Banco Meridiano y Banco Albatros). Los teléfonos y dispositivos de las cuentas de otros bancos se conocen por lo que los cuatro aportaron a la lista compartida. Están unidas por **6 teléfonos** y **3 dispositivos**. A simple vista parecen seis grupos sin nada en común. Explórala y encuentra qué los une.

> **Laboratorio interactivo: Red de mulas**
>
> Toca cuentas, teléfonos y dispositivos para ver sus conexiones. Corta un nodo y mira en cuántos grupos queda la red. Cuando creas saber cuál conecta a la banda, pulsa «Este conecta a la banda».
>
> Círculos: cuentas. Cuadrados: teléfonos registrados. Rombos: dispositivos. Toca un nodo para ver sus conexiones (las de los dispositivos aparecen al tocarlos, a ellos o a una cuenta). Con «Cortar» lo sacas de la red.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html#12-lab-2

Hay una trampa frecuente: el nodo con más conexiones no siempre es el que sostiene la red. En un banco real, el teléfono de una oficina o la dirección de un edificio también tienen muchas. Y que un nodo conecte no lo vuelve culpable: sirve para **priorizar** la revisión de una persona, no para condenar.

### Práctica (en la terminal): Quién sostiene la telaraña

En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado.

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af12_red.py`. Usa el mismo grafo del laboratorio y solo la biblioteca estándar.

```
# La red de los Halcones: quién sostiene la telaraña.
from collections import deque

TAMAÑOS = {"T4": 9, "T1": 5, "T2": 4, "T3": 6, "T5": 4, "T6": 3}   # cuentas por teléfono
aristas, cuentas, grupos, n = [], [], {}, 0
for telefono, cuantas in TAMAÑOS.items():
    grupos[telefono] = []
    for _ in range(cuantas):
        n += 1
        c = f"C{n}"
        cuentas.append(c)
        grupos[telefono].append(c)
        aristas.append((c, telefono))
for i, telefono in zip((2, 4, 1, 3, 0, 2), TAMAÑOS):                # una cuenta de cada grupo
    aristas.append((grupos[telefono][i], "D3"))
aristas += [(grupos["T4"][i], "D1") for i in (0, 4, 5, 7)]
aristas += [(grupos["T3"][i], "D2") for i in (0, 1, 4)]

vecinos = {}
for a, b in aristas:
    vecinos.setdefault(a, set()).add(b)
    vecinos.setdefault(b, set()).add(a)

def grupos_sin(quitado):
    """Cuentas por componente conexo después de quitar un nodo (recorrido en anchura)."""
    visto, tamaños = {quitado}, []
    for inicio in vecinos:
        if inicio in visto:
            continue
        cola, cuantas = deque([inicio]), 0
        visto.add(inicio)
        while cola:
            u = cola.popleft()
            cuantas += u.startswith("C")
            for v in vecinos[u] - visto:
                visto.add(v)
                cola.append(v)
        if cuantas:
            tamaños.append(cuantas)
    return sorted(tamaños, reverse=True)

entidades = [x for x in vecinos if not x.startswith("C")]
print(f"{len(cuentas)} cuentas, {len(entidades)} teléfonos y dispositivos, {len(aristas)} aristas")
print("Más conexiones (grado):",
      sorted(entidades, key=lambda x: -len(vecinos[x]))[:3])
print(f"{'nodo':5}{'grado':>6}{'separadas':>11}  grupos que quedan")
for x in sorted(entidades, key=lambda x: (len(cuentas) - grupos_sin(x)[0]), reverse=True):
    g = grupos_sin(x)
    print(f"{x:5}{len(vecinos[x]):6}{len(cuentas) - g[0]:11}  {g}")
```

```
# Windows
python af12_red.py

# macOS y Linux
python3 af12_red.py
```

1. Antes de correrlo, predice si el nodo de más conexiones será el que más cuentas separa.
2. Agrega una arista `("C1", "D2")` y mira si cambia el resultado.

**Qué observar:** salen 31 cuentas, 9 entidades y 44 aristas. El teléfono `T4` tiene más conexiones (9), pero cortarlo separa solo 8 cuentas. El dispositivo `D3`, con 6, separa 22 y deja la red en seis grupos de 9, 6, 5, 4, 4 y 3. Ese es el puente. Los nodos `D1` y `D2`, que viven dentro de un solo grupo, no separan ninguna.

## Compartir entre bancos: consorcios, listas compartidas y avisos por la red de pagos inmediatos

Ningún banco ve toda la cadena. Por eso se comparte:

- **Aviso directo**: el banco de la víctima pide al que recibe que congele la cuenta. Banco Ejemplo lo hace por el canal de avisos de PagoAhora. En el mundo de la mensajería **ISO 20022** (el estándar internacional de mensajes financieros), pedir la devolución de un pago enviado tiene su propio mensaje, `camt.056`.
- **Listas y consorcios** (*consortia*): cuentas, dispositivos o identidades ya confirmados como fraude, que muchos miembros pueden consultar. En el Reino Unido, **Cifas** mantiene una base nacional de este tipo.
- **Devolución y rastreo**: en Brasil, el **MED** (*Mecanismo Especial de Devolução*, mecanismo especial de devolución) de **Pix**, los pagos inmediatos de ese país, permite, desde su segunda versión (2026), seguir el dinero por varias cuentas ([Banca, cap. 23](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html)).

*Diagrama: **El aviso en la tarde del 17.** ① El pago quedó frenado. ② Banco Ejemplo envía el aviso sobre la cuenta destino ③ a través de PagoAhora; ④ Banco Ribereño revisa y bloquea; ⑤ y ⑥ responde; ⑦ la cuenta queda anotada en la lista compartida con motivo y fecha, y ⑧ esa anotación caduca o se puede reclamar.* ([ver el diagrama](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html#12-diagrama-6))

El tiempo del caso: a las **16:24** Odalys marca la cuenta destino como mula y envía el aviso; a las **16:31** Banco Ribereño responde que la bloqueó. Como no salió nada de la cuenta de Patricia, el aviso sirve a la siguiente víctima.

Compartir tiene límites: hay secreto bancario y datos personales, así que cada lista necesita fecha, motivo, plazo y un camino para reclamar, porque una cuenta marcada por error deja a una persona fuera del sistema. Lo que además es obligación de **prevención de lavado** (reportar operaciones sospechosas) está en [Prevención de lavado y sanciones](https://aaramirez.github.io/prevencion-de-lavado/temario.html).

> **En la práctica.** Si una clienta llama diciendo «me pidieron pasar el dinero», nadie del banco debe discutir con ella ni culparla: que cuelgue, que marque el número impreso y que se frene la orden. Entrena al centro de contacto con los guiones de la estafa: la víctima suele defender al estafador porque cree que la está ayudando.

> **Un caso real.** Un banco de la región suele descubrir sus mulas por el patrón, no por la denuncia: cuentas recién abiertas que reciben varios pagos de personas sin relación y retiran en minutos. Congelarlas rápido protege a las siguientes víctimas, aunque la primera ya no recupere todo.

A fondo: [Aprendizaje automático, cap. 13 «Grafos y redes para detectar fraude»](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html).

**Lo que te llevas:** cuando el pago es inmediato, el motor tiene que proteger también a la clienta de sí misma y seguir el dinero más allá de su propio banco.

### Pruébate

- **¿Por qué la huella del dispositivo y la biometría no detienen el fraude del falso empleado?**
  Respuesta: Porque quien actúa es la propia clienta, desde su teléfono y con su rostro: lo que falla es la intención.
- **¿Qué hace distinto un aviso dinámico de uno genérico?**
  Respuesta: Habla de lo que el motor está viendo en esta operación, en vez de repetir un texto fijo que se cierra sin leer.
- **¿Para qué sirve una pausa de 30 minutos?**
  Respuesta: Para darle tiempo a la clienta de colgar y preguntar, que es lo que la estafa le quita.
- **¿Qué es una cuenta mula?**
  Respuesta: Una cuenta que recibe dinero robado y lo reenvía, prestada, engañada o creada con una identidad falsa.
- **¿Por qué el nodo con más conexiones no siempre es el que conecta la red?**
  Respuesta: Porque puede estar dentro de un solo grupo; importa qué se desconecta al quitarlo.
- **¿Qué permite el aviso entre bancos?**
  Respuesta: Congelar la cuenta destino antes de que el dinero salga y proteger a otras víctimas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se falsifica el número que aparece en la pantalla del teléfono y qué es STIR/SHAKEN?
   Pista: busca «caller ID spoofing STIR SHAKEN».
2. ¿Qué pena o responsabilidad tiene en tu país quien presta su cuenta como mula?
   Pista: busca «money mule» y el nombre de tu país.
3. ¿Qué contiene el mensaje `camt.056` y quién puede rechazar la devolución?
   Pista: busca «ISO 20022 camt.056 recall».
4. ¿Qué es la confirmación del beneficiario en un pago SEPA y qué respuestas puede dar?
   Pista: busca «verification of payee close match».

### Para saber más

- [PSR: protección y reembolso ante fraudes de pago autorizado (inglés)](https://www.psr.org.uk/information-for-consumers/app-fraud-reimbursement-protections) · regulador
- [Reglamento (UE) 2024/886 sobre transferencias inmediatas](https://eur-lex.europa.eu/eli/reg/2024/886/oj) · norma
- [Europol: las mulas de dinero (inglés)](https://www.europol.europa.eu/operations-services-and-innovation/public-awareness-and-prevention-guides/money-muling) · lectura
- [Cifas: la base compartida de fraude del Reino Unido (inglés)](https://www.cifas.org.uk/) · consorcio
- [Brasil: nuevas reglas de seguridad de Pix (portugués)](https://agenciabrasil.ebc.com.br/economia/noticia/2026-02/novas-regras-de-seguranca-do-pix-entram-em-vigor-veja-mudancas) · noticia oficial
