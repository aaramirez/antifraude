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
