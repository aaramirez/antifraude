---
titulo: "Tipos de fraude: qué se roba y por dónde se entra"
curso: "Motores antifraude"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tipos de fraude: qué se roba y por dónde se entra

*Jueves 3 de febrero de 2028. Maritza pone en la pantalla del comité cuánto perdió Banco Ejemplo por fraude en 2027 y por qué puerta entró cada dólar. La puerta grande ya no es la tarjeta copiada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html.

Jueves 3 de febrero de 2028. **Maritza Colmenares** entra a la sala del comité con una sola lámina. En 2027, Banco Ejemplo perdió por fraude **2,40 millones** de dólares antes de recuperar nada. Las cifras son simuladas, como todas las del curso.

Alguien del comité pregunta por las tarjetas clonadas, que eran el miedo de siempre. Maritza señala la cuarta barra: la tarjeta presente fue apenas el **12 %**. La primera, las compras sin tarjeta, el **46 %**. «No es que hayan dejado de robarnos», dice. «Cambiaron de puerta».

*Diagrama: **El mapa de 2027.** Pérdida bruta (lo que salió antes de recuperar) por tipo de fraude. Recuperado con **contracargos** (*chargebacks*, reversos que el banco le reclama al comercio) y retenciones: 0,62 millones; pérdida neta, 1,78 millones.* ([ver el diagrama](https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html#02-diagrama-1))

Solo en tarjetas, el fraude confirmado fue de **1,392 millones** sobre un volumen de unos **6 360 millones** al año: **2,2 puntos básicos**. Un **punto básico** (*basis point*) es la centésima parte de un uno por ciento: aquí, unos 2 centavos de fraude por cada 100 dólares comprados. Para comparar, el informe conjunto de la **Autoridad Bancaria Europea** (*European Banking Authority*, EBA) y el **Banco Central Europeo** (BCE, *European Central Bank*) ([EBA-BCE](https://www.ecb.europa.eu/press/pr/date/2025/html/ecb.pr251215~e133d9d683.en.html)) midió **0,033 %** (3,3 puntos básicos) para las tarjetas europeas en 2024.

Este capítulo recorre las seis puertas de la lámina. De cada una importa la **cadena**: los pasos que da el ladrón para llegar al dinero.

Antes de leerlas, prueba armar cinco con lo que ya intuyes. Tres palabras que vas a encontrar: el **PIN** (*Personal Identification Number*) es la clave numérica de la tarjeta; la **SIM** (*Subscriber Identity Module*) es el chip del celular que lleva su número; y una **cuenta mula** (*money mule account*) es la que recibe el dinero robado y lo pasa a otra.

> **Laboratorio interactivo: La cadena: arma los pasos y marca dónde cortar**
>
> Elige un fraude, ordena sus pasos y después marca en qué eslabones podía cortarlo el banco. Hay cinco fraudes distintos.
>
> Primero ordena: toca los pasos en el orden en que ocurren. Después marca en cuáles podía cortar el banco.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html#02-lab-1

## Tarjeta presente: clonación, tarjeta robada y por qué el chip cambió el mapa

> **Imagínalo así.** Una llave antigua se copia con molde: con ver el metal, alguien hace otra igual. Una llave con chip, en cambio, conversa con la cerradura y contesta una pregunta nueva cada vez. Copiar la llave ya no alcanza, porque no se copia lo que contesta.

En una compra con **tarjeta presente** (*card present*, **CP**) la tarjeta toca un terminal o un cajero. Hay dos fraudes principales:

- **Clonación** (*cloning* o *skimming*, raspar): un lector escondido copia la **banda magnética** (la franja oscura del reverso, con datos fijos) y alguien graba una tarjeta falsa.
- **Tarjeta perdida o robada** (*lost or stolen*): el plástico original en manos de otro, a veces con el PIN.

El **chip** (**EMV**, el estándar de Europay, Mastercard y Visa para tarjetas con microprocesador) genera un código distinto en cada compra: un **criptograma** (*cryptogram*). Una copia de la banda no sabe producirlo. Por eso la tarjeta clonada solo funciona donde todavía se lee la banda, a menudo en el exterior. El chip no impide que alguien use una tarjeta robada con su PIN: eso lo resuelve el bloqueo rápido, el mismo que salvó a Patricia la noche del 18 de abril de 2027 cuando intentaron comprar en línea con su tarjeta robada (contado en [Cómo funciona un banco, cap. 23](https://aaramirez.github.io/banca/23-deteccion-de-fraude.html)).

*Diagrama: **La tarjeta copiada.** El ladrón nunca tiene la tarjeta: tiene una copia de la banda y el PIN. El paso 4 es el único en el que el banco **emisor** (*issuer*, el que entregó la tarjeta) puede notar algo: una operación por banda, lejos de donde está la clienta.* ([ver el diagrama](https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html#02-diagrama-2))

Un lector escondido en un cajero deja una huella: muchas tarjetas que aparecen en el fraude tienen en común haber pasado por el mismo equipo. Se llama **punto de compromiso** (*common point of purchase*), y en junio de 2027 Banco Ejemplo encontró uno en el cajero `BEJ00093`, con 100 tarjetas con fraude ([Cajeros automáticos, cap. 12](https://aaramirez.github.io/cajeros-automaticos/12-reclamos-y-fraude.html)).

## Tarjeta no presente: datos robados, pruebas de tarjeta y comercio electrónico

Con la compra en línea o por teléfono no hay chip que conteste. Se llama **tarjeta no presente** (*card not present*, **CNP**) y basta con el número, el vencimiento y el código de seguridad. Es la puerta más grande: el informe europeo atribuye a las compras remotas alrededor del **83 %** del valor del fraude con tarjeta en 2024, y dentro de ellas, más de la mitad (**56 %**) al robo de los datos de la tarjeta.

La cadena tiene dos pasos que se repiten: **conseguir** y **probar**. Los datos llegan de una filtración de un comercio, de un correo falso o de un programa espía, y se venden por paquetes. Antes de gastarlos en algo caro, hay que saber cuáles sirven: el ladrón hace decenas de compras mínimas. Se llama **prueba de tarjetas** (*card testing*). El 12 de diciembre de 2027 alguien lanzó 1 000 intentos de 1,00 contra la tienda en línea Barro y Telar y aprobaron 41 ([Pasarelas de pago, cap. 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html)). El cargo de 89,00 de Patricia fue de la misma familia: datos salidos de una filtración.

*Diagrama: **Del dato robado a la mercadería.** Siete mensajes entre la banda y la tienda grande. La prueba de 1,00 (paso 3) es la señal más barata de ver: pocas cosas explican muchas compras mínimas seguidas en un mismo comercio.* ([ver el diagrama](https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html#02-diagrama-3))

La defensa principal en línea es **3-D Secure** (*Three-Domain Secure*), un paso en el que el banco emisor confirma que quien compra es el dueño; [Pasarelas de pago, cap. 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html) lo abre mensaje por mensaje.

## Toma de cuenta (*account takeover*): la credencial robada y el cambio de teléfono

En la **toma de cuenta** (*account takeover*, **ATO**) el ladrón no compra con datos sueltos: **entra** como si fuera la clienta. Con su clave y su código puede cambiar el correo y el teléfono, sacar tarjetas virtuales y vaciar la cuenta.

La cadena típica: un correo o mensaje falso que imita al banco y pide la clave (en inglés, ***phishing***, «pesca»); luego, el código que llega por mensaje. Para quedarse con ese código, la banda consigue un **duplicado de la SIM** (*SIM swap*): convence a la operadora de que emita una tarjeta SIM nueva con el número de la víctima. Desde ese momento, los mensajes llegan al ladrón y a la clienta se le cae la señal. El FBI publicó en 2022 un [aviso sobre este robo](https://www.ic3.gov/PSA/2022/PSA220208), y en Estados Unidos la comisión de comunicaciones adoptó en 2023 una norma que pide a las operadoras verificar al cliente antes de cambiar una SIM ([texto oficial](https://www.federalregister.gov/documents/2023/12/08/2023-26338/protecting-consumers-from-sim-swap-and-port-out-fraud)).

En Banco Ejemplo, Patricia tiene **llaves de acceso** (*passkeys*, una forma de entrar sin clave escrita, con la huella o el rostro) desde octubre de 2027. Eso cierra una parte de la puerta, no toda. El capítulo 11 cuenta un intento contra su línea en octubre.

## Ingeniería social: la víctima que autoriza el pago engañada

La **ingeniería social** (*social engineering*) no rompe nada: convence a una persona de que haga ella misma lo que el ladrón quiere. El caso más costoso es el **fraude de pago autorizado** (**APP**, *authorised push payment*): la clienta abre su app, pasa la **biometría** (*biometrics*, la huella o el rostro), escribe el monto y envía el dinero a la cuenta del ladrón. Para el sistema, todo es correcto.

En el informe europeo, la **manipulación de quien paga** explicó el **74 %** del valor del fraude en transferencias en 2024, contra 65 % en 2023. Y los usuarios asumieron alrededor del 85 % de las pérdidas por transferencias.

*Diagrama: **Dos caminos hacia la misma cuenta mula.** Arriba (pasos 1 a 4), la toma de cuenta: el ladrón entra y transfiere solo. Abajo (5 a 7), la estafa por teléfono: la clienta hace la transferencia. El segundo camino es más difícil de frenar, porque el aparato y la clave son los de siempre.* ([ver el diagrama](https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html#02-diagrama-4))

> **Imagínalo así.** En la toma de cuenta, alguien te copió la llave y entró. En la estafa del falso empleado, alguien te convenció de abrirle la puerta, alzar la caja fuerte y entregársela. Las cerraduras funcionaron.

## Fraude en la solicitud: identidades falsas, robadas y sintéticas

El **fraude en la solicitud** (*application fraud*) pasa cuando el ladrón **abre** algo que no le corresponde: una cuenta, una tarjeta, un crédito. Usa tres tipos de identidad:

- **Falsa**: documentos inventados de principio a fin.
- **Robada** (*identity theft*): la de una persona real.
- **Sintética** (*synthetic identity*): una mezcla de datos reales y falsos que no corresponde a nadie. La Reserva Federal de Estados Unidos la define como combinar datos personales para [fabricar una persona o una entidad](https://fedpaymentsimprovement.org/strategic-initiatives/payments-security/synthetic-identity-payments-fraud/) con el fin de obtener un beneficio deshonesto.

La sintética es paciente: paga bien durante meses, gana límite y un día lo gasta todo. Como no existe la víctima, nadie reclama y se confunde con una cartera que no pagó. La verificación de identidad regulada (documento, selfie con prueba de vida) se explica en [Prevención de lavado y sanciones](https://aaramirez.github.io/prevencion-de-lavado/temario.html).

## Fraude interno y fraude de comercio cómplice

En el **fraude interno** (*internal fraud*) un empleado usa su acceso legítimo: mira datos que no le tocan, cambia un teléfono o autoriza algo. En el **comercio cómplice** (*collusive merchant*), un negocio registra ventas que no hubo, o devuelve a otra tarjeta, y se reparte el dinero. Es la porción más chica de la lámina (2 %) y la más delicada de investigar, porque quien lo hace conoce los controles. Se defiende con separación de funciones (quien pide no aprueba), registros de cada acceso y revisión de patrones por empleado y por comercio.

*Diagrama: **Las dos cadenas que no empiezan con un robo de datos.** A la izquierda, la identidad sintética; a la derecha, el acceso legítimo mal usado. Ambas tardan meses y se descubren tarde.* ([ver el diagrama](https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html#02-diagrama-5))

## La cadena del fraude: conseguir datos, probarlos, usarlos y sacar el dinero

Las seis puertas comparten una forma. Casi todo fraude recorre cuatro eslabones (compáralos con los cortes que marcaste en el laboratorio del principio):

| Eslabón | En inglés | Qué hace la banda | Qué puede hacer el banco |
|---|---|---|---|
| Conseguir datos | *harvest* | filtraciones, correos falsos, lectores escondidos | avisos y vigilancia de puntos de compromiso |
| Probarlos | *test* | compras mínimas, intentos de inicio de sesión | reglas de velocidad |
| Usarlos | *use* | compras, transferencias, altas | puntuación, reto, pausa |
| Sacar el dinero | *cash out* | cajeros, mulas, reventa | congelar, avisar al otro banco |

El banco no necesita ganar en los cuatro: con **cortar uno**, la cadena se rompe. Y conviene cortar temprano, porque el dinero es cada vez más difícil de alcanzar.

## El desplazamiento: cuando se cierra una puerta, el fraude se muda a otra

> **Imagínalo así.** Pones rejas en las ventanas de la planta baja y los ladrones empiezan a subir por el balcón. La reja sirvió, pero el barrio no se volvió más seguro por arte de magia: cambió el camino.

El fenómeno se llama **desplazamiento del fraude** (*fraud displacement*): al endurecer una puerta, parte de los intentos se mueve a la más débil.

> **Laboratorio interactivo: Desplazamiento: cierra puertas y mira dónde reaparece**
>
> Antes de tocar nada, predice qué canal crecerá cuando llegue el chip. Activa el chip, la segunda clave y los avisos uno por uno y observa las barras.
>
> Miles de dólares al año. Cifras inventadas para el laboratorio, no son de Banco Ejemplo. La raya marca dónde estaba cada canal al empezar.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html#02-lab-2

En los países que adoptaron el chip, la copia de la banda cayó y las compras en línea y en el exterior concentraron más fraude. El informe europeo ve el mismo patrón hoy: la tasa de fraude con tarjeta fue unas **17 veces** más alta cuando el comercio estaba fuera del espacio europeo (donde la **autenticación reforzada**, *Strong Customer Authentication* o **SCA**, pedir dos pruebas distintas de que es el dueño, no siempre es obligatoria) que en las compras dentro del mismo país.

*Diagrama: **El fraude se muda.** Cada cierre (chip, segunda clave, llaves de acceso y alertas) empuja una parte a la puerta siguiente. La última puerta es la persona.* ([ver el diagrama](https://aaramirez.github.io/antifraude/02-tipos-de-fraude.html#02-diagrama-6))

Por eso el equipo de Maritza no celebra cuando un tipo de fraude baja: mira cuál subió. En el comité del 3 de febrero, su pedido fue explícito: seguir los seis tipos cada mes, no solo el total.

### Práctica (en la terminal): Arma el mapa de fraude de 2027

En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado, vas a reconstruir la lámina de Maritza y a calcular qué gana el banco si cierra la puerta más grande.

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda este programa como `af02_mapa.py`.

```
# El mapa de fraude de 2027 de Banco Ejemplo (simulado). Cifras en dólares.
TOTAL = 2_400_000
MAPA = {
    "tarjeta no presente": 46,
    "ingeniería social (pago autorizado)": 20,
    "toma de cuenta": 14,
    "tarjeta presente": 12,
    "fraude en la solicitud": 6,
    "interno y comercio cómplice": 2,
}
RECUPERADO = 620_000
VOLUMEN_TARJETAS = 530_000_000 * 12

def miles(n):
    return f"{n:,}".replace(",", " ")

print("Pérdida bruta de 2027")
for tipo, pct in MAPA.items():
    monto = TOTAL * pct // 100
    print(f"  {tipo:38} {pct:3d} %  {miles(monto):>10}  {'#' * (pct // 2)}")
print(f"  {'total':38} {sum(MAPA.values()):3d} %  {miles(TOTAL):>10}")
print(f"\nRecuperado: {miles(RECUPERADO)}  ·  pérdida neta: {miles(TOTAL - RECUPERADO)}")

tarjetas = TOTAL * (MAPA["tarjeta no presente"] + MAPA["tarjeta presente"]) // 100
pb = tarjetas / VOLUMEN_TARJETAS * 10_000
print(f"\nFraude en tarjetas: {miles(tarjetas)} sobre {miles(VOLUMEN_TARJETAS)}")
print(f"Son {pb:.1f} puntos básicos".replace(".", ",") + " (centavos por cada 100 dólares)")

# 3. ¿Qué pasa si se cierra la puerta grande y parte se muda?
CERRADO = 0.40      # fracción del fraude no presente que se logra cortar
MUDADO = 0.50       # de lo cortado, cuánto reaparece como ingeniería social
cortado = TOTAL * MAPA["tarjeta no presente"] // 100 * CERRADO
ahorro = cortado * (1 - MUDADO)
print(f"\nCortando el {CERRADO * 100:.0f} % del fraude no presente: {miles(round(cortado))} menos en esa puerta")
print(f"Se muda el {MUDADO * 100:.0f} % a la llamada engañosa ({miles(round(cortado * MUDADO))}): el ahorro real es {miles(round(ahorro))}")
```

```
python af02_mapa.py
```

1. Cambia `MUDADO` a `0.0` y a `1.0` y compara.
2. Cambia `CERRADO` a `0.80`: ¿cuánto se mudaría ahora a la ingeniería social?

**Qué observar:** con los valores originales, la tarjeta no presente pesa 1 104 000 y la ingeniería social 480 000; la pérdida neta es 1 780 000 y el fraude en tarjetas, 2,2 puntos básicos. Cortar el 40 % de la puerta grande son 441 600 menos ahí, pero si la mitad se muda, el ahorro real es 220 800. Las tasas de corte y de mudanza son supuestos para pensar, no datos.

### Práctica (en el navegador): Lee el informe europeo sobre el fraude

Abre el [informe conjunto de la EBA y el BCE sobre fraude en los pagos (diciembre de 2025, en inglés)](https://www.ecb.europa.eu/press/intro/publications/pdf/ecb.ebaecb202512.en.pdf). No necesitas registrarte.

1. Busca en el resumen la frase sobre la manipulación de quien paga (*manipulation of the payer*) en transferencias.
2. Busca la sección de tarjetas y anota qué parte del fraude ocurre en pagos remotos.
3. Anota qué parte del fraude con tarjetas perdidas o robadas ocurre en pagos presenciales.

**Qué observar:** en el dato de 2024, los pagos remotos concentraron cerca del 83 % del valor del fraude con tarjeta; dentro de ellos, el robo de datos pesó más de 56 %. En los presenciales, la tarjeta perdida o robada fue 42 % del valor. La manipulación de quien paga fue 74 % del valor del fraude en transferencias. Las cifras son de Europa y de ese año: tu país puede tener otra mezcla.

> **Un caso real.** Un operador de pagos de la región puso un segundo código en las compras en línea y celebró que ese fraude cayera. Tres meses después, subieron las llamadas de clientes que habían leído el código en voz alta a alguien que decía ser del banco. El código no había fallado: el ladrón había cambiado de puerta.

> **En la práctica.** Para clasificar un reclamo, pregunta dos cosas: ¿quién dio la orden de pago (la clienta o alguien que se hizo pasar por ella)? y ¿dónde estaba la tarjeta o el teléfono? Con eso se distingue la tarjeta presente de la no presente, y la toma de cuenta de la ingeniería social. La etiqueta correcta decide quién reembolsa y qué regla se ajusta.

**Lo que te llevas:** Cada fraude es una cadena de pasos; el motor no tiene que ganar en todos, le basta cortar un eslabón.

### Pruébate

- **¿Por qué la tarjeta clonada funciona casi solo donde se lee la banda?**
  Respuesta: Porque el chip produce un criptograma distinto en cada compra, y la copia de la banda no puede fabricarlo.
- **¿Para qué hace una banda compras de 1,00?**
  Respuesta: Para saber cuáles tarjetas robadas funcionan antes de gastar en algo caro (prueba de tarjetas).
- **¿Qué diferencia a la toma de cuenta de la ingeniería social?**
  Respuesta: En la toma de cuenta el ladrón entra y opera; en la ingeniería social la clienta hace la operación engañada.
- **¿Qué es una identidad sintética?**
  Respuesta: Una mezcla de datos reales e inventados que no corresponde a ninguna persona.
- **¿Cuánto fue el fraude en tarjetas de Banco Ejemplo en 2027, en puntos básicos?**
  Respuesta: 2,2 (1,392 millones sobre unos 6 360 millones).

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un «BIN attack» y en qué se parece a la prueba de tarjetas?
   Pista: busca «BIN attack card testing».
2. ¿Cómo se mide el fraude «en puntos básicos» en otros informes y por qué no se mide en número de operaciones?
   Pista: busca «fraud rate basis points value vs volume».
3. ¿Qué es un «troyano de superposición» y a qué puerta de este capítulo pertenece?
   Pista: busca «Android overlay banking trojan».
4. ¿Qué hace que una cuenta mula sea difícil de cerrar?
   Pista: busca «money mule recruitment».
5. ¿En qué países todavía se autoriza leyendo la banda cuando el chip falla (*magnetic stripe fallback*)?
   Pista: busca «magnetic stripe fallback».

### Para saber más

- [EBA y BCE: informe conjunto sobre fraude en los pagos (inglés)](https://www.ecb.europa.eu/press/intro/publications/pdf/ecb.ebaecb202512.en.pdf) · las seis puertas en cifras
- [FBI: aviso sobre el duplicado de SIM (inglés)](https://www.ic3.gov/PSA/2022/PSA220208) · cómo se hace
- [FBI: toma de cuenta imitando al banco (inglés)](https://www.ic3.gov/PSA/2025/PSA251125) · la ingeniería social detrás
- [Stripe: cómo se hace una prueba de tarjetas y cómo frenarla (inglés)](https://docs.stripe.com/disputes/prevention/card-testing) · documentación de ejemplo
- [Reserva Federal: identidad sintética (inglés)](https://fedpaymentsimprovement.org/strategic-initiatives/payments-security/synthetic-identity-payments-fraud/) · definición
