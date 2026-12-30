---
titulo: "Toma de cuenta: dispositivo, sesión y comportamiento"
curso: "Motores antifraude"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Toma de cuenta: dispositivo, sesión y comportamiento

*Jueves 5 de octubre de 2028, 01:26. Alguien entra a la app de Banco Ejemplo con la clave correcta de Patricia y el código correcto del mensaje de texto. Todo lo que se pide para entrar, lo tiene. Este capítulo muestra lo que igual lo delata.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html.

Miércoles 4 de octubre de 2028, 18:40. En una tienda de **Móvil Ejemplo**, el operador celular del país, alguien presenta un documento falso y pide un duplicado de la **SIM** (*Subscriber Identity Module*, el chip que identifica la línea del teléfono) de **Patricia Rojas**. Son **los Halcones**, la banda que compra datos filtrados, prueba tarjetas y toma cuentas. El empleado hace el trámite.

A las **01:12** del jueves, Móvil Ejemplo activa la SIM nueva. A las **01:20**, el teléfono de Patricia, que duerme, pierde la señal. A las **01:26**, desde otro país, un programa abre la app de Banco Ejemplo con su usuario, su clave (robada en un correo falso) y, cuando el banco envía el código por **SMS** (*Short Message Service*, mensaje de texto), ese código llega a la SIM que los ladrones tienen en la mano.

La pregunta de este capítulo es la del portero: si la llave es la correcta, ¿qué más queda por mirar? La respuesta de Centinela llegó en 68 milisegundos. El dinero perdido fue **0**.

*Diagrama: **La cadena de la toma de cuenta.** A la izquierda, lo que hace la banda, de arriba abajo; a la derecha, lo que puede cortar cada paso. Como en todo fraude, no hace falta ganar en los cinco: basta cortar uno.* ([ver el diagrama](https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html#11-diagrama-1))

## La analogía de la llave copiada: entra con la llave correcta, pero camina distinto

> **Imagínalo así.** Tienes un vecino que llega todos los días a las siete, saluda, sube despacio y siempre toca el botón dos veces. Una madrugada llega alguien con su misma llave, corriendo, sin saludar, y abre como si tuviera prisa. La llave es la correcta. Tú igual sabes que algo pasa, porque lo que reconoces no es la llave: es la manera de usarla.

La **toma de cuenta** (**ATO**, *account takeover*) es el fraude en que un extraño entra a la cuenta de otra persona con sus credenciales, cambia lo que puede y saca dinero. Se distingue de la estafa con pago autorizado ([cap. 12](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html)), donde es la propia clienta la que actúa, engañada.

El punto de partida es incómodo: en el canal digital, **la credencial no prueba quién eres**. La clave se roba con un correo falso y el código por SMS sigue al número, no a la persona. La guía de identidad digital de **NIST** (*National Institute of Standards and Technology*, instituto de normas de Estados Unidos), la **SP** (*Special Publication*, publicación especial) **800-63B-4**, trata el envío de códigos por la red telefónica como un método **restringido** y pide mirar señales como el cambio de SIM antes de usarlo. Los factores de la app y las llaves de acceso están en [Banca digital, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html).

¿Y por qué entraron los Halcones si Patricia usa llaves de acceso desde 2027? Porque el banco dejó el camino de clave más SMS como respaldo, para quien pierde sus aparatos. El atacante elige la puerta más débil. Por eso el respaldo nunca pasa en silencio: cada uso avisa a la clienta, espera y se mira con lupa.

## Huella del dispositivo: qué la forma y cómo se intenta falsificar

La **huella del dispositivo** (*device fingerprint*) es el conjunto de rasgos que dejan ver un teléfono o un navegador al conectarse. Ninguno identifica solo; juntos casi siempre distinguen un equipo de otro. Se arma con cinco familias:

*Diagrama: **Cinco familias de señales, una huella.** El aparato, el programa, la red, el lugar con la hora y la integridad del equipo se combinan en una huella que se compara con las que la clienta ya usó. El resultado no es «sí» o «no», sino igual, parecida o nueva.* ([ver el diagrama](https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html#11-diagrama-2))

Hay dos clases de huella. La de la **app** es fuerte: al vincular el teléfono, la app crea una llave criptográfica en el chip seguro y firma con ella ([Banca digital, cap. 5](https://aaramirez.github.io/banca-digital/05-dispositivo-y-sesion.html)). Esa firma no se copia a otro aparato. La de la **web** es débil: el navegador cuenta lo que quiere, y un programa puede hacerle decir lo que sea.

Por eso el falsificador no intenta copiar la firma de la app; intenta **mentir en lo demás**: cambia el **agente de usuario** (*user agent*, el texto con que el navegador dice qué es), la zona horaria, el idioma. Una mentira parcial deja contradicciones, por ejemplo «soy un teléfono» con la tarjeta gráfica de una computadora. Las contradicciones son una señal tan buena como la novedad.

Del lado de la app, el sistema operativo ayuda. **Play Integrity API** (*Application Programming Interface*, interfaz de programación de aplicaciones; Android) devuelve un dictamen sobre si el aparato es genuino, si la app es la que se publicó y, si se activa, si hay otras apps capaces de ver o controlar la pantalla; **App Attest** (Apple) hace algo parecido para iOS. Ninguno es infalible: son una señal más.

### Práctica (en el navegador): Falsifica tu propio navegador y busca la contradicción

Vas a hacer que tu navegador se presente como un teléfono y a comparar qué cambia y qué no. Todo ocurre en tu equipo; no modifica ninguna configuración ni envía nada.

1. Abre esta página en Chrome o Edge de escritorio y las herramientas de desarrollador con F12 (en macOS, Cmd + Opción + I). Ve a **Consola** (*Console*). Si Chrome pide escribir `allow pasting`, escríbelo.
2. Pega y ejecuta esta línea; guarda el resultado:

```
({agente: navigator.userAgent, plataforma: navigator.platform, pantalla: screen.width + "x" + screen.height, tactil: navigator.maxTouchPoints, nucleos: navigator.hardwareConcurrency, grafica: (()=>{const g=document.createElement("canvas").getContext("webgl"); const e=g&&g.getExtension("WEBGL_debug_renderer_info"); return e?g.getParameter(e.UNMASKED_RENDERER_WEBGL):"no disponible"})()})
```

3. Activa la barra de dispositivo (icono de teléfono y tableta, o Ctrl + Mayús + M; en macOS, Cmd + Mayús + M) y elige un teléfono, por ejemplo un Pixel. Recarga la página.
4. Ejecuta de nuevo la misma línea y compara campo por campo.

**Qué observar:** el agente de usuario, el tamaño de pantalla y los puntos táctiles cambian y dicen «teléfono». En cambio, el número de núcleos y la tarjeta gráfica suelen ser los de tu computadora, y en Windows la plataforma puede seguir diciendo `Win32`. Los valores exactos dependen de tu navegador y equipo. Cuando dos campos se contradicen, el motor tiene una razón más para desconfiar. La huella de un navegador real, con datos de sus visitantes, se puede ver en [Cover Your Tracks](https://coveryourtracks.eff.org/), que [Aprendizaje automático, cap. 14](https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html) usa en su práctica.

## Señales de la sesión: ubicación, red, emuladores, accesos remotos y robots

Una **sesión** (*session*) es el tiempo que va desde que alguien entra hasta que sale. Centinela la evalúa al entrar y en cada acción sensible, con un presupuesto de **100 ms** para inicios de sesión y cambios de datos.

| Señal | Qué mira | Cuándo pesa |
|---|---|---|
| Ubicación | país y ciudad por la dirección de red o el permiso del teléfono | cambio brusco: en una hora, al otro lado del mundo |
| Red | hogar, operador móvil, oficina, **centro de datos** o **VPN** (*Virtual Private Network*, túnel cifrado que oculta el origen) | una red de centro de datos para una persona que nunca la usa |
| **Emulador** (*emulator*) | un teléfono simulado en una computadora | casi nunca es la clienta |
| **Acceso remoto** (*remote access*) | una herramienta que deja manejar el teléfono desde lejos | activa mientras se hace un pago |
| **Robot** (*bot*) | un programa que rellena formularios | tiempos idénticos, clics sin recorrido, campos completados en milisegundos |

*Diagrama: **Tres maneras de que no sea ella.** Un emulador, un teléfono auténtico manejado desde lejos y un robot. Cada uno deja rastro: sensores que no se mueven, una app de control abierta, ritmos demasiado parejos.* ([ver el diagrama](https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html#11-diagrama-3))

Ninguna señal basta sola: hay clientas que usan una VPN por costumbre, y un viaje cambia el país (lo viste con el viaje de Patricia en el [cap. 5](https://aaramirez.github.io/antifraude/05-perfiles-de-comportamiento.html)). El motor suma señales, compara con el perfil y añade reglas duras para lo que no admite discusión.

> **Laboratorio interactivo: Huella del dispositivo**
>
> Cambia una cosa a la vez del inicio de sesión habitual de Patricia (teléfono, forma de entrar, red, país, tecleo y línea) y mira cuánto sube la puntuación y en qué banda cae. Después combina las que usaría la banda.
>
> Un inicio de sesión de Patricia. Parte de la sesión habitual y cambia una cosa a la vez. Los pesos son inventados para aprender.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html#11-lab-1

Prueba estas preguntas: ¿qué cambio, por sí solo, sube más? ¿Puede una clienta honesta caer en la banda de bloqueo con dos cambios normales?

## Biometría conductual: cómo escribe, toca y mueve el teléfono la clienta

> **Imagínalo así.** Reconoces la letra de tu madre antes de leer la nota. No por las palabras, sino por cómo se traza cada una.

La **biometría conductual** (*behavioral biometrics*) mide **cómo** hace algo una persona: cuánto mantiene apretada cada tecla, cuánto tarda entre una y la siguiente, cómo desliza el dedo, cómo sostiene el teléfono. Se compara contra la propia historia de la persona, no contra una lista de culpables. El cálculo, con las tasas de falsa aceptación y falso rechazo, está en [Aprendizaje automático, cap. 14](https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html); aquí importa el papel que juega en el motor: **no decide sola**, aporta una variable más, y sirve sobre todo para dos cosas, distinguir a otra persona y distinguir a un programa.

> **Laboratorio interactivo: ¿Es ella?**
>
> Cuatro muestras de la misma clave escrita tres veces. Una es de Patricia, una de otra persona y dos de programas distintos. Marca quién escribió cada una y comprueba: mira la distancia al perfil y la variación entre repeticiones.
>
> Cada muestra es la misma clave de ocho teclas escrita tres veces (una fila por vez). Cada barra es una tecla: su largo, el tiempo que se mantuvo apretada; el hueco, lo que tardó en pasar a la siguiente. Todo es simulado.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html#11-lab-2

Con esas señales entra a jugar el dato del comportamiento de la madrugada: las teclas de la banda no se escriben, se envían; el formulario se completa en menos de medio segundo y sin variar. Para un programa, los tiempos parejos son su huella.

## Duplicado de chip (SIM swap) y cambio de datos de contacto: los eventos que avisan antes del robo

El **duplicado de SIM** (**SIM swap**) consiste en pasar el número a un chip que controla el ladrón, engañando o sobornando a alguien de la operadora o usando un documento falso. El **FBI** (*Federal Bureau of Investigation*) publicó en febrero de 2022, en su aviso del **IC3** (*Internet Crime Complaint Center*, centro de denuncias de delitos por internet), que en 2021 recibió 1 611 denuncias de este tipo con pérdidas de más de 68 millones de dólares.

Lo valioso para el motor es que **avisa antes del robo**. Móvil Ejemplo informa a Banco Ejemplo cuando cambia la SIM de una clienta, por una interfaz que el banco consulta o recibe como evento. Lo mismo vale para otros cambios que preceden al robo:

- cambiar el correo o el teléfono de contacto,
- agregar un beneficiario justo después de una entrada desde un equipo nuevo,
- restablecer la clave.

Ninguno es fraude por sí mismo, pero cada uno le sube el precio a lo que venga después. Centinela guarda una **marca temporal** en la cuenta («SIM cambiada hace menos de 24 horas») que las reglas y el modelo pueden mirar.

*Diagrama: **La noche del 5 de octubre.** Móvil Ejemplo avisa ① antes de que empiece el ataque. La banda entra ② y escribe el código ④ que le llegó a su SIM. La app envía el evento ⑤, Centinela puntúa ⑥, bloquea ⑦ y avisa ⑧.* ([ver el diagrama](https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html#11-diagrama-4))

El evento que recibe Centinela se parece a este (formato simplificado, identificadores ficticios):

```
{
  "evento": "sesion.iniciada", "hora": "2028-10-05T01:26:19-04:00",
  "cliente": "C-PR-0001", "canal": "app", "factores": ["clave", "sms"],
  "dispositivo": {"tipo": "emulador_android", "visto_antes": false},
  "red": {"tipo": "centro_de_datos", "pais": "otro"},
  "sesion": {"tecleo_variacion_ms": 1, "formulario_segundos": 0.4},
  "linea": {"sim_cambiada_hace_min": 14}
}
```

En los inicios de sesión, Centinela tiene sus propios cortes, distintos de los de tarjeta ([cap. 7](https://aaramirez.github.io/antifraude/07-la-decision.html)): **entra** por debajo de 600, **pide un factor más** de 600 a 849 y **bloquea la sesión** desde 850. La puntuación fue **968**. Sus **razones**, en lenguaje claro: SIM cambiada hace 14 minutos, emulador (que ya supone un equipo que el banco nunca había visto), país y red que no son los suyos, ritmo de robot. Centinela:

1. **Bloquea la sesión** y el alta de dispositivo (enrolar el teléfono de los ladrones era el siguiente paso). Ese alta, además, exige documento, selfie con prueba de vida y aprobación desde el celular anterior, y después limita a 300 las transferencias a terceros durante 12 horas ([Banca digital, cap. 5](https://aaramirez.github.io/banca-digital/05-dispositivo-y-sesion.html)): la clave y el SMS no alcanzan para pasarlo.
2. Marca la cuenta para que **no se le envíen códigos por SMS** mientras la línea esté en duda.
3. Envía el aviso a la app del teléfono vinculado y al correo de Patricia.
4. Abre un caso de prioridad alta. El turno de noche lo ve a las **01:27**; a las **07:00** entra en la cola de la mañana de Odalys.

La banda volvió a probar a las 01:29 y a las 01:31 y no pasó. Nota lo que **no** hizo el equipo: llamar al número de Patricia. Esa línea, en ese momento, la tenían los ladrones. Odalys confirmó por la app y por correo. Patricia vio los avisos al despertar, por el Wi-Fi de su casa, y por la tarde recuperó la línea en una tienda de Móvil Ejemplo. Dinero perdido: **0**.

### Práctica (en la terminal): La noche del 5 de octubre, evento por evento

En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado.

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af11_sesion.py`. Los pesos son inventados; un motor real los aprende de los casos.

```
# La noche del 5 de octubre, evento por evento.
from datetime import datetime, timedelta

CAMBIO_SIM = datetime(2028, 10, 5, 1, 12)        # aviso de Móvil Ejemplo

PESOS = {"emulador": 300, "red_centro_de_datos": 100, "pais_nuevo": 130,
         "sim_reciente": 248, "tecleo_de_robot": 150,
         "dispositivo_nuevo": 150}
BASE = 40

habitual = {"hora": datetime(2028, 10, 4, 20, 5), "dispositivo": "conocido",
            "red": "wifi_casa", "pais": "ZZ", "variacion_ms": 18}
banda = {"hora": datetime(2028, 10, 5, 1, 26, 19), "dispositivo": "emulador",
         "red": "centro_de_datos", "pais": "otro", "variacion_ms": 1}

def señales(s):
    hace = s["hora"] - CAMBIO_SIM
    return {"emulador": s["dispositivo"] == "emulador",
            "dispositivo_nuevo": s["dispositivo"] == "nuevo",
            "red_centro_de_datos": s["red"] == "centro_de_datos",
            "pais_nuevo": s["pais"] != "ZZ",
            "sim_reciente": timedelta(0) <= hace < timedelta(hours=24),
            "tecleo_de_robot": s["variacion_ms"] < 3}   # demasiado parejo

def puntuar(s):
    activas = [n for n, v in señales(s).items() if v]
    total = min(999, BASE + sum(PESOS[n] for n in activas))
    accion = ("aprobar" if total < 600 else
              "pedir otra prueba" if total < 850 else "bloquear y avisar")
    # regla dura: SIM recién cambiada y teléfono desconocido no se aprueban solos
    s_ = señales(s)
    if s_["sim_reciente"] and s["dispositivo"] != "conocido" and total < 600:
        accion = "pedir otra prueba, sin SMS (regla)"
    return total, accion, activas

for nombre, sesion in [("Patricia, 4-10, 20:05", habitual), ("Sesión de 01:26", banda)]:
    total, accion, activas = puntuar(sesion)
    print(f"{nombre:24} puntos={total:3}  -> {accion}")
    for a in activas:
        print(f"    + {PESOS[a]:3}  {a}")

# Predice antes de mirar: ¿qué pasa si la banda usa un teléfono real y la red móvil?
sigilosa = dict(banda, dispositivo="nuevo", red="datos_moviles", pais="ZZ", variacion_ms=25)
total, accion, activas = puntuar(sigilosa)
print(f"{'Banda más cuidadosa':24} puntos={total:3}  -> {accion}  {activas}")
```

```
# Windows
python af11_sesion.py

# macOS y Linux
python3 af11_sesion.py
```

1. Haz tu predicción sobre la banda cuidadosa antes de correrlo.
2. Borra la regla dura y ejecuta de nuevo.

**Qué observar:** la sesión habitual suma 40 y la de la banda, 968. La banda cuidadosa, con un teléfono real, red móvil y ritmo humano, solo suma 438: la puntuación la dejaría pasar, y es la regla «SIM recién cambiada y teléfono desconocido» la que la detiene. Sin la regla, aprueba. Un modelo puede no haber visto casos así; la regla cubre lo evidente.

## Malware en el teléfono y superposición de pantallas

Hay un caso en que la huella, la red y el lugar son impecables: el ladrón está **dentro del teléfono de la clienta**. El **malware** (*malicious software*, programa malicioso) bancario de Android suele entrar disfrazado de una app útil que se instala fuera de la tienda oficial. Pide el permiso de **accesibilidad** (*accessibility service*), pensado para personas con discapacidad, y con él puede leer la pantalla y tocar botones. También **superpone** (*overlay*) un formulario falso encima de la app del banco.

*Diagrama: **El enemigo dentro del aparato conocido.** La capa falsa se dibuja sobre la app verdadera; el programa lee lo que la clienta escribe y actúa en su nombre. El motor ve un dispositivo correcto: solo lo delata el modo de usarlo.* ([ver el diagrama](https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html#11-diagrama-5))

Lo que el motor puede mirar: accesibilidad activa de una app desconocida, otra aplicación capaz de controlar la pantalla (una de las señales que puede entregar Play Integrity), toques sin recorrido, pantallas visitadas en un orden que ella nunca usa y un destino nuevo. Cómo se protege la app por dentro, en [Banca digital, cap. 5](https://aaramirez.github.io/banca-digital/05-dispositivo-y-sesion.html).

## Identidades falsas y sintéticas al abrir cuentas en línea

La toma de cuenta roba una cuenta que ya existe. El **fraude en la solicitud** (*application fraud*) crea una nueva. La versión más difícil es la **identidad sintética** (*synthetic identity*): un dato real (un número de documento) combinado con nombre, foto y teléfono inventados. La Reserva Federal de Estados Unidos la define como el uso de una combinación de datos personales para fabricar una persona o entidad con fines deshonestos.

*Diagrama: **Cómo se arma una persona que no existe.** Las piezas reales e inventadas se juntan, abren una cuenta en línea, se portan bien unos meses y después reciben dinero robado. Son el origen de muchas cuentas mula ([cap. 12](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html)).* ([ver el diagrama](https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html#11-diagrama-6))

Cómo lo ve el motor, en el momento de la apertura, que Centinela también mira:

- el mismo **dispositivo** abre varias solicitudes con nombres distintos;
- el teléfono o el correo se crearon hace días;
- la dirección ya figura en otra solicitud rechazada;
- la selfie no supera la **prueba de vida** (*liveness detection*, comprobar que hay una persona presente y no una foto).

La verificación de identidad que exige el supervisor (**KYC**, *Know Your Customer*, conoce a tu cliente) no es tema de este curso: está en [Prevención de lavado y sanciones](https://aaramirez.github.io/prevencion-de-lavado/temario.html); el recorrido de la apertura digital, en [Banca digital, cap. 3](https://aaramirez.github.io/banca-digital/03-onboarding-digital.html).

> **En la práctica.** Cuando una clienta reporta que «el banco no me deja entrar desde mi teléfono nuevo», no lo arregles apagando señales. Pide la razón registrada de la decisión: casi siempre muestra qué pieza del perfil cambió y qué prueba adicional la resolvía. Y cuida los atajos del centro de contacto: quien no puede con la app, llama.

A fondo: [Aprendizaje automático, cap. 14 «Biometría conductual y huella del dispositivo»](https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html).

**Lo que te llevas:** en el canal digital la credencial ya no prueba quién eres: el dispositivo, la sesión y el comportamiento sí.

### Pruébate

- **¿Por qué la banda pudo recibir el código por SMS?**
  Respuesta: Porque el código viaja al número, y el número estaba en la SIM duplicada.
- **¿Qué señal avisó antes de que empezara el ataque?**
  Respuesta: El aviso de cambio de SIM que Móvil Ejemplo envía al banco.
- **¿Por qué la huella de la app es más fuerte que la de la web?**
  Respuesta: La app firma con una llave guardada en el chip seguro; el navegador solo declara datos que se pueden falsificar.
- **¿Qué hizo Centinela con los códigos por SMS tras el bloqueo?**
  Respuesta: Marcó la cuenta para no enviarlos mientras la línea estuviera en duda.
- **¿Por qué no llamó el equipo al número de la clienta?**
  Respuesta: Porque en ese momento la línea la controlaba la banda.
- **¿Qué delata a un robot que copia el promedio de la clienta?**
  Respuesta: No varía: nadie escribe igual tres veces.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **atestación remota** (*remote attestation*) y qué garantiza el hardware de un teléfono?
   Pista: busca «hardware backed attestation Android Keystore».
2. ¿Cómo se puede saber si una dirección de red pertenece a un centro de datos?
   Pista: busca «ASN datacenter IP intelligence».
3. ¿Qué es la API de cambio de SIM que ofrecen algunas operadoras?
   Pista: busca «CAMARA SIM swap API».
4. ¿Qué pide la ley de tu país para que una operadora entregue un duplicado de SIM?

### Para saber más

- [NIST SP 800-63B-4: autenticación (inglés)](https://pages.nist.gov/800-63-4/sp800-63b.html) · norma
- [IC3: aviso sobre el robo de SIM (2022, inglés)](https://www.ic3.gov/PSA/2022/PSA220208) · lectura
- [Android: dictámenes de Play Integrity (inglés)](https://developer.android.com/google/play/integrity/verdicts) · referencia
- [Apple: DeviceCheck y App Attest (inglés)](https://developer.apple.com/documentation/devicecheck) · referencia
- [Reserva Federal: identidad sintética (inglés)](https://fedpaymentsimprovement.org/strategic-initiatives/payments-security/synthetic-identity-payments-fraud/) · referencia
