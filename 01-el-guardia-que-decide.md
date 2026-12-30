---
titulo: "El guardia que decide en milisegundos: qué es un motor antifraude"
curso: "Motores antifraude"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El guardia que decide en milisegundos: qué es un motor antifraude

*Lunes, 03:12. Alguien carga 89,00 en una tienda del exterior con la tarjeta de Patricia, que duerme. En menos de cincuenta milisegundos, un programa del banco decide si eso es suyo o no. Esta vez decide que sí.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html.

Lunes 10 de enero de 2028, 03:12. La tarjeta de crédito de **Patricia Rojas**, terminada en **4417**, carga **89,00** dólares en «GADGETSHOP*ONLINE», una tienda de electrónica del exterior (código de rubro, o **MCC**, *Merchant Category Code*, 5732). Patricia duerme. La tarjeta está en su cartera, sobre la mesa de noche.

En ese mismo instante, a muchos kilómetros de su casa, un programa de Banco Ejemplo recibe los datos de la compra: el monto, la hora, el país, el comercio, el aparato desde el que se hizo. Tiene menos tiempo del que dura un parpadeo. Mira lo que sabe de Patricia y le pone una nota de riesgo de **412**, en una escala de 0 a 999. La nota queda por debajo del corte, y la compra sale **aprobada**.

El martes 11 a las 07:50, Patricia ve el cargo en su app y toca «No reconozco esta compra». **Odalys Montiel**, analista de fraude del banco, abre el caso. Y **Maritza Colmenares**, la gerenta de prevención de fraude, hace la pregunta que dará vueltas en todo este curso: «¿Por qué no lo frenamos?».

## La analogía del portero de un edificio: conoce a los vecinos, desconfía del extraño y no puede tardar

> **Imagínalo así.** El portero de un edificio de apartamentos lleva años en la puerta. Saluda sin mirar a la señora del cuarto piso que sale a las siete. Si llega a las tres de la mañana un desconocido que dice venir a buscar un paquete para ella, pregunta. Si es un repartidor que viene todos los jueves, lo deja pasar. No puede pedirle documento a todo el mundo, porque la gente haría fila en la vereda y se quejaría. Y no puede dejar pasar a cualquiera, porque al mes le vaciarían un apartamento.

Un **motor antifraude** (*fraud detection engine*) es ese portero hecho programa. Conoce a sus vecinos (la historia de cada clienta), sospecha del que no encaja y tiene que decidir rápido. La analogía se rompe en tres puntos, y conviene tenerlos presentes:

| El portero | El motor antifraude |
|---|---|
| Ve una puerta y unos pocos vecinos | Ve millones de clientes a la vez |
| Puede tardar un minuto en preguntar | Tiene **milisegundos** (milésimas de segundo) |
| Reconoce caras | Solo ve datos: números, horas, países, aparatos |

Banco Ejemplo llama a su motor **Centinela**. Es un nombre interno: por debajo es una plataforma comprada en 2019 a un proveedor del mercado, con las reglas que escribe el banco y, desde 2022, modelos propios encima del que trae el proveedor. No es un robot que «sabe» quién es el ladrón. Es un sistema que compara y puntúa.

## El mapa en una página: dónde va el motor en la autorización y en la banca digital

El panorama completo, con todos sus tipos de fraude, está en [Cómo funciona un banco, cap. «Detección de fraude»](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html). Este curso lo abre pieza por pieza. Aquí va solo el mapa.

Centinela no es un sistema aparte al que alguien manda un informe. Está **en el camino** de la operación, y el camino depende del canal:

- En una compra con tarjeta, el dato viaja del comercio al **adquirente** (*acquirer*, el banco del comercio), a la red de tarjetas y a **Procesadora Ejemplo**, la empresa que procesa las tarjetas por cuenta de Banco Ejemplo. Antes de aprobar, la procesadora le pregunta a Centinela. A esto se le llama **autorización** (*authorization*): la respuesta que dice si la compra pasa. El recorrido completo está en [Procesadores de tarjetas, cap. 7](https://aaramirez.github.io/procesadores-de-tarjetas/07-la-autorizacion-paso-a-paso.html).
- En la banca digital (app y web), Centinela mira una transferencia **antes de enviarla**, y también los inicios de sesión y los cambios de datos (teléfono, correo, clave). Una transferencia inmediata viaja por **PagoAhora**, la red de pagos inmediatos del país; los detalles están en [Switch transaccional, cap. 7](https://aaramirez.github.io/switch-transaccional/07-pagos-inmediatos.html). Detrás de la app están el **core** (*core banking*, el sistema central que lleva cuentas y saldos) y el ***switch*** (el programa que enruta los pagos hacia otros bancos y redes).

El tiempo que se le da cambia según el camino: **50 milisegundos** en tarjetas, **150** en PagoAhora y **100** en un inicio de sesión.

*Diagrama: **Dónde se sienta Centinela.** A la izquierda, el camino de una compra con tarjeta; a la derecha, el de la banca digital. Las flechas verdes son las consultas al motor, con el tiempo que tiene para contestar cada una. El motor no está detrás de todo, haciendo un resumen mensual: está en medio, y el camino espera su respuesta.* ([ver el diagrama](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html#01-diagrama-1))

Ahora, el cargo de 89,00 salto a salto:

1. El comercio del exterior pide cobrar 89,00 a la tarjeta.
2. La red lleva la solicitud de autorización (el mensaje **ISO 8583** `0100`, el formato con el que hablan las tarjetas, explicado en [Cómo funciona un banco, cap. 13](https://aaramirez.github.io/banca/13-iso-8583.html)) hasta Procesadora Ejemplo.
3. La procesadora revisa que la tarjeta esté activa y haya límite.
4. La procesadora le pregunta a Centinela: ¿es ella?
5. Centinela puntúa: **412**. La matriz del banco para compras sin tarjeta presente dice **aprobar** por debajo de 600.
6. Sale la respuesta `0110` con el código `00` (aprobada), y vuelve al comercio.

*Diagrama: **El cargo de las 03:12, de punta a punta.** Las columnas son los participantes; el tiempo baja. Las flechas continuas son preguntas y las punteadas, respuestas. El paso 6 es Centinela pensando: ahí ocurre la nota de 412.* ([ver el diagrama](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html#01-diagrama-2))

¿Por qué 412 y no 900? Había señales en contra: un aparato que Patricia nunca había usado, un país que no era el suyo, la hora y que la tienda no pidió **3-D Secure** (*Three-Domain Secure*, el paso en el que el banco confirma que quien compra en línea es el dueño). Pero el monto era bajo, otras tarjetas habían comprado en ese comercio sin reclamos y la 4417 no tenía fraude anterior. Los datos de la tarjeta venían de una filtración en otro comercio, no de un descuido de Patricia; para el motor, la compra era una más de las miles de compras raras que resultan ser verdaderas. La matriz aprueba bajo 600.

## Prevenir, detectar y responder: las tres tareas y en qué momento ocurre cada una

Proteger el dinero de Patricia no es un solo trabajo. Son tres, y ocurren en momentos distintos.

En la tabla aparecen cuatro defensas: el **chip** (*chip*, el microprocesador de la tarjeta, difícil de copiar), el **PIN** (*Personal Identification Number*, la clave numérica de la tarjeta), las **llaves de acceso** (*passkeys*, entrar con la huella o el rostro en vez de una clave) y los **tokens** (*tokens*, números sustitutos de la tarjeta, como el de la billetera del teléfono).

| Tarea | En inglés | Cuándo | Ejemplos |
|---|---|---|---|
| **Prevenir** | *prevention* | antes de la operación | el chip de la tarjeta, las llaves de acceso de la app, los límites, las alertas |
| **Detectar** | *detection* | mientras se decide, en milisegundos | Centinela puntúa la compra y decide |
| **Responder** | *response* | después, en minutos o semanas | bloquear la tarjeta, devolver el dinero, investigar, corregir la regla |

*Diagrama: **Tres tareas, tres relojes.** Se lee de arriba abajo. A la izquierda, la tarea y su momento; a la derecha, con qué se hace. Detectar es la única que tiene un reloj de milisegundos.* ([ver el diagrama](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html#01-diagrama-3))

Prevenir es lo más barato: si una tarjeta no se puede copiar, no hay nada que detectar. Cómo funciona la app por dentro, con sus llaves de acceso, está en [Banca digital y omnicanal, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html). Ninguna prevención es perfecta, así que hay que detectar. Y ninguna detección es perfecta, así que hay que saber responder: en el caso de enero, **Rubí Tarazona**, de disputas, bloqueó la 4417 el martes, abonó un crédito provisional el miércoles y el jueves envió el **contracargo** (*chargeback*, el reverso que el banco le reclama al comercio), que se cuenta en [Procesadores de tarjetas, cap. 12](https://aaramirez.github.io/procesadores-de-tarjetas/12-contracargos.html). El miércoles Patricia tenía tarjeta nueva, terminada en **0181**.

## Las piezas del motor: eventos, datos, reglas, modelos, decisión, casos

Si abres Centinela encuentras seis piezas. Cada una tiene su capítulo más adelante.

1. **Eventos** (*events*): cada cosa que pasa y hay que mirar: un pago, una transferencia, una sesión, un cambio de teléfono.
2. **Datos** (*data*): lo que se le agrega al evento. La historia de Patricia, el aparato, el comercio, las listas. Muchos se guardan en un **almacén de variables** (*feature store*), una memoria rápida donde están los datos ya calculados.
3. **Reglas** (*rules*): condiciones escritas por personas: «si hay más de tres compras mínimas en diez minutos, frenar».
4. **Modelos** (*models*): programas que aprendieron de operaciones pasadas cuáles se parecían a un fraude y devuelven una **puntuación** (*score*): la nota de 0 a 999.
5. **Decisión** (*decision*): con la puntuación y las reglas, **aprobar**, **retar** (pedir una prueba más, como confirmar en la app) o **rechazar**.
6. **Casos** (*cases*): lo que una persona revisa después, como el reclamo de Patricia.

*Diagrama: **Las piezas y el ciclo.** De arriba abajo, el camino de un evento. La flecha punteada de la izquierda es la más olvidada: la decisión de la analista, la etiqueta, vuelve a los datos y a las reglas. Un motor que no recibe esa vuelta deja de aprender.* ([ver el diagrama](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html#01-diagrama-4))

En enero, Banco Ejemplo tenía **412 reglas** activas, y de un tercio de ellas nadie sabía quién era el dueño. El capítulo 4 las ordena. El equipo que las cuida son **12 analistas** en tres turnos (Odalys está en el de día), con **Aurora Salcedo** y otra científica de datos.

> **En la práctica.** Cuando alguien del banco dice «el antifraude rechazó a un cliente», pregunta qué pieza actuó. Pudo ser una **regla** («tarjeta bloqueada», que no necesita puntaje), la **puntuación** por encima del corte o una **analista** que la frenó a mano. Cada una se arregla distinto, y cada una deja rastro en la pantalla del caso.

## Las dos pérdidas: el fraude que se escapa y la clienta honesta que se frena

Maritza pregunta por qué no se frenó el cargo de 89,00. La respuesta corta es: porque se podía, pero a un precio.

El motor puede equivocarse hacia dos lados:

- **Fraude que se escapa** (en jerga, **falso negativo**, *false negative*): aprueba algo que no debía. Se pierde el dinero y queda el trabajo de reclamar.
- **Falsa alarma** (**falso positivo**, *false positive*): frena o reta algo legítimo. La clienta queda mirando «rechazada» en la caja, llama al **0800-555-0200** y a veces guarda la tarjeta en un cajón.

*Diagrama: **Cuatro resultados, dos pérdidas.** Las filas dicen qué era la operación; las columnas, qué hizo el motor. Las casillas rojas son las dos pérdidas. Las flechas de abajo dicen lo que pasa al mover el corte: no se pueden bajar las dos a la vez.* ([ver el diagrama](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html#01-diagrama-5))

Bajar el corte para atrapar el cargo de Patricia significa frenar también a todas las personas honestas cuyas compras puntúan 412 o más. La primera práctica del capítulo lo cuenta con números inventados; el capítulo 8 lo hace en serio, con precio en cada error. Un motor no busca **cero** fraude: busca la menor suma de pérdida y molestia.

> **Laboratorio interactivo: El portero: decide tú**
>
> Vas a recibir veinte operaciones, una por una, con lo que sabe el motor. Decide aprobar o frenar, sin saber si fueron fraude. Una ya la conoces, el cargo de las 03:12: decide como si no supieras el final. Al terminar, mira tu marcador: cuánto fraude detuviste, a cuántas clientas honestas molestaste y cuánto tardaste en decidir.
>
> Veinte operaciones simuladas. Ves lo mismo que ve el motor; no ves si fue fraude. En la vida real el fraude es una operación de cada miles: aquí hay muchos más a propósito.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html#01-lab-1

### Práctica (en la terminal): Prepara tu carpeta y juega con el corte

Vas a crear la carpeta `antifraude`, con un entorno virtual (*virtual environment*, una instalación de Python aislada para este proyecto), que usan las prácticas de todo el curso, y un programa que puntúa operaciones simuladas. Necesitas [Python 3](https://www.python.org/downloads/). Usa solo la biblioteca estándar y no envía nada por la red.

```
# Windows (PowerShell)
mkdir $HOME\antifraude
cd $HOME\antifraude
python -m venv .venv
.venv\Scripts\Activate.ps1

# macOS y Linux
mkdir -p ~/antifraude
cd ~/antifraude
python3 -m venv .venv
source .venv/bin/activate
```

Si PowerShell no deja activar el entorno, ejecuta `Set-ExecutionPolicy -Scope Process RemoteSigned` (vale solo para esa ventana) y repite la activación.

Guarda en la carpeta este programa como `af01_portero.py`.

```
# Un portero de juguete: puntúa operaciones y cuenta las dos pérdidas. Todo es simulado.
import random

random.seed(2028)

# 1. El cargo de 89,00 del 10-1-2028 a las 03:12, parte por parte
SENALES = [
    ("punto de partida", 150),
    ("dispositivo que ella nunca usó", 140),
    ("país que ella nunca usó", 120),
    ("de madrugada", 70),
    ("en línea y sin 3-D Secure", 40),
    ("monto bajo", -60),
    ("comercio visto en otras tarjetas sin reclamos", -40),
    ("la tarjeta no tiene fraude anterior", -8),
]
puntos = 0
print("El cargo de 89,00 en GADGETSHOP*ONLINE")
for nombre, valor in SENALES:
    puntos += valor
    print(f"  {valor:+5d}  {nombre}")
print(f"  puntuación: {puntos}")

# 2. Cien mil operaciones: 99 900 honestas y 100 fraudes
def puntuacion(media, dispersion):
    return min(999, max(0, round(random.gauss(media, dispersion))))

honestas = [puntuacion(180, 130) for _ in range(99_900)]
fraudes = [puntuacion(620, 220) for _ in range(100)]

print("\nCorte  fraudes detenidos  fraudes que pasan  honestas frenadas")
for corte in (400, 600, 850):
    detenidos = sum(p >= corte for p in fraudes)
    frenadas = sum(p >= corte for p in honestas)
    print(f"{corte:5d} {detenidos:18d} {len(fraudes) - detenidos:18d} {frenadas:18d}")
```

Con el entorno activado:

```
python af01_portero.py
```

1. Mira cómo se arman los 412 puntos. Cambia el valor de «monto bajo» a `0` y vuelve a ejecutar.
2. Mira la segunda tabla y prueba agregar el corte `300`.

**Qué observar:** con los valores originales salen **412** puntos. Sin el descuento por monto bajo serían 472, todavía bajo 600. En la tabla, el corte 400 detiene 85 de 100 fraudes (y frenaría el cargo de Patricia), pero molesta a **4 609** personas honestas; el 600 detiene 60 y molesta a 59; el 850 detiene 18 y no molesta a nadie. Son operaciones inventadas: los puntos de cada señal son una ilustración; en los capítulos 4 y 6 verás cómo las reglas y los modelos los calculan de verdad.

## Fraude y lavado no son lo mismo: víctima frente a cómplice

El **fraude** (*fraud*) quita dinero a alguien mediante engaño o robo: hay una víctima y quiere que se lo devuelvan. El **lavado** (*money laundering*) esconde de dónde salió un dinero ilegal para que parezca limpio: quien mueve el dinero suele ser parte de la operación y no hay alguien que llame a reclamar.

|  | Fraude | Lavado |
|---|---|---|
| Quién perjudica | a una persona o a un banco concreto | al sistema financiero y a la sociedad |
| Reloj | segundos: hay que frenar antes de que salga | días y semanas: se mira el patrón |
| Qué se hace | frenar, avisar, reponer | investigar y reportar al supervisor |

Los dos se cruzan en las **cuentas mula** (*money mule accounts*), cuentas que reciben el dinero robado y lo pasan a otra: el fraude las usa y el lavado las persigue. Este curso trata del fraude; la otra mitad está en [Prevención de lavado y sanciones](https://aaramirez.github.io/prevencion-de-lavado/temario.html) y en [Cómo funciona un banco, cap. 24](https://aaramirez.github.io/banca/24-prevencion-de-lavado.html). La mula vuelve en el capítulo 12.

## El banco ficticio, la clienta, la analista y la banda: el ejemplo que recorre el curso

Todo lo que viene ocurre en el mismo barrio de ejemplos.

| Quién | Su papel |
|---|---|
| **Banco Ejemplo** | un banco mediano de la región, con app, web, tarjetas y PagoAhora |
| **Patricia Rojas** | la clienta: farmacéutica, paga, compra en línea, viaja y transfiere |
| **Maritza Colmenares** | gerenta de prevención de fraude: dueña de Centinela, del presupuesto, de los umbrales y del comité de reglas |
| **Odalys Montiel** | analista de fraude del turno de día: revisa lo que Centinela marca, llama a clientes y escribe reglas |
| **Aurora Salcedo** | científica de datos del equipo: perfiles, modelos y grafos |
| **Los Halcones** | la banda: compra datos, prueba tarjetas, roba la línea del celular, toma cuentas, llama haciéndose pasar por el banco y recluta mulas |

El año del caso es **2028**. El curso empieza con el cargo de 89,00 que Centinela dejó pasar y termina con una llamada en noviembre, cuando alguien intenta que Patricia mueva su propio dinero. En cada capítulo, los Halcones prueban una jugada y el motor tiene una pieza para contestarla.

> **Un caso real.** Un banco mediano de la región medía su antifraude solo por el fraude detenido. El tablero mejoraba mes a mes, hasta que la atención telefónica avisó que las llamadas por tarjetas rechazadas se habían multiplicado. Desde entonces, el tablero muestra las dos pérdidas juntas: lo que se escapó y a cuántas personas se frenó sin razón.

**Lo que te llevas:** Un motor antifraude no busca cero fraude: busca la menor suma de pérdida y molestia dentro de unos pocos milisegundos.

### Pruébate

- **¿Qué respondió Centinela al cargo de 89,00 y por qué?**
  Respuesta: Aprobó: la puntuación fue 412, por debajo de 600. Pesaron el dispositivo y el país nuevos, pero el monto era bajo, el comercio no tenía reclamos y la tarjeta no tenía fraude anterior.
- **¿Qué tres tareas protegen el dinero y en qué momento ocurren?**
  Respuesta: Prevenir (antes), detectar (mientras se decide, en milisegundos) y responder (después).
- **¿Cuáles son las dos pérdidas del motor?**
  Respuesta: El fraude que se escapa (falso negativo) y la clienta honesta frenada (falso positivo).
- **¿Cuánto tiempo tiene Centinela en una compra con tarjeta y en un pago por PagoAhora?**
  Respuesta: 50 y 150 milisegundos.
- **¿En qué se distingue el fraude del lavado?**
  Respuesta: El fraude quita dinero a una víctima; el lavado esconde de dónde viene un dinero ilegal. Se cruzan en las cuentas mula.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién asigna el código de rubro (MCC) a un comercio y qué pasa si está mal puesto?
   Pista: busca «merchant category code misclassification».
2. ¿Qué es un «contracargo» y quién termina pagando cuando la compra no se autenticó?
   Pista: mira cómo lo explica tu banco o una red de tarjetas.
3. ¿Cuánto es un parpadeo, medido en milisegundos, y qué tanto cambia de una persona a otra?
   Pista: busca «duración del parpadeo humano».
4. ¿Cómo se filtran los datos de las tarjetas de un comercio y cómo se entera un banco?
   Pista: busca «common point of purchase» en tarjetas.

### Para saber más

- [Cómo funciona un banco, cap. 23: detección de fraude](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html) · el panorama que este curso abre
- [Procesadores de tarjetas, cap. 7: la autorización paso a paso](https://aaramirez.github.io/procesadores-de-tarjetas/07-la-autorizacion-paso-a-paso.html) · dónde se consulta al motor
- [EBA y BCE: informe conjunto sobre fraude en los pagos (inglés)](https://www.eba.europa.eu/publications-and-media/press-releases/joint-eba-ecb-report-payment-fraud-strong-authentication-remains-effective-fraudsters-are-adapting) · cifras europeas
