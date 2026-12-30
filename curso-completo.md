# Motores antifraude

> Cómo decide un banco en milisegundos si una operación es de su cliente o de un ladrón: los tipos de fraude, las reglas y los modelos, los perfiles de comportamiento, la puntuación en tiempo real, la decisión de aprobar, retar o rechazar, el costo de los falsos positivos, el trabajo de los analistas y el fraude en los canales digitales.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/antifraude/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/temario.html.

## Parte 1 · El adversario

Antes de construir el guardia hay que conocer al ladrón: qué roba, por dónde entra y cómo cambia de táctica.

### 01. El guardia que decide en milisegundos: qué es un motor antifraude

Qué hace el motor, dónde se sienta entre el canal y el *core*, y por qué su trabajo es equilibrar pérdida y molestia.

- La analogía del portero de un edificio: conoce a los vecinos, desconfía del extraño y no puede tardar
- El mapa en una página: dónde va el motor en la autorización y en la banca digital (el mapa completo está en Cómo funciona un banco, cap. «Detección de fraude»)
- Prevenir, detectar y responder: las tres tareas y en qué momento ocurre cada una
- Las piezas del motor: eventos, datos, reglas, modelos, decisión, casos
- Las dos pérdidas: el fraude que se escapa y la clienta honesta que se frena
- Fraude y lavado no son lo mismo: víctima frente a cómplice (el lavado está en Prevención de lavado y sanciones)
- El banco ficticio, la clienta, la analista y la banda: el ejemplo que recorre el curso

**Laboratorios**

- El portero: decide tú, una por una, veinte operaciones de la clienta y de la banda con lo que sabe el motor, y mira tu marcador de fraude detenido y clientes molestos

**Lo que te llevas:** Un motor antifraude no busca cero fraude: busca la menor suma de pérdida y molestia dentro de unos pocos milisegundos.

### 02. Tipos de fraude: qué se roba y por dónde se entra

Tarjeta presente y no presente, toma de cuenta, ingeniería social, fraude en la solicitud y fraude interno, con la cadena de pasos de cada uno.

- Tarjeta presente: clonación, tarjeta robada y por qué el chip cambió el mapa
- Tarjeta no presente: datos robados, pruebas de tarjeta y comercio electrónico
- Toma de cuenta (*account takeover*): la credencial robada y el cambio de teléfono
- Ingeniería social: la víctima que autoriza el pago engañada
- Fraude en la solicitud: identidades falsas, robadas y sintéticas
- Fraude interno y fraude de comercio cómplice
- La cadena del fraude: conseguir datos, probarlos, usarlos y sacar el dinero
- El desplazamiento: cuando se cierra una puerta, el fraude se muda a otra

**Laboratorios**

- La cadena: arma los pasos de cinco fraudes distintos y marca en qué eslabón podía cortarlo el banco
- Desplazamiento: activa el chip, la segunda clave y el aviso por mensaje uno por uno, y mira cómo la banda mueve su fraude de canal

**Lo que te llevas:** Cada fraude es una cadena de pasos; el motor no tiene que ganar en todos, le basta cortar un eslabón.

## Parte 2 · Cómo decide el motor

Del evento a la decisión: el flujo en tiempo real, las reglas, los perfiles de comportamiento y los modelos que ponen la puntuación.

### 03. El flujo en tiempo real: evento, enriquecimiento, puntuación y decisión

Qué le llega al motor, qué le agrega, cómo lo puntúa y qué contesta, todo dentro del presupuesto de tiempo de la autorización.

- El evento: qué datos trae un pago, una transferencia o un inicio de sesión (el mensaje de tarjeta campo por campo está en Procesadores de tarjetas)
- Enriquecer: cliente, cuenta, dispositivo, comercio, ubicación e historia
- El presupuesto de milisegundos: cuánto tiempo le dan al motor y en qué se gasta
- Sincrónico o asíncrono: decidir antes de aprobar o revisar después
- Si el motor no responde: aprobar por omisión o rechazar por omisión
- Por dentro: colas de eventos, almacenes en memoria y réplicas (los sistemas distribuidos a fondo están en Sistemas distribuidos)
- Ejemplos del mercado: plataformas de proveedor frente a desarrollos propios

**Laboratorios**

- Cronómetro de la autorización: sigue un pago salto por salto, mira cuántos milisegundos gasta cada paso y agrega enriquecimientos hasta pasarte del presupuesto
- El motor se cae: elige aprobar o rechazar por omisión, provoca una caída de diez minutos y mira el fraude que entra o las ventas que se pierden

**Lo que te llevas:** La decisión tiene un presupuesto de tiempo fijo; cada dato que se agrega debe ganarse su lugar en esos milisegundos.

### 04. Reglas: el conocimiento del experto escrito como condiciones

Cómo se escribe, se ordena, se prueba y se retira una regla, y por qué un motor con mil reglas es difícil de gobernar.

- La analogía de la lista de instrucciones del portero: «si llega de noche y no lo conozco, pregunto»
- La anatomía de una regla: condición, umbral, acción y prioridad
- Reglas de velocidad: cuántas veces, cuánto dinero y en qué ventana de tiempo
- Listas negras, listas blancas y listas de vigilancia
- El orden y el choque entre reglas: cuál gana cuando dos se contradicen
- Probar antes de activar: correr la regla sobre el historial y medir su efecto
- Versiones, dueños y fecha de caducidad: el jardín de reglas que hay que podar

**Laboratorios**

- Editor de reglas: escribe tres reglas sobre un flujo simulado y mira en vivo qué fraudes atrapan, cuáles se escapan y cuántas operaciones honestas frenan
- Simulación sobre el historial: cambia el umbral de una regla de velocidad y mira su efecto en el último mes antes de activarla
- Choque de reglas: activa dos reglas que se contradicen y ordénalas hasta que la decisión sea la que quieres

**Lo que te llevas:** Una regla es conocimiento explícito: fácil de explicar y de cambiar, pero cada una necesita dueño, prueba y fecha de retiro.

### 05. Perfiles de comportamiento: lo normal de cada cliente

Cómo resume el motor la historia de cada clienta, comercio y dispositivo en variables que dicen qué es raro para ella.

- La analogía del vecino que siempre sale a las ocho: lo raro depende de quién es
- Del dato a la variable: monto promedio, comercios habituales, horas, países y canales
- Ventanas de tiempo: la última hora, el último día, los últimos noventa días
- Perfiles de la clienta, del comercio, del dispositivo y de la cuenta destino
- Calcular en flujo: actualizar el perfil con cada evento sin releer toda la historia
- La clienta nueva sin historia y la que se va de viaje
- Desviación del perfil: cuánto se aleja esta operación de lo normal de ella
- A fondo: Aprendizaje automático, cap. 9 «Aprendizaje no supervisado: agrupar y reducir dimensión»; Aprendizaje profundo, cap. 8 «Aprender representaciones: autoencoders, VAE y GAN»

**Laboratorios**

- Constructor de perfiles: alimenta un mes de operaciones de la clienta y mira cómo se forman sus variables; luego mete una compra de la banda y mira cuáles se disparan
- La clienta de viaje: avísale al motor que viaja o no le avises, y mira qué compras en el exterior frena cada versión

**Lo que te llevas:** Lo sospechoso no es absoluto: es la distancia entre esta operación y lo que esa clienta suele hacer.

### 06. Modelos y puntuación de riesgo: del umbral fijo a la probabilidad

Qué es una puntuación de riesgo, de dónde sale, por qué los fraudes son tan pocos y tan tardíos, y cómo conviven reglas y modelos.

- La analogía del médico que no mira un síntoma sino el cuadro completo
- La puntuación: un número de 0 a 999 que resume muchas variables
- Aprender de casos etiquetados: qué fue fraude y qué no (los modelos por dentro están en Aprendizaje automático)
- El problema de las etiquetas: llegan tarde, son pocas y algunas nunca llegan
- Explicar la puntuación: las razones que ve la analista y que se le pueden decir a la clienta
- Reglas y modelos juntos: el modelo puntúa, la regla decide y frena lo evidente
- Modelos del consorcio frente a modelos propios del banco
- Cuando el fraude cambia: deriva y reentrenamiento (a fondo en IA en producción)
- La matemática a fondo: Matemática del riesgo financiero, cap. 10 «*Scoring* de crédito: regresión logística, discriminación, calibración y estabilidad»; Modelos lineales, cap. 11 «Regresión logística y modelos lineales generalizados»
- A fondo: Aprendizaje automático, cap. 7 «Árboles y ensambles: bosques y boosting»; Aprendizaje automático, cap. 11 «Interpretabilidad: explicar un modelo y una predicción»; IA en producción (MLOps), cap. 7 «Monitoreo: deriva de datos y de concepto»

**Laboratorios**

- Puntuación por partes: mueve el monto, la hora, el país y el dispositivo de una compra y mira cómo sube o baja la puntuación y qué razones la explican
- Etiquetas tardías: mira cómo llegan los reclamos de fraude semana a semana y descubre por qué el modelo de hoy aprende con el fraude de hace dos meses

**Lo que te llevas:** Un modelo convierte muchas señales débiles en una sola puntuación; la regla sigue ahí para lo evidente y para decidir qué hacer con el número.

### 07. La decisión: aprobar, retar o rechazar

Qué hace el banco con la puntuación: dejar pasar, pedir una prueba más, frenar o revisar después, y qué pasa en cada camino.

- La analogía del semáforo con luz amarilla
- La matriz de decisión: puntuación, monto y canal
- Retar: autenticación escalonada, código por mensaje, llamada o confirmación en la app (los factores de la app están en Banca digital y omnicanal; 3-D Secure, en Pasarelas de pago)
- Rechazar con cuidado: el código de respuesta y lo que ve la clienta
- Acciones después de decidir: bloquear la tarjeta, avisar, retener o abrir un caso
- Decidir distinto por segmento: la clienta de siempre, la nueva y la empresa
- Cuánto cuesta cada reto: abandono, llamadas al centro de atención y comisiones
- La matemática a fondo: Matemática del riesgo financiero, cap. 10 «*Scoring* de crédito: regresión logística, discriminación, calibración y estabilidad»

**Laboratorios**

- Semáforo: define los cortes de aprobar, retar y rechazar sobre la puntuación y mira cuántas compras caen en cada color y cuántos retos abandona la clienta
- Sigue un reto: una compra rara pasa a reto por mensaje; contéstalo como la clienta y como la banda que le robó el teléfono, y mira qué cambia

**Lo que te llevas:** Entre aprobar y rechazar hay un tercer camino: retar, que traslada la duda a una prueba más y cuesta menos que el error.

## Parte 3 · El costo de equivocarse

Todo motor se equivoca: medir esos errores, ponerles precio, investigarlos y aprender de ellos es la mitad del trabajo.

### 08. Falsos positivos y su costo: dónde poner el umbral

Cómo se miden los aciertos y los errores del motor, qué cuesta cada uno y cómo se elige el umbral que menos le cuesta al banco y a la clienta.

- La analogía de la alarma de la casa que suena con el gato
- Los cuatro resultados: fraude detenido, fraude escapado, falsa alarma y operación sana aprobada
- Las métricas del negocio: tasa de detección, falsos positivos por fraude, pérdida en puntos básicos (las métricas de clasificación a fondo están en Aprendizaje automático)
- El costo de una falsa alarma: la compra perdida, la llamada, la clienta que cambia de tarjeta
- El umbral óptimo: sumar pérdidas y molestias y buscar el mínimo
- Medir por valor y no por cantidad: no es lo mismo frenar un café que un televisor
- El tablero del motor: qué mira cada mañana el equipo de fraude
- La matemática a fondo: Matemática del riesgo financiero, cap. 10 «*Scoring* de crédito: regresión logística, discriminación, calibración y estabilidad»; Inferencia estadística, cap. 7 «Contrastes de hipótesis y el lema de Neyman-Pearson»

**Laboratorios**

- Umbral con precio: pon el costo de un fraude y de una falsa alarma, mueve el umbral y mira la curva del costo total y dónde está su mínimo
- Café o televisor: compara el mismo umbral medido por número de operaciones y por monto, y mira cómo cambia la conclusión

**Lo que te llevas:** Un umbral es una decisión de negocio: se elige sumando lo que cuesta el fraude y lo que cuesta molestar, no buscando cero alarmas.

### 09. Casos y analistas: lo que la máquina marca y una persona decide

La cola de alertas, la investigación, el contacto con la clienta, el cierre del caso y cómo cada caso cerrado mejora el motor.

- La analogía de la sala de urgencias: no se atiende por orden de llegada sino por gravedad
- La cola de alertas: priorizar por riesgo, monto y tiempo para frenar
- La pantalla de la analista: la operación, el perfil, el dispositivo y las razones de la puntuación
- Hablar con la clienta: confirmar, bloquear, reponer y orientar
- Cerrar el caso: la etiqueta de fraude o de falsa alarma, y por qué importa escribirla bien
- Reclamos y contracargos en una línea (el proceso con la red de tarjetas está en Procesadores de tarjetas)
- Del caso a la regla: los patrones nuevos que descubre la analista
- Medir al equipo: casos por hora, tiempo para frenar y calidad de la etiqueta

**Laboratorios**

- Turno de analista: atiende una cola de quince alertas con un reloj, prioriza, decide cada caso y mira cuánto fraude frenaste a tiempo
- Etiqueta mal puesta: cierra mal diez casos y mira cómo se degrada el modelo que aprende de esas etiquetas

**Lo que te llevas:** El motor y la analista son un solo sistema: la máquina prioriza, la persona decide y su decisión es el dato que enseña a la máquina.

### 10. Ajustar el motor sin romperlo: pruebas, campeón y retador, gobierno

Cómo se cambia una regla o un modelo en producción sin abrir una puerta al fraude ni bloquear a medio país.

- La analogía de cambiar el motor de un avión en pleno vuelo
- Probar con el pasado: simulación retrospectiva y sus trampas
- Modo silencioso: la regla nueva que puntúa pero todavía no decide
- Campeón y retador: dos estrategias sobre una parte del tráfico
- El control de cambios: quién propone, quién aprueba y cómo se vuelve atrás
- Gobierno y auditoría: explicar cada decisión, revisar sesgos y guardar la evidencia (la IA responsable a fondo está en IA responsable)
- La matemática a fondo: Inferencia estadística, cap. 7 «Contrastes de hipótesis y el lema de Neyman-Pearson»; Inferencia estadística, cap. 8 «La razón de verosimilitudes generalizada y los contrastes clásicos»
- A fondo: IA en producción (MLOps), cap. 7 «Monitoreo: deriva de datos y de concepto»

**Laboratorios**

- Modo silencioso: activa una regla nueva en silencio una semana, compara lo que habría frenado con lo que frenó la vieja y decide si pasa a producción
- Campeón y retador: reparte el tráfico entre dos estrategias y mira cuándo hay datos suficientes para declarar un ganador

**Lo que te llevas:** Ningún cambio entra directo a decidir: primero se prueba con el pasado, luego en silencio y después sobre una parte del tráfico.

## Parte 4 · Fraude en los canales digitales

La app, la web y los pagos inmediatos cambiaron el fraude: ahora se roba la sesión, se engaña a la clienta y el dinero sale en segundos.

### 11. Toma de cuenta: dispositivo, sesión y comportamiento

Cómo se detecta que quien está dentro de la app no es la clienta: la huella del dispositivo, la sesión, los robots y la biometría conductual.

- La analogía de la llave copiada: entra con la llave correcta, pero camina distinto
- Huella del dispositivo: qué la forma y cómo se intenta falsificar
- Señales de la sesión: ubicación, red, emuladores, accesos remotos y robots
- Biometría conductual: cómo escribe, toca y mueve el teléfono la clienta
- Duplicado de chip (*SIM swap*) y cambio de datos de contacto: los eventos que avisan antes del robo
- Malware en el teléfono y superposición de pantallas
- Identidades falsas y sintéticas al abrir cuentas en línea (la verificación de identidad regulada está en Prevención de lavado y sanciones)
- A fondo: Aprendizaje automático, cap. 14 «Biometría conductual y huella del dispositivo»

**Laboratorios**

- Huella del dispositivo: cambia el teléfono, el navegador, la red y el país de un inicio de sesión y mira cuánto sube el riesgo con cada cambio
- ¿Es ella?: compara cómo escribe la clave la clienta y cómo la escribe la banda o un robot, y mira qué señales los separan

**Lo que te llevas:** En el canal digital la credencial ya no prueba quién eres: el dispositivo, la sesión y el comportamiento sí.

### 12. Pagos inmediatos, ingeniería social y cuentas mula

El fraude en que la clienta autoriza el pago engañada, las cuentas que reciben el dinero y la colaboración entre bancos para frenarlo a tiempo.

- La analogía del billete que no vuelve: el pago inmediato no tiene marcha atrás
- La estafa con pago autorizado: falso empleado del banco, falsa inversión, falso familiar
- Las señales en la sesión: llamada en curso, prisa, beneficiario nuevo, monto inusual
- Mensajes que hacen pensar: avisos dinámicos y pausas de seguridad
- La cuenta mula: quién la abre, cómo se recluta y cómo se mueve el dinero en cadena
- Redes de fraude: ver las relaciones entre cuentas, dispositivos y teléfonos como un grafo
- Compartir entre bancos: consorcios, listas compartidas y avisos por la red de pagos inmediatos (la red por dentro está en Switch transaccional y pagos inmediatos)
- A fondo: Aprendizaje automático, cap. 13 «Grafos y redes para detectar fraude»

**Laboratorios**

- La llamada del falso empleado: sigue la transferencia que la clienta hace engañada, decide en qué punto intervenir y con qué mensaje, y mira si el dinero se salva
- Red de mulas: explora un grafo de cuentas, teléfonos y dispositivos, encuentra el nodo que conecta a la banda y mira cuántas cuentas caen al cortarlo
- Cadena de mulas: retrasa unos minutos el primer pago saliente y mira cuánto dinero se alcanza a recuperar en cada salto

**Lo que te llevas:** Cuando el pago es inmediato, el motor tiene que proteger también a la clienta de sí misma y seguir el dinero más allá de su propio banco.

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

---

# El flujo en tiempo real: evento, enriquecimiento, puntuación y decisión

*Viernes, 19:00:04. Patricia pasa la tarjeta en La Plaza. En los cincuenta milisegundos que le dan, Centinela recibe la compra, le agrega lo que sabe, la puntúa y contesta. Gasta treinta y uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html.

Viernes 25 de febrero de 2028, 19:00:04. Es la hora pico de un viernes: Banco Ejemplo y su procesador llegan a unas **350 transacciones de tarjeta por segundo**. **Patricia** pasa su tarjeta terminada en **0181** por el terminal de **Supermercados La Plaza**, escribe su **PIN** (*Personal Identification Number*, la clave numérica de la tarjeta) y espera dos segundos. Son **73,15** dólares.

Esos dos segundos incluyen el viaje por varias redes. Dentro, una parte muy chica es de **Centinela**: **31 milisegundos**. En ese lapso recibió la compra, le agregó la historia de Patricia, aplicó reglas, calculó una puntuación y contestó: **38** de 999, aprobar. Este capítulo sigue esos 31 milisegundos por dentro, y luego se pregunta qué pasa cuando Centinela no contesta.

## El evento: qué datos trae un pago, una transferencia o un inicio de sesión

> **Imagínalo así.** Un formulario de recepción en una clínica trae lo que el paciente dice al llegar: nombre, motivo, hora. No trae su historia clínica. Con solo el formulario no se puede atender bien, pero sin él no hay nada que atender.

Un **evento** (*event*) es el mensaje que describe algo que está pasando. Viaja como un paquete de datos con nombres y valores, a menudo en **JSON** (*JavaScript Object Notation*, un formato de texto con parejas «nombre: valor»). La compra de Patricia, resumida:

```
{
  "tipo": "compra_tarjeta",
  "id": "evt-20280225-190004-000312",
  "hora": "2028-02-25T19:00:04-04:00",
  "tarjeta": "tkn_4555xxxxxxxx0181",
  "monto_centavos": 7315,
  "moneda": "840",
  "comercio": {"id": "LAPLAZA00000017", "mcc": "5411", "pais": "ZZ"},
  "canal": "presente",
  "lectura": "chip",
  "verificacion": "pin"
}
```

Cada línea dice algo: el **MCC** (*Merchant Category Code*, código de rubro del comercio) `5411` es supermercado; `840` es el código del dólar; los montos van en **centavos enteros** para que no haya errores de redondeo. La tarjeta no viaja con su número completo: se usa un identificador que no sirve fuera del banco. El motor no necesita el número real.

Cada canal trae su propio conjunto:

| Evento | Trae, entre otras cosas | Presupuesto |
|---|---|---|
| Compra con tarjeta | monto, comercio, país, canal, lectura (chip, sin contacto, en línea) | 50 ms |
| Transferencia por PagoAhora | monto, cuenta y alias destino, dispositivo, sesión | 150 ms |
| Inicio de sesión | usuario, dispositivo, red, hora, método de entrada | 100 ms |

El mensaje de tarjeta campo por campo (los campos numerados de ISO 8583) está en [Procesadores de tarjetas, cap. 6](https://aaramirez.github.io/procesadores-de-tarjetas/06-iso-8583-a-fondo.html).

*Diagrama: **La compra de 73,15, de punta a punta.** Las columnas son los participantes y el tiempo baja. Las tres flechas que salen de Centinela hacia sí mismo son su trabajo interno: reglas, modelo y decisión. Los milisegundos entre paréntesis suman 31.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-1))

## Enriquecer: cliente, cuenta, dispositivo, comercio, ubicación e historia

El evento dice qué pasó, no si es raro. Para saberlo hay que **enriquecerlo** (*enrichment*): pegarle datos que ya se tienen.

- **Cliente y cuenta**: cuánto suele gastar, en qué comercios, a qué horas.
- **Dispositivo**: si ya se vio antes (en una compra presente, casi no aplica).
- **Comercio**: su rubro, cuántos reclamos recibió hace poco, si está en una **lista negra** (*blocklist*, los bloqueados).
- **Ubicación**: a qué distancia está del último pago en persona.
- **Historia reciente**: cuántas compras hizo la tarjeta en los últimos diez minutos.

Esto no se calcula en el momento leyendo años de movimientos: se deja calculado por adelantado en un **almacén de variables** (*feature store*). Cuando llega la compra, se leen unos pocos valores ya listos. Cómo se construyen esos perfiles es el tema del capítulo 5.

*Diagrama: **El evento engorda.** Arriba, lo que llega del comercio; en el medio, las tres consultas que se piden a la vez (perfil, comercio y listas); debajo del perfil, la distancia, que lo necesita; abajo, el evento listo para puntuar.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-2))

Varias consultas pueden hacerse **en paralelo** (a la vez) cuando no dependen entre sí. Para la compra de Patricia, el enriquecimiento gastó **14 ms**: tres lecturas simultáneas (perfil, comercio y listas), de las que la más lenta tardó 8 ms, y después una, la distancia, que necesita el perfil y tardó 6.

## El presupuesto de milisegundos: cuánto tiempo le dan al motor y en qué se gasta

> **Imagínalo así.** Tienes un minuto para salir de casa. Buscar las llaves, los zapatos, el paraguas y el teléfono cabe si los tienes a mano; si cada cosa está en otra habitación y vas una por una, no. No se trata de correr: se trata de qué pides y en qué orden.

El **presupuesto de latencia** (*latency budget*) es el tiempo máximo que puede gastar una pieza. La **latencia** (*latency*) es lo que tarda en contestar. Centinela tiene 50 ms para tarjetas y, en esta compra, los repartió así:

| Paso | ms |
|---|---|
| Recepción y lectura del evento | 2 |
| Enriquecimiento | 14 |
| Reglas | 6 |
| Modelo | 7 |
| Decisión y registro | 2 |
| **Total** | **31** |

*Diagrama: **31 de 50.** El ancho de cada bloque es su tiempo. El margen de 19 ms no es desperdicio: es lo que permite que un día malo, o un pago complicado, todavía llegue.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-3))

Fuera de Centinela hay otros relojes. La red internacional espera a Procesadora Ejemplo **4 segundos**, y la procesadora tiene su propio reparto, con el antifraude como su porción más grande; está contado en [Procesadores de tarjetas, cap. 7](https://aaramirez.github.io/procesadores-de-tarjetas/07-la-autorizacion-paso-a-paso.html).

### El p99: la mayoría no es todos

El tiempo típico engaña. Si el motor contesta en 31 ms casi siempre pero uno de cada cien pagos tarda 70, en un viernes con 350 compras por segundo eso son **tres o cuatro personas cada segundo** esperando de más. Por eso se mide el **percentil 99** (*99th percentile*, **p99**): el tiempo que cumplen 99 de cada 100. En la primera práctica, con un reparto como el de arriba y variación al azar, el típico (**p50**, la mitad tarda menos) es de unos 33 ms y el p99 roza los 48.

Cuantos más datos pides a la vez, más probable es que uno llegue tarde y arrastre a todo el pago. El artículo [«The Tail at Scale»](https://research.google/pubs/the-tail-at-scale/) (Dean y Barroso, 2013) lo explica. Por eso cada consulta nueva tiene que ganarse su lugar: ¿cuánto fraude detecta por cada milisegundo que cuesta?

> **Laboratorio interactivo: Cronómetro de la autorización**
>
> Sigue un pago consulta por consulta, agrega más enriquecimientos y prueba a pedirlos en paralelo o uno tras otro, hasta pasarte del presupuesto.
>
> Consultas que puedes agregar (cada una tiene un costo en tiempo y un aporte inventado de fraudes detectados de cada 100):
>
> La raya vertical es el límite de 50 ms. Barras: tiempo típico (mediana). El p99 sale de 2 000 pagos simulados con variación.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-lab-1

### Práctica (en la terminal): Mide el p99 de una decisión

En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado, simulas 100 000 decisiones con tiempos que varían al azar.

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda como `af03_presupuesto.py`.

```
# Los 50 milisegundos de una decisión, con tiempos simulados.
import math
import random

random.seed(2028)
PRESUPUESTO = 50

def tarda(mediana):
    """Un tiempo en ms: casi siempre cerca de la mediana y de vez en cuando mucho más."""
    return random.lognormvariate(math.log(mediana), 0.35)

def decision(en_paralelo, extra=0):
    recepcion = tarda(2)
    perfil, comercio, listas = tarda(8), tarda(5), tarda(3)
    primera = max(perfil, comercio, listas) if en_paralelo else perfil + comercio + listas
    viaje = tarda(6)            # necesita el perfil: va después
    reglas, modelo, cierre = tarda(6), tarda(7), tarda(2)
    mas = tarda(extra) if extra else 0
    return recepcion + primera + viaje + reglas + modelo + cierre + mas

def medir(nombre, en_paralelo, extra=0, n=100_000):
    t = sorted(decision(en_paralelo, extra) for _ in range(n))
    tarde = sum(x > PRESUPUESTO for x in t)
    print(f"{nombre:34} p50 {t[n // 2]:5.1f}  p99 {t[n * 99 // 100]:5.1f}  "
          f"fuera de 50 ms: {tarde:6d} de {n}")

medir("lecturas en paralelo", True)
medir("lecturas una tras otra", False)
medir("en paralelo y 1 consulta de 8 ms", True, extra=8)
medir("en paralelo y 1 consulta de 15 ms", True, extra=15)
```

```
python af03_presupuesto.py
```

1. Compara el p50 con el p99 de cada fila.
2. Cambia la consulta de 15 ms por una de 4: ¿cuánto cambia el número de pagos fuera de plazo?

**Qué observar:** en paralelo, p50 32,8 y p99 47,7, con 439 pagos de 100 000 fuera de plazo. Una tras otra, el p99 sube a 56,9 y los pagos tarde a 7 745. Con una consulta de 15 ms más en el camino, el típico todavía cabe (48,5) pero el 42 % de los pagos se pasa. El típico no avisa; el percentil sí.

## Sincrónico o asíncrono: decidir antes de aprobar o revisar después

> **Imagínalo así.** En un aeropuerto, el escáner de la puerta mira la maleta antes de dejarla subir. Si algo pide una investigación larga, se hace en otra sala: nadie detiene la fila de embarque para revisar el historial de tres años.

Una decisión **sincrónica** (*synchronous*) es la que el pago espera: el banco no contesta hasta tenerla. Una tarea **asíncrona** (*asynchronous*) se hace aparte: se deja en una **cola** (*queue*, una fila de mensajes pendientes) y alguien la toma cuando puede.

| Sincrónico (antes de aprobar) | Asíncrono (después) |
|---|---|
| Compra con tarjeta, transferencia antes de enviar, inicio de sesión | Actualizar perfiles y contadores, buscar redes de cuentas, crear casos, avisar a la clienta, revisar operaciones ya aprobadas |
| Tiene milisegundos | Puede tardar segundos, minutos u horas |
| Si falla, el pago se afecta | Si falla, se reintenta |

*Diagrama: **Dos carriles.** El de arriba bloquea la respuesta; el de abajo recibe una copia del evento y trabaja sin que nadie espere en la caja. Lo que descubre abajo cambia lo que verá arriba en la siguiente compra.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-4))

La regla práctica: arriba va solo lo que **cambia la decisión de este pago**. Buscar relaciones entre miles de cuentas es útil, pero tarda, y por eso se calcula abajo y se guarda como una variable que arriba se lee en un milisegundo.

## Si el motor no responde: aprobar por omisión o rechazar por omisión

Martes 14 de marzo de 2028, 10:12. Uno de los tres **nodos** (*nodes*, cada una de las computadoras que forman Centinela) se queda colgado: sigue encendido y contesta al **chequeo de salud** (*health check*, la pregunta periódica «¿estás vivo?»), pero no contesta a las compras. El repartidor de tráfico, el **balanceador** (*load balancer*), sigue mandándole un tercio. Hasta las 10:21, cuando alguien lo saca de la fila, las operaciones que le tocan se pasan del presupuesto.

No contestar no es una opción: el banco tiene que haber decidido de antemano qué hacer. Hay dos respuestas puras y ambas duelen:

- **Aprobar por omisión** (*fail open*, «fallar abierto»): todo pasa. No hay molestia; el fraude entra sin control.
- **Rechazar por omisión** (*fail closed*, «fallar cerrado»): nada pasa. No entra fraude; miles de clientas quedan sin poder pagar.

Banco Ejemplo usa un punto medio, el **modo degradado** (*degraded mode*): reglas mínimas que viven **fuera de Centinela**, en Procesadora Ejemplo para las tarjetas y en el ***switch*** del banco (el programa que enruta los pagos) para PagoAhora, porque de nada sirve un respaldo que depende de lo que se cayó.

| Operación | Regla de respaldo |
|---|---|
| Tarjeta bloqueada o comercio en lista negra | rechazar, sin importar el monto |
| Tarjeta, hasta 150,00 | aprobar |
| Tarjeta presente con chip, más de 150,00 | aprobar |
| Tarjeta no presente, más de 150,00 | rechazar |
| PagoAhora hasta 1 000,00 | enviar |
| PagoAhora de más de 1 000,00 | retener hasta que Centinela vuelva |

*Diagrama: **Tres estados.** El paso 1 lo dispara el tiempo, no que el nodo se apague: el que se colgó el 14 de marzo estaba encendido. El paso 2 no basta para volver a la normalidad: hay que revisar lo que pasó sin puntuar y liberar lo retenido.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-5))

En esos nueve minutos llegaron unas 4 860 compras con tarjeta; **1 620** cayeron en el nodo colgado y pasaron por el respaldo. Por PagoAhora, **540**. La segunda práctica reconstruye el reparto: de las 1 620 tarjetas, 1 488 aprobadas por ser de hasta 150,00, 94 aprobadas por ser presenciales con chip, 25 rechazadas (compras sin tarjeta por más de 150,00) y 13 rechazadas por lista. De los 540 pagos, 529 se enviaron y 11 quedaron retenidos, por 16 853,42. La lección que anotó el equipo: el chequeo de salud debe comprobar que el nodo **decide**, no solo que está encendido.

> **Laboratorio interactivo: El motor se cae**
>
> Elige qué hacer cuando Centinela no contesta, provoca una caída de diez minutos y compara el fraude que entra con las ventas sanas que se pierden.
>
> Con el tope, lo que pasa del monto se aprueba si la tarjeta está presente con chip y se rechaza si no.
>
> 5 400 pagos simulados (9 por segundo). El ataque multiplica por veinte el fraude. No se cuenta lo que se recupera después.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-lab-2

### Práctica (en la terminal): Reconstruye el modo degradado del 14 de marzo

Con el mismo entorno, guarda como `af03_degradado.py` y ejecútalo.

```
# El 14-3-2028 de 10:12 a 10:21: lo que decidió el modo degradado. Todo es simulado.
import random

random.seed(2028)
TOPE_TARJETA = 15_000       # 150,00 en centavos
TOPE_PAGOAHORA = 100_000    # 1 000,00 en centavos

def monto(mediana_centavos):
    return max(100, round(mediana_centavos * random.lognormvariate(0, 1.1)))

def tarjeta():
    return {"monto": monto(3_200), "presente": random.random() < 0.72,
            "bloqueada": random.random() < 0.004}

def regla_de_respaldo(op):
    if op["bloqueada"]:
        return "rechazada (lista)"
    if op["monto"] <= TOPE_TARJETA:
        return "aprobada hasta 150,00"
    return "aprobada con chip, sobre 150,00" if op["presente"] else "rechazada no presente"

cuenta = {}
rechazado = 0
for op in (tarjeta() for _ in range(1_620)):
    r = regla_de_respaldo(op)
    cuenta[r] = cuenta.get(r, 0) + 1
    if r == "rechazada no presente":
        rechazado += op["monto"]

envios = [monto(9_000) for _ in range(540)]
retenidos = [m for m in envios if m > TOPE_PAGOAHORA]

print("Tarjetas en modo degradado: 1620")
for nombre, n in sorted(cuenta.items()):
    print(f"  {nombre:34} {n:5d}")
print(f"  ventas no presentes rechazadas: {rechazado / 100:.2f}".replace(".", ","))
print(f"PagoAhora en modo degradado: {len(envios)}")
print(f"  enviadas {len(envios) - len(retenidos)}, retenidas {len(retenidos)} "
      f"({sum(retenidos) / 100:.2f})".replace(".", ","))
```

```
python af03_degradado.py
```

1. Cambia `TOPE_TARJETA` a `5_000` (50,00) y mira cuántas compras se rechazan.
2. Pon `TOPE_PAGOAHORA` en `20_000` y mira cuánto queda retenido.

**Qué observar:** con los topes del banco salen 1 488, 94, 25 y 13 para las tarjetas (las 25 rechazadas suman 6 544,23) y 11 pagos retenidos por 16 853,42. Un tope más bajo frena más compras honestas; uno más alto deja pasar más riesgo. El número correcto no sale de la técnica: lo decide Maritza.

## Por dentro: colas de eventos, almacenes en memoria y réplicas

Para contestar en milisegundos a cientos de pagos por segundo, hacen falta tres piezas de ingeniería:

- **Colas de eventos** (*event streaming*): los eventos se escriben en un registro ordenado y varios programas los leen a su ritmo. Kafka es un ejemplo del mercado. Se divide en **particiones** (*partitions*), trozos que se leen en paralelo; si se reparte por tarjeta, las compras de una misma tarjeta quedan en orden.
- **Almacenes en memoria** (*in-memory stores*): guardan las variables en la memoria del computador y no en el disco, porque la memoria contesta mucho más rápido. Redis es un ejemplo.
- **Réplicas** (*replicas*): una copia de los datos en un **segundo centro de datos**, para que la falla de un lugar no deje a Centinela sin historia.

Un detalle tiene nombre: ¿cuántas decisiones hay en curso a la vez? Por la **ley de Little** (*Little's law*), es la tasa de llegada por el tiempo de cada una: 350 por segundo por 0,031 segundos son unas **11** decisiones simultáneas. Si cada una pasara a tardar medio segundo, serían 175, y ahí empiezan las colas.

*Diagrama: **Por dentro.** El balanceador reparte entre nodos; los nodos leen variables de un almacén en memoria con su réplica; la cola recibe cada evento para lo que se hace después (línea punteada) y alimenta los almacenes.* ([ver el diagrama](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html#03-diagrama-6))

Las réplicas y la consistencia entre centros de datos tienen sus propios problemas, que se estudian en [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html). Los sistemas que actualizan los contadores conforme llegan los eventos se ven en el capítulo 5.

## Ejemplos del mercado: plataformas de proveedor frente a desarrollos propios

Un banco no suele escribir todo esto desde cero. Hay dos caminos, y muchos combinan ambos.

| Camino | Ejemplos públicos | A favor | En contra |
|---|---|---|---|
| Plataforma de un proveedor | [FICO Falcon](https://www.fico.com/en/products/fico-falcon-fraud-manager), Feedzai, NICE Actimize, SAS Fraud Management, Featurespace | llega con reglas, pantallas y modelos aprendidos de muchos bancos | depende del proveedor y de sus tiempos |
| Desarrollo propio | colas y almacenes como Kafka, [Flink](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/) y [Redis](https://redis.io/docs/latest/develop/data-types/sorted-sets/) | se ajusta a los datos y al banco | hay que mantenerlo y operarlo día y noche |

**Centinela** está en el medio: es una plataforma de proveedor con reglas del banco y modelos propios de Aurora encima. La puntuación que ofrece la red de tarjetas (por ejemplo, Visa Advanced Authorization o Mastercard Decision Intelligence) es otro servicio de terceros: el banco **emisor** (*issuer*, el que entregó la tarjeta) puede usarla como un dato más.

> **En la práctica.** Si te piden «una consulta más» para el antifraude, pide tres números: cuánto tarda en el p99, cuánto fraude detecta que hoy se escapa y qué hace el motor si esa consulta no contesta. Una consulta a un servicio externo sin tiempo límite puede tumbar a todo el motor el día que ese servicio se ponga lento.

> **Un caso real.** Un banco de la región tuvo una caída de su antifraude con una regla de respaldo escrita años antes para un volumen mucho menor, que nadie había probado. Rechazó casi todo lo que no era presencial y la atención se llenó de llamadas. Desde entonces, prueba el modo degradado a propósito cada pocos meses, en horas de poco movimiento y con un tope que se puede ajustar.

**Lo que te llevas:** La decisión tiene un presupuesto de tiempo fijo; cada dato que se agrega debe ganarse su lugar en esos milisegundos.

### Pruébate

- **¿En qué se gastaron los 31 ms de la compra de 73,15?**
  Respuesta: Recepción 2, enriquecimiento 14, reglas 6, modelo 7, decisión y registro 2.
- **¿Qué mide el p99 y por qué no basta con el tiempo típico?**
  Respuesta: El tiempo que cumplen 99 de cada 100; en un viernes con 350 compras por segundo, el 1 % lento son varias personas cada segundo.
- **¿Qué va en el carril sincrónico y qué en el asíncrono?**
  Respuesta: Arriba, lo que cambia la decisión de ese pago; abajo, perfiles, grafos, casos y avisos.
- **¿Por qué las reglas de respaldo viven fuera de Centinela?**
  Respuesta: Porque si dependieran de Centinela caerían con él.
- **¿Qué falló en el chequeo de salud del 14 de marzo?**
  Respuesta: Comprobaba que el nodo estaba encendido, no que decidiera.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un «fallo gris» (*gray failure*) y por qué es más difícil de detectar que un corte total?
   Pista: busca «gray failure» en sistemas en la nube.
2. ¿Cómo funciona un «cortacircuitos» (*circuit breaker*) entre un sistema y un servicio lento?
   Pista: busca «circuit breaker pattern».
3. ¿Qué pasa con el orden de las compras de una misma tarjeta si cambia el número de particiones?
   Pista: documentación de Apache Kafka.
4. ¿Qué es la «consistencia eventual» y qué efecto puede tener en un contador de compras?
   Pista: busca «eventual consistency».
5. ¿Cuánto tarda la memoria de un computador frente a un disco sólido?
   Pista: busca «latency numbers every programmer should know».

### Para saber más

- [Dean y Barroso: The Tail at Scale (inglés)](https://research.google/pubs/the-tail-at-scale/) · por qué pesa el percentil alto
- [Apache Kafka: documentación (inglés)](https://kafka.apache.org/documentation/) · colas y particiones
- [Google, libro de SRE: sobrecarga (inglés)](https://sre.google/sre-book/handling-overload/) · qué hacer cuando todo llega junto
- [Procesadores de tarjetas, cap. 9: stand-in](https://aaramirez.github.io/procesadores-de-tarjetas/09-stand-in.html) · cuando el que no contesta es el emisor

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

---

# La decisión: aprobar, retar o rechazar

*Sábado, 22:10. Patricia compra un televisor de 640,00 y Centinela le pone 712 puntos: ni tan bajo como para dejar pasar ni tan alto como para frenar. El banco le pide una prueba más.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/antifraude/07-la-decision.html.

Sábado 20 de mayo de 2028, 22:10. **Patricia Rojas** está en su casa, con el teléfono en la mano, comprando en la tienda en línea **Hogar Ejemplo** un televisor de **640,00** con su tarjeta de crédito terminada en **0181**. **Centinela**, la plataforma antifraude de Banco Ejemplo, ve dos cosas raras: el monto es unas **18 veces** su compra promedio (34,50) y en esa tarjeta no había nada de esta categoría. Todo lo demás es normal: es su teléfono de siempre. La puntuación sale en **712**.

El [capítulo anterior](https://aaramirez.github.io/antifraude/06-modelos-y-puntuacion.html) terminó con un número de 0 a 999. Un número no hace nada por sí solo: alguien tiene que decidir qué se hace con él. Eso es este capítulo. A los pocos segundos el teléfono de Patricia vibra con una notificación. Ella apoya el dedo y a los **40 segundos** la compra está aprobada.

## La analogía del semáforo con luz amarilla

> **Imagínalo así.** Un semáforo con solo verde y rojo obligaría a elegir entre pasar y frenar en seco. La luz amarilla crea un tercer momento: «todavía no decidas, mira mejor». En el banco, el amarillo es pedirle algo más a la persona: que confirme desde su app, que escriba un código, que conteste una llamada. La duda no la resuelve el motor: la resuelve una prueba.

Los tres colores tienen nombre técnico. **Aprobar** (*approve*) deja seguir la operación. **Retar** (*challenge*, o *step-up*, subir un escalón de seguridad) pide una prueba más antes de decidir. **Rechazar** (*decline*) la detiene. Hay un cuarto camino, que no es un color: **revisar después** (*review*), que aprueba la operación y deja una alerta para que una persona la mire.

La analogía se rompe en un punto: el amarillo de la calle dura segundos para todos igual; el reto lo contesta una persona, que puede tardar, equivocarse o no estar.

## La matriz de decisión: puntuación, monto y canal

La **matriz de decisión** (*decision matrix*) es la tabla que dice, para cada combinación de puntuación, canal y situación, qué se hace. No la escribe el modelo: la escribe el negocio. En Banco Ejemplo, la dueña es **Maritza Colmenares**, gerenta de prevención de fraude.

En mayo de 2028, la matriz para tarjeta es esta:

| Canal | Aprobar | Retar | Rechazar |
|---|---|---|---|
| Compra en línea (**tarjeta no presente**, *card not present*) | menos de 600 | 600 a 849 | 850 o más |
| Compra con chip en una tienda (**tarjeta presente**, *card present*) | menos de 900 | no se reta | 900 o más |

*Diagrama: **Los mismos puntos, dos respuestas.** La barra de arriba es la compra en línea y la de abajo, la compra con chip. El televisor de Patricia (712) cae en la franja amarilla de arriba; si la misma puntuación saliera de una compra con chip, se aprobaría.* ([ver el diagrama](https://aaramirez.github.io/antifraude/07-la-decision.html#07-diagrama-1))

¿Por qué con el chip no se reta? Porque el chip ya es una prueba fuerte (firma cada compra, ver [Banca, cap. 12](https://aaramirez.github.io/banca/12-tarjetas-y-redes.html)) y en el mostrador no hay forma cómoda de pedir otra: la fila espera. Por eso el corte de rechazo sube a 900.

**El canal** cambia mucho más que el número: en otros canales las tres palabras significan cosas distintas.

| Canal | Lo que suele ser «retar» | Lo que suele ser «rechazar» |
|---|---|---|
| Pago inmediato (PagoAhora) | aviso que explica el riesgo, confirmación y pausa | no enviar |
| Inicio de sesión | pedir un factor más | bloquear la sesión |
| Apertura de cuenta | pedir otro documento o una videollamada | no abrir |

No asumas que un 884 en una transferencia y un 884 en una compra llevan a la misma acción: cada canal tiene sus cortes, y los de PagoAhora y de la app los verás en los capítulos [11](https://aaramirez.github.io/antifraude/11-toma-de-cuenta.html) y [12](https://aaramirez.github.io/antifraude/12-pagos-inmediatos-y-mulas.html).

¿Y el **monto**? En Centinela entra por dos puertas: es una de las variables que mueven la puntuación (el televisor de 640,00 pesa justo por ser grande para Patricia) y aparece en reglas duras encima de la matriz (por ejemplo, el **modo degradado**, *degraded mode*, aprueba hasta 150,00 si el motor no contesta, [cap. 3](https://aaramirez.github.io/antifraude/03-el-flujo-en-tiempo-real.html)). Algunos bancos escriben además cortes distintos por tramo de monto; en una versión **ilustrativa** (no es la de Centinela) se vería así:

| Monto (ejemplo) | Retar desde | Rechazar desde |
|---|---|---|
| menos de 20 | 750 | 920 |
| de 20 a 300 | 600 | 850 |
| más de 300 | 500 | 800 |

La idea es la de siempre: cuanto más hay en juego, menos duda se tolera. El [cap. 8](https://aaramirez.github.io/antifraude/08-falsos-positivos.html) le pone precio a esa idea.

Antes de mirar los números, prueba a ser tú quien pone los cortes.

> **Laboratorio interactivo: Semáforo: mueve los cortes y mira cuántas compras caen en cada color**
>
> Son 10 000 compras simuladas. Mueve los cortes, cambia de canal y el porcentaje de retos que se abandonan. Al final puedes revelar cuáles eran de la banda.
>
> Cada barra es un grupo de compras con puntuación parecida; la altura es cuántas hay (en escala comprimida para que se vean las pocas de la derecha).
>
> Se usa en la página: https://aaramirez.github.io/antifraude/07-la-decision.html#07-lab-1

### Práctica (en la terminal): Aplica la matriz a 10 000 compras

Vas a escribir la matriz como código y contar qué pasa con cada compra, incluido el televisor. En la carpeta `antifraude` del [cap. 1](https://aaramirez.github.io/antifraude/01-el-guardia-que-decide.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\antifraude
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/antifraude
source .venv/bin/activate
```

Guarda este programa como `af07_matriz.py`. Solo usa la biblioteca estándar y no envía nada a la red.

```
# La matriz de decisión sobre 10 000 compras simuladas de Patricia y sus vecinos.
import random
from collections import Counter

random.seed(2028)

# Matriz vigente en mayo de 2028: (retar desde, rechazar desde)
MATRIZ = {
    "en línea": (600, 850),
    "chip": (None, 900),      # con la tarjeta en la mano no se reta
}

def decidir(puntos, canal):
    reto, rechazo = MATRIZ[canal]
    if puntos >= rechazo:
        return "rechazar"
    if reto is not None and puntos >= reto:
        return "retar"
    return "aprobar"

def puntuacion():
    """Casi todo es tranquilo; unas pocas operaciones salen altas."""
    tramo = random.choices([(0, 199), (200, 399), (400, 599), (600, 849), (850, 999)],
                           weights=[520, 290, 150, 36, 4])[0]
    return random.randint(*tramo)

def reto(puntos):
    """Cómo termina un reto: respuesta, medio de aviso y su costo."""
    medio = "app" if random.random() < 0.96 else "sms"
    costo = 0.02 if medio == "sms" else 0.00
    if random.random() < 0.06:
        return "abandonado", medio, costo
    return "respondido", medio, costo

# El caso de la noche del sábado 20 de mayo
print("Televisor de 640,00 en línea, puntuación 712:", decidir(712, "en línea"))
print("La misma puntuación con chip en la tienda:  ", decidir(712, "chip"))

cuenta = Counter()
medios = Counter()
costo_total = 0.0
for _ in range(10_000):
    canal = "en línea" if random.random() < 0.40 else "chip"
    puntos = puntuacion()
    accion = decidir(puntos, canal)
    cuenta[canal, accion] += 1
    if accion == "retar":
        resultado, medio, costo = reto(puntos)
        cuenta["reto", resultado] += 1
        medios[medio] += 1
        costo_total += costo

for canal in MATRIZ:
    total = sum(n for (c, _), n in cuenta.items() if c == canal)
    print(f"\n{canal}: {total} compras")
    for accion in ("aprobar", "retar", "rechazar"):
        n = cuenta[canal, accion]
        print(f"  {accion:9} {n:5}  ({n / total:.1%})")

retos = cuenta["reto", "respondido"] + cuenta["reto", "abandonado"]
print(f"\nRetos: {retos}, abandonados: {cuenta['reto', 'abandonado']}"
      f" ({cuenta['reto', 'abandonado'] / retos:.1%})")
print(f"Por app: {medios['app']}, por SMS: {medios['sms']}, "
      f"costo de mensajes: {costo_total:.2f}".replace(".", ","))
```

Ejecútalo y después juega con los cortes:

```
python af07_matriz.py
```

1. Baja el corte de reto en línea de 600 a 500 y vuelve a ejecutar.
2. Cambia la línea `"chip"` de `MATRIZ` a `(700, 900)`: ¿qué significaría retar en una tienda?

**Qué observar:** el televisor da `retar` en línea y `aprobar` con chip. De 4 013 compras en línea, 3 833 se aprueban (95,5 %), 170 se retan (4,2 %) y 10 se rechazan (0,2 %); de 5 987 con chip, 22 se rechazan (0,4 %). De los 170 retos se abandonan 8 (4,7 %: el 6 % es un promedio, y con pocos casos se desvía). Los mensajes cuestan 0,10 en total: el costo de un reto no está en el aviso, está en la venta que se cae.

## Retar: autenticación escalonada, código por mensaje, llamada o confirmación en la app

La **autenticación escalonada** (*step-up authentication*) es pedir más pruebas solo cuando el riesgo lo justifica, en vez de pedirlas siempre. Dos formas muy comunes son un **código de un solo uso** (**OTP**, *one-time password*) que llega por **SMS** (*Short Message Service*, servicio de mensajes cortos) y una **aprobación en la app**. El mensaje viaja a la línea del celular, identificada por su **SIM** (*Subscriber Identity Module*, el chip de la línea). Los factores y por qué unos resisten el engaño mejor que otros están en [Banca digital, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html), y el protocolo que lo lleva a las compras en línea, en [Pasarelas de pago, cap. 8](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html).

Lo que más pesa es que quien contesta sea quien debe contestar. Prueba las dos caras.

> **Laboratorio interactivo: Sigue un reto: contéstalo como la clienta y como la banda**
>
> Elige quién está al otro lado y cómo llega el reto. Piensa qué pasará antes de enviarlo.
>
> Antes de enviar el reto, piensa qué pasará. Luego elige qué hace quien está al otro lado.
>
> Se usa en la página: https://aaramirez.github.io/antifraude/07-la-decision.html#07-lab-2

Estas son las formas habituales y su punto débil.

| Forma de retar | Cómo funciona | Punto débil |
|---|---|---|
| **Código por mensaje** (OTP por SMS) | se envía un número que hay que escribir | llega a quien tenga la línea: SIM duplicada, engaño telefónico |
| **Aprobación en la app** (notificación con huella o rostro) | la clienta ve monto y comercio y confirma con su propio equipo | exige app instalada y señal de datos |
| **Llamada** automática o de una persona | se confirma por voz | lenta y cara; y los estafadores también llaman |
| **Llave de acceso** (*passkey*) | una clave ligada al equipo y al sitio | requiere que el equipo la admita |

El **NIST** (*National Institute of Standards and Technology*, Instituto Nacional de Estándares y Tecnología de Estados Unidos) publica una guía de identidad digital, [SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) (**SP**, *Special Publication*, publicación especial), donde la red telefónica para enviar códigos figura como **autenticador restringido** (*restricted authenticator*) y pide mirar señales como un cambio de SIM antes de usarla. Por eso Banco Ejemplo manda primero la notificación a la app y deja el SMS como respaldo: la notificación cuesta 0,00 y el SMS, **0,02**.

El televisor siguió este camino. La compra en línea se pregunta **antes** de la autorización, con **3-D Secure** (*Three-Domain Secure*, el protocolo de **EMVCo**, la organización de las normas de las tarjetas con chip, **EMV**, iniciales de Europay, Mastercard y Visa): el **ACS** (*Access Control Server*, el servidor del emisor que autentica al comprador, operado por Procesadora Ejemplo) consulta a Centinela, este contesta retar y el ACS pide la aprobación en la app. Después llega la autorización con la prueba adjunta.

*Diagrama: **El reto del televisor.** Las columnas son los participantes y el tiempo baja. La parte ③ y ④ es lo que dura milisegundos; la ⑥, los 40 segundos que se toma Patricia. La tienda nunca ve la huella.* ([ver el diagrama](https://aaramirez.github.io/antifraude/07-la-decision.html#07-diagrama-2))

No todos los pagos admiten preguntar antes. Si un comercio en línea no usa 3-D Secure, la autorización llega sola y en el mensaje de autorización **no hay forma de hacerle una pregunta** a la clienta. Entonces el banco solo puede aprobar o rechazar. En Banco Ejemplo, una compra así cuya puntuación cae en la franja de reto **se rechaza con `05`**: se avisa a la clienta y ella reintenta.

Un reto termina en uno de cuatro finales, y cada uno le enseña algo al motor.

*Diagrama: **Cuatro finales de un reto.** Desde «reto enviado» salen cuatro flechas: aprueba, niega, no contesta o abandona. Debajo de cada final está lo que hace el banco.* ([ver el diagrama](https://aaramirez.github.io/antifraude/07-la-decision.html#07-diagrama-4))

## Rechazar con cuidado: el código de respuesta y lo que ve la clienta

Cuando el motor rechaza, la respuesta viaja al comercio como un **código de respuesta** (*response code*), dos dígitos del mensaje de autorización (**ISO 8583**, el idioma de las tarjetas, de la **ISO**, *International Organization for Standardization*, Organización Internacional de Normalización; campo por campo en [Procesadores, cap. 6](https://aaramirez.github.io/procesadores-de-tarjetas/06-iso-8583-a-fondo.html)). Algunos que ya conoces:

| Código | Significado |
|---|---|
| `00` | aprobada |
| `05` | no aprobar (*do not honor*), sin más detalle |
| `43` | tarjeta robada |
| `59` | sospecha de fraude |
| `61` / `65` | límite de monto o de frecuencia |

La norma tiene un código `59` para «sospecha de fraude», pero Banco Ejemplo **no se lo manda al comercio**: responde `05`. Si dijera «fraude», le daría al atacante una pista para saber qué probar después, y a la clienta un rótulo injusto en la caja.

*Diagrama: **Un rechazo de ida y vuelta.** El comercio solo recibe `05`. La explicación llega por otro canal: la app de la clienta, que además puede decir «sí, fui yo» y dejar pasar un reintento.* ([ver el diagrama](https://aaramirez.github.io/antifraude/07-la-decision.html#07-diagrama-3))

El mensaje a la clienta importa tanto como la decisión:

- **Rápido**: en segundos, por la app, no al día siguiente.
- **Claro y sin acusar**: «Frenamos una compra de 320,00 en una tienda del exterior. ¿Fuiste tú?».
- **Con salida**: un botón «fui yo» y otro «no fui yo», y un teléfono al que llamar.
- **Sin enlaces ni pedidos de claves**: un correo o mensaje con enlace es justo lo que imita un estafador ([Banca digital, cap. 4](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html)).

## Acciones después de decidir: bloquear la tarjeta, avisar, retener o abrir un caso

La respuesta de la autorización se envía en milisegundos. Lo demás se hace por la **vía lenta** (*asynchronous path*, lo que corre después sin que nadie espere), con eventos en una cola:

- **Avisar**: notificación de la compra o del rechazo.
- **Bloquear**: la tarjeta, la sesión o el dispositivo, hasta que se aclare.
- **Retener** (*hold*): dejar un pago pendiente unos minutos u horas; en pagos inmediatos, el dinero todavía no salió.
- **Abrir un caso** (*case*): llevar la operación a la cola de una analista ([cap. 9](https://aaramirez.github.io/antifraude/09-casos-y-analistas.html)).

No toda rareza merece una persona: abrir un caso cuesta tiempo, así que solo entran las que pueden mover dinero o delatar un patrón.

*Diagrama: **La decisión y lo que dispara.** Arriba, los tres colores. Abajo, las acciones de la vía lenta, que pueden combinarse. Todo termina en el registro: sin él no se puede explicar ni aprender.* ([ver el diagrama](https://aaramirez.github.io/antifraude/07-la-decision.html#07-diagrama-5))

Cada decisión queda registrada con el evento, las variables que usó, la puntuación, las razones, la acción y la versión de las reglas. Es lo que se muestra cuando la clienta pregunta «¿por qué me rechazaron?» y lo que sirve para probar cambios sin adivinar ([cap. 10](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html)).

## Decidir distinto por segmento: la clienta de siempre, la nueva y la empresa

Dos personas con la misma puntuación no son el mismo riesgo. Un **segmento** (*segment*) es un grupo de clientes al que se le aplica una política propia.

| Segmento | Qué sabe el motor | Cómo se suele decidir (ilustrativo) |
|---|---|---|
| Clienta de siempre | años de historia, equipos conocidos | se le reta menos: su perfil ya explica mucho |
| Clienta nueva | casi nada | cortes más exigentes y límites bajos al principio |
| Empresa | muchos montos grandes, varios usuarios | doble aprobación y límites por rol ([Banca digital, cap. 13](https://aaramirez.github.io/banca-digital/13-banca-para-empresas.html)) |

El peligro está en el sesgo: si la política trata peor a un grupo por dónde vive o cuántos años tiene, eso es un problema de equidad y de regulación, no solo de fraude. La matriz por segmento se revisa como cualquier cambio ([cap. 10](https://aaramirez.github.io/antifraude/10-ajustar-sin-romper.html)) y lo de equidad está en el curso sobre **IA** (*Artificial Intelligence*, inteligencia artificial) [IA responsable](https://aaramirez.github.io/ia-responsable/02-sesgo-y-equidad.html).

## Cuánto cuesta cada reto: abandono, llamadas al centro de atención y comisiones

El amarillo parece gratis: no frena a nadie. No lo es.

- **Abandono** (*abandonment*): el **6 %** de los retos no se completa. De cada 1 000, 60 ventas se caen, y algunas eran de la clienta honesta.
- **Mensajes**: la notificación cuesta 0,00 y el SMS de respaldo 0,02. Con miles de retos al día, el SMS también se suma.
- **Llamadas**: quien no entiende el reto llama a Contacto Uno, y cada llamada cuesta.
- **Comisiones y servicios**: el proveedor del mensaje y el del servicio de autenticación cobran.
- **Confianza**: una clienta retada en cada compra termina usando otra tarjeta.

El [cap. 8](https://aaramirez.github.io/antifraude/08-falsos-positivos.html) junta todo en un solo precio de **0,40** por reto y lo compara con lo que cuesta un fraude y una falsa alarma.

La matemática que convierte una puntuación en una decisión (cortes, probabilidad de incumplimiento, calibración) está en [Matemática del riesgo financiero, cap. 10](https://aaramirez.github.io/mate-riesgo-financiero/10-scoring-y-validacion.html).

### Práctica (en el navegador): Cómo escribe los tres colores una pasarela del mercado

Abre la documentación pública de Stripe Radar (un ejemplo del mercado; no necesitas cuenta), las páginas sobre [evaluación de riesgo](https://docs.stripe.com/radar/risk-evaluation) y sobre [reglas](https://docs.stripe.com/radar/rules).

1. En la primera, busca el rango de la puntuación de riesgo y desde qué valor se considera «elevado» y «alto».
2. En la segunda, busca una regla que pida 3-D Secure según el nivel de riesgo y el monto.
3. Compara su semáforo con el de Centinela: ¿qué canal o qué dato le falta?

**Qué observar:** a diciembre de 2026 la puntuación iba de 0 a 99, con riesgo elevado desde 65 y alto desde 75; las reglas combinan nivel de riesgo y monto para pedir 3-D Secure o bloquear. La estructura es la de la matriz, con otros números: cada plataforma tiene su escala y su corte, así que un 700 de un sistema no se compara con un 70 de otro.

> **En la práctica.** Cuando una clienta reclama «me rechazaron», la pregunta no es «¿por qué el banco es desconfiado?», sino «¿qué decisión, con qué puntuación, qué razones y qué versión de reglas?». Con eso, atención responde en minutos y el equipo de fraude sabe si hay que ajustar algo.

**Lo que te llevas:** Entre aprobar y rechazar hay un tercer camino: retar, que traslada la duda a una prueba más y cuesta menos que el error.

### Pruébate

- **¿Qué distingue a «retar» de «revisar después»?**
  Respuesta: Retar detiene la operación hasta que la persona pruebe quién es; revisar la deja pasar y crea una alerta para una analista.
- **¿Por qué el televisor de 712 se retó y una compra con chip de 712 se habría aprobado?**
  Respuesta: Porque con chip no se reta y el corte de rechazo es 900: la tarjeta en la mano ya es una prueba.
- **¿Por qué Banco Ejemplo responde `05` y no `59`?**
  Respuesta: Para no revelar la sospecha al comercio ni darle pistas al atacante; la explicación va por la app a la clienta.
- **¿Qué gana la banda si el reto es un código por SMS y duplicó la SIM?**
  Respuesta: Que el código le llega a ella: el SMS prueba que se tiene la línea, no que se es la clienta.
- **¿Qué pasa si un comercio en línea no usa 3-D Secure y Centinela duda?**
  Respuesta: No puede preguntar durante la autorización: si la puntuación cae en la franja de reto, rechaza con `05`, avisa y la clienta reintenta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son el método 3DS y el flujo «sin fricción», y qué datos usan para no retar?
   Pista: busca «EMV 3DS frictionless flow».
2. ¿Cómo falsifica alguien una notificación de aprobación y qué es la «fatiga de notificaciones»?
   Pista: busca «MFA fatigue push bombing».
3. ¿Qué exige la norma de tu país sobre la autenticación de pagos en línea?
   Pista: busca la circular del supervisor bancario sobre banca electrónica.
4. ¿Por qué el SMS viaja sin cifrado de extremo a extremo?
   Pista: busca «SS7 SMS interception».

### Para saber más

- [Pasarelas de pago, cap. 8: 3-D Secure](https://aaramirez.github.io/pasarelas-de-pago/08-3-d-secure.html) · el protocolo del reto en línea
- [Banca digital, cap. 4: autenticación fuerte](https://aaramirez.github.io/banca-digital/04-autenticacion-fuerte.html) · factores y sus engaños
- [NIST SP 800-63B: autenticación y ciclo de vida de autenticadores (inglés)](https://pages.nist.gov/800-63-4/sp800-63b.html) · guía oficial
- [Stripe Radar: reglas (inglés)](https://docs.stripe.com/radar/rules) · documentación de ejemplo
- [EMVCo: 3-D Secure (inglés)](https://www.emvco.com/emv-technologies/3-d-secure/) · norma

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
