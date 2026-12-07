# INFORME DE INCIDENTES

## Contexto General

Para la revisión de los incidentes, he tratado de asumir el contexto como si estuviera trabajando sobre la nube de AWS. Sin embargo, en el último incidente sí sentí que me hizo falta contar con mayor información y/o realizar un levantamiento de requerimientos más detallado para llevar a cabo la evaluación.

En la mayoría de los proyectos en los que he trabajado, procuro realizar el levantamiento de requerimientos recopilando la mayor cantidad de información que el cliente pueda proporcionarme. Asimismo, intento profundizar y plantear preguntas que permitan retar al cliente a brindar respuestas más completas, ya que en muchas ocasiones existe cierta dificultad o reserva al momento de compartir información y datos relevantes.

Por esta razón, considero fundamental concientizar al cliente sobre la importancia de un buen levantamiento de requerimientos, dado que la calidad y el nivel de detalle de la información recopilada se verán directamente reflejados en el diseño de la solución y en las arquitecturas propuestas, asegurando que estas se encuentren alineadas con los objetivos específicos del negocio.

## Incidente 1 · Contenedor en bucle de reinicios por archivo de arranque inexistente

**Incidente 1 · Un servicio en bucle.** Un contenedor reinicia sin parar. En el registro dice que no encuentra el archivo de arranque del servidor. Se descubre que el proyecto pasó a compilarse como sitio estático hace semanas, así que ese archivo ya no se genera — pero el contenedor figuraba «sano» todo ese tiempo porque corría una imagen anterior al cambio, y el problema apareció recién con el primer pull.

¿Qué falló, además del código? Nos interesa **por qué nadie se enteró en semanas** y qué habría hecho que se notara el mismo día.

### Contexto

El proyecto pasó a compilarse como **sitio estático**, por lo que ya no se genera el archivo de arranque del servidor. El Dockerfile seguía ejecutando. La imagen nueva se construyó y se publicó, pero **nunca se ejecutó antes de llegar al entorno**. El servicio siguió "sano" porque corría una imagen anterior al cambio. Cuando un nodo/tarea hizo el primer pull de la imagen nueva, el contenedor empezó a caer en bucle.

**Causa raíz técnica:** desajuste entre el artefacto de build (estático) y el comando de arranque de la imagen

**Causa raíz real del nadie se enteró:** el sistema no tenía ningún punto en el que se comprobara que *la imagen que se construye es la que se ejecuta y que arranca*.

### Qué falló además del código

| **#** | **Fallo de proceso / plataforma**                                                      | **Efecto**                                                                                                                                        |
|--------|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | **Tag mutable** (:latest o similar) en ECR y en la task definition                     | Lo que "está desplegado" y lo que "está en el registro" divergen sin que nadie lo vea. El pull tardío trae un contenido distinto al que se probó. |
| 2      | **Merge ≠ despliegue**: el pipeline publicaba la imagen, pero no forzaba un despliegue | El cambio quedó "detenido" semanas. El fallo se desplazó en el tiempo a un momento aleatorio (reemplazo de nodo, escalado, reinicio).             |
| 3      | **CI sin smoke test**: se hace docker build + push, pero nunca docker run              | Una imagen que no arranca pasa todas las comprobaciones.                                                                                          |
| 4      | **Health check mide el contenedor viejo**                                              | "Sano" era cierto pero irrelevante: validaba la versión anterior.                                                                                 |
| 5      | **Sin alarma de tareas en bucle**                                                      | El bucle era visible en la consola, pero nadie lo miraba.                                                                                         |

### Por qué nadie se enteró en semanas

Cada capa daba una señal positiva falsa: CI en verde (solo compila), imagen publicada en ECR (existe), servicio en verde (versión vieja), ALB healthy (tarea vieja). **No existía ninguna comprobación que contrastara versión desplegada vs. versión construida.**

### Qué lo habría hecho visible el mismo día

1. **Docker run + curl**: el pipeline habría fallado en el Pull Request que cambió a estático.
2. **Despliegue automático por SHA tras cada merge**: la tarea nueva habría fallado el health check del ALB en minutos,haciendo rollback.

3. **Alarma sobre RunningTaskCount < DesiredTaskCount** y sobre el patrón de log Cannot find module.
4. **Chequeo de deriva** (digest desplegado ≠ digest de la última imagen publicada) → alerta diaria.

### Plan priorizado de dos semanas

#### Semana 1: detectar y contener (impacto alto, esfuerzo bajo)

| **Día** | **Acción**                                                                   | **Prioridad** |
|---------|------------------------------------------------------------------------------|---------------|
| 1       | **Estabilizar**: corregir Dockerfile (servir estático con nginx) y desplegar | P0            |
| 1       | **Alarmas de bucle/tareas caídas** (CloudWatch + EventBridge → SNS)          | P0            |
| 2–3     | **Smoke test en CI** que bloquee el merge                                    | P0            |
| 3–4     | **Tags inmutables por SHA** + ECR + despliegue por digest                    | P1            |
| 4–5     | **Circuit breaker con rollback** en el servicio ECS                          | P1            |

#### Semana 2: cerrar la causa de fondo y evitar repetición

| **Día** | **Acción**                                                                                      | **Prioridad** |
|---------|-------------------------------------------------------------------------------------------------|---------------|
| 6–7     | **Despliegue automático en cada merge a main** (staging → producción)                           | P1            |
| 8       | **Chequeo de deriva** programado (Lambda/EventBridge)                                           | P2            |
| 9       | **Checklist de PR** para cambios de build/runtime + Dockerfile                                  | P2            |
| 10      | **Simulacro**: romper a propósito el arranque en staging y medir tiempo de detección y rollback | P2            |

### Deliberadamente fuera de este plan de dos semanas

- **Reescribir toda la infraestructura como IaC** (Terraform/CDK): solo se versionan los cambios que toca este plan.
- **Observabilidad completa** (tracing distribuido, SLOs formales, dashboards generales): solo las alarmas directamente ligadas al incidente.

- **Auditoría de los demás servicios** en busca del mismo patrón: se hace solo el chequeo de tags mutables.
- **Escaneo de vulnerabilidades y firmado de imágenes**: valioso, pero no relacionado con este fallo.

- **Culpabilizar o formar a personas concretas**: el fallo es de proceso; no se plantea formación en esta ventana.

## Incidente 2 · Correos que no Llegaron

**Incidente 2 · Correos que no llegaron.** El servicio de correo estuvo caído seis horas. Los demás servicios publican avisos en un bus de eventos y siguen su curso sin esperar respuesta —a propósito: el proceso de negocio no se detiene porque el correo falle—. Al volver, los correos de esas seis horas no salieron nunca. Nadie se dio cuenta hasta que un candidato reclamó.

### Contexto

El servicio de correo estuvo caído seis horas. Los demás servicios publicaron sus avisos y continuaron, tal como está diseñado. Al volver el servicio, **los avisos de esas seis horas nunca se entregaron**: no se reintentaron, no quedaron en ninguna cola y no había forma de reproducirlos. Nadie lo supo hasta que un candidato reclamó.

**Causa raíz:** el desacoplamiento se hizo a medias. Se desacopló el *envío* (no esperar), pero no se garantizó la *entrega durable* (que lo no enviado se conserve hasta poder enviarse). Y no existía ninguna señal que comparara "correos que debían salir" con "correos que salieron".

| **#** | **Fallo**                                                                                                   | **Efecto**                                                                                         |
|--------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| 1      | **Sin colchón durable entre el bus y el consumidor** (entrega directa de EventBridge al servicio de correo) | Si el consumidor no responde, la entrega depende solo de la política de reintentos de EventBridge. |
| 2      | **Política de reintentos y edad máxima del evento sin revisar**                                             | Los eventos se descartan al agotar los reintentos, o nunca se consideran fallidos.                 |
| 3      | **Sin una cola DLQ** en el destino de la regla                                                              | Un evento que no se entrega **desaparece sin dejar rastro**.                                       |
| 4      | **Sin alarmas** sobre entregas a DLQ ni antigüedad de mensajes pendientes                                   | Seis horas de fallos sin una sola alerta.                                                          |
| 5      | **Sin archivo ni replay del bus**                                                                           | No hay forma sencilla de recuperar los eventos perdidos.                                           |
| 6      | **Sin conciliación de negocio** (correos solicitados vs. enviados)                                          | El único detector fue el candidato afectado.                                                       |
| 7      | **Consumidor no idempotente** (a verificar)                                                                 | Un replay masivo podría enviar duplicados.                                                         |
| 8      | **Sin dueño ni procedimiento** para "el correo falló"                                                       | Nadie era responsable de mirarlo.                                                                  |

### Plan priorizado de dos semanas, Incidente

#### Semana 1: no perder más correos

| **Día** | **Acción**                                                                            | **Prioridad** |
|---------|---------------------------------------------------------------------------------------|---------------|
| 1       | **A.** Identificar y reenviar los correos perdidos; ejecutar el paso 0 (causa exacta) | P0            |
| 2-3     | **B.** Cola SQS + DLQ entre el bus y el servicio de correo                            | P0            |
| 3-4     | **C.** Alarmas de DLQ, antigüedad y fallos de la regla                                | P0            |
| 5       | **D.** Idempotencia del consumidor                                                    | P1            |

#### Semana 2: poder recuperar y detectar por resultado

| **Día** | **Acción**                                                                                   | **Prioridad** |
|---------|----------------------------------------------------------------------------------------------|---------------|
| 6-7     | **E.** Archivo del bus y prueba de replay                                                    | P1            |
| 8       | **F.** Conciliación solicitados vs. enviados                                                 | P1            |
| 9       | **G.** Dueño, procedimiento y canal de guardia                                               | P2            |
| 10      | Simulacro: caída del correo de 30 min en staging; medir detección y recuperación sin pérdida | P2            |

### Comprobación

| **Arreglo**                       | **Cómo compruebo que quedó resuelto**                                                                                              | **Resultado esperado**                                                             |
|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| **A. Recuperar correos perdidos** | Comparar los eventos publicados en esas 6 horas con los correos enviados, y confirmar a mano con una muestra de 5 a 10 candidatos. | Lista de afectados en 0 sin reenviar y muestra confirmada.                         |
| **B. Cola SQS + DLQ**             | Detener el consumidor, publicar 50 eventos, comprobar que se acumulan en la cola, reactivar el consumidor.                         | Salen los 50 correos, y la cola y la DLQ quedan en 0.                              |
| **C. Alarmas**                    | Medir cuánto tardan en llegar las alertas durante la prueba anterior.                                                              | DLQ en 5 min o menos, cola envejecida en 15 min o menos.                           |
| **D. Idempotencia**               | Enviar el mismo evento dos veces, o reproducir 20 eventos ya procesados.                                                           | 1 correo por evento, nunca 2.                                                      |
| **E. Archivo y replay**           | Reproducir en staging una ventana de 30 minutos.                                                                                   | El replay termina en COMPLETED y el consumidor recibe esos eventos sin duplicados. |
| **F. Conciliación**               | Descartar a propósito 10 eventos antes de enviarlos.                                                                               | La alarma pasa a ALARM en el siguiente ciclo de una hora.                          |
| **G. Dueño y procedimiento**      | Una persona que no escribió el procedimiento vacía la DLQ siguiéndolo.                                                             | Lo logra sin ayuda.                                                                |

Se reproduce el incidente original en staging: se apaga el servicio de correo 30 minutos, se siguen publicando eventos y se vuelve a encender. El incidente queda resuelto si se cumplen las cuatro condiciones:

1. **Cero pérdidas:** los correos enviados son exactamente los solicitados.
2. **Cero duplicados:** ningún candidato recibe dos veces el mismo correo.

3. **Detección rápida:** la alerta llega antes de 15 minutos, no seis horas después ni por el reclamo de un candidato.
4. **Recuperación sin intervención:** al volver el servicio, los correos salen solos.

### Deliberadamente fuera del plan

- **Migrar a otro bus o broker** (Kafka,sns , etc.): el bus actual sirve con cola y DLQ.
- **Un segundo proveedor de correo con failover automático:** reduce la probabilidad de caída, pero el problema fue la pérdida, no la caída. Con la cola, una caída solo retrasa.
- **Métricas de entregabilidad** (rebotes, spam, aperturas) y rediseño de plantillas: otro problema.

## Incidente 3 · Respaldo de Base de Datos

**Incidente 3 · El respaldo.** La base de datos respalda todos los días a las 03:00 con un contenedor auxiliar. El archivo queda en un directorio del **mismo disco** donde vive la base. Nadie ha intentado nunca restaurarlo, y si el respaldo falla no avisa a nadie.

Di cuántos problemas distintos hay ahí —son varios, no uno— y ordénalos por gravedad.

**La parte que más pesa · Prioriza.** Tienes dos semanas y estás tú solo. Ordena todo lo anterior más lo que agregues, y **justifica el orden**: qué atacas primero, qué dejas para después y qué decides no hacer. Un plan que dice «todo es prioritario» no responde la pregunta.

### Contexto

Hoy **no hay un respaldo; hay una copia en el mismo disco**. Si el disco falla, si alguien borra el volumen o la instancia, o si un error o un ataque destruye el contenido, se pierden a la vez la base y su "respaldo". Además, nadie ha comprobado que el archivo sirva, y si dejara de generarse no se enteraría nadie.

### Problemas distintos y orden de gravedad

Hay **8 problemas distintos**. Cada uno tiene su propio arreglo, aunque se solapan en el mismo trabajo.

| **Orden** | **Problema**                                            | **Por qué es grave**                                                                                                                                                   | **Gravedad**       |
|-----------|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| 1         | **La copia está en el mismo disco que la base**         | Un solo fallo (disco, volumen, instancia, ransomware, rm equivocado, etc ) destruye datos y copia a la vez. Pérdida total e irreversible.                              | Crítica            |
| 2         | **Nunca se ha restaurado**                              | No se sabe si el archivo es válido ni completo, ni cuánto se tarda en recuperar (RTO). Un respaldo no probado es solo una esperanza.                                   | Crítica            |
| 3         | **El fallo es silencioso**                              | Si el trabajo falla o deja de ejecutarse, nadie lo sabe. El respaldo puede llevar semanas sin generarse y todos los demás controles se degradan sin aviso.             | Alta               |
| 4         | **Sin retención ni control de espacio**                 | Cada archivo consume el disco de la base. Si se llena, la base deja de escribir: el respaldo puede provocar una caída (un incidente nuevo).                            | Alta               |
| 5         | **Método de respaldo sin verificar**                    | Si copia ficheros de datos de una base en marcha (en lugar de un volcado consistente), el archivo puede salir corrupto o inconsistente. Es condicional: *a verificar*. | Alta (condicional) |
| 6         | **RPO de hasta 24 h y sin recuperación a un instante**  | Se pierde hasta un día de datos. Puede ser aceptable, pero ahora no es una decisión consciente.                                                                        | Media              |
| 7         | **Sin cifrado ni control de acceso**                    | La copia está en claro junto a los datos; cualquiera con acceso al servidor la lee.                                                                                    | Media              |
| 8         | **Sin dueño, RTO/RPO ni procedimiento de restauración** | Aunque todo funcionara, durante una emergencia nadie sabría qué hacer ni en cuánto tiempo.                                                                             | Media              |

### Por qué este orden

- **1 antes que 2:** sin una copia fuera del disco no hay nada que proteger; la copia fuera del disco es lo que más reduce la pérdida irreversible.
- **2 inmediatamente después:** copiar fuera del disco un archivo corrupto da falsa seguridad. Esta prueba puede revelar el problema 5 y cambiar el resto del trabajo.

- **3 antes que 4:** mientras el fallo sea silencioso, cualquier arreglo puede romperse otra vez sin que nadie lo vea. Es el mismo patrón de los incidentes 1 y 2.
- **4 sube sobre 5–8** porque es el único que puede causar una caída *por sí mismo*.

- **6, 7 y 8** requieren decisiones de negocio o son de endurecimiento, no destruyen datos hoy.

### Arreglos, implementación y verificación

#### Paso 0 · Diagnóstico

Antes de tocar nada, confirmar el estado real. Resultados a anotar en el informe.

#### Protección inmediata con snapshots de EBS (P0)

**Implementación:** snapshot manual ahora y política automática diaria. No sustituye al respaldo lógico (es consistente a nivel de fallo, no de transacciones), pero sobrevive a la pérdida del volumen.

#### Copia del respaldo fuera del disco, cifrada (P0)

**Implementación:** bucket S3 con versionado, cifrado y acceso público bloqueado. El rol de la instancia solo puede **escribir**, no borrar, para que un atacante o un error en el servidor no pueda eliminar los respaldos.

#### Prueba de restauración completa y cronometrada (P0)

**Implementación:** restaurar en un contenedor de prueba (staging), **nunca sobre producción**, con la misma versión mayor de PostgreSQL. Seria importante entender el porque se realiza la copia en un contenedor, las bases de datos no están aptas para contenedores, la base de datos esta fuera del contendor desacoplada.

En este último incidente, siento que me falta más información y/o levantamiento de requerimientos para tratar este incidente, en particular todos los casos los oriente la resolución hacia la Nube de AWS, sien embargo este ultimo me quedo la inquietud si lo enfoco hacia cloud de AWS o hacia un entorno onpremise.

Porque si le doy foco hacia la nube, Puedo intuir que quizás la base de datos está en la nube de AWS es un base de datos Muti-AZ, en una única región en entorno productivo se están realizando copias de seguridad de la base de datos en la misma región, y no se han comprobado la restauración de cada snapshot de base de datos, de esta manera allí hay diferentes problemas

- Caída de región de AWS, perdida completa de la base de datos que se está ejecutando como su propio backup que sería lo más importante -Prioritario. No habría una definición de una arquitectura de DRP, lo cual ocasionaría perdida de continuidad del Negocio y definiciones de RPO, RTO, Con base a esta definición y requerimientos (RTO,RPO)se podría usar un Arquitectura DRP quizás Activo- activo – Activo -pasivo, mediante copias de seguridad con S3, AWS Backup , replicación entre regiones, automatización de lanzamiento (Lambda) de bases de datos a partir del snapshot más reciente.
- En caso de que falle una zona de disponibilidad, como la base de datos es multi-AZ no se tendría inconveniente por lo que es Una base administrada de AWS y si se cae una zona de disponibilidad la base de datos toma la otra zona de disponibilidad

## 4. Lo que no vas a hacer

De los tres incidentes, elige el que decidirías NO atender ahora y defiéndelo ante quien te lo pida igual. Priorizar es elegir qué se queda esperando, y esa conversación es la mitad del trabajo.

Elegí el **Incidente 2 (correos)** como el que no atiendo ahora, y lo dejé defendido en la nueva sección 5 de INFORME.md.

### Por qué ese y no los otros

- **Incidente 1 (contenedor):** falla ahora y el arreglo cuesta 2 horas. No se puede dejar esperando.
- **Incidente 3 (respaldo):** el peor caso es perder toda la base sin vuelta atrás, y cada día sin copia probada es exposición.
- **Incidente 2 (correos):** el daño ya ocurrió y es finito, y los correos se pueden reconstruir desde los publicadores mientras existan sus logs.

### Cómo sustento que los correos esperen

**Argumento 1: el daño ya ocurrió y tiene un tamaño limitado.** Se perdieron los correos de seis horas. Es un número finito. En cambio, si se pierde la base de datos, se pierde todo, y eso no tiene límite. Entre un daño limitado que ya pasó y un daño total que puede pasar, protejo primero contra el total.

**Argumento 2: esperar no me quita la posibilidad de arreglarlo.** Los correos perdidos se pueden reconstruir mientras existan los registros de los servicios que los pidieron.

**Argumento 3: la solución grande no recupera lo que ya se perdió.** La cola que propongo protege los correos **futuros**. Los de esas seis horas se recuperan con otra tarea distinta (reconstruirlos), y esa decisión depende de cuántos fueron.

| **Lo que NO hago en estas dos semanas** | **Lo que SÍ hago (3 horas)**                                                              |
|-----------------------------------------|-------------------------------------------------------------------------------------------|
| Construir la cola completa              | Contar cuántos correos se perdieron                                                       |
| Evitar duplicados (idempotencia)        | Guardar la evidencia para poder reenviarlos                                               |
| Comparar correos pedidos vs. enviados   | Poner una red de seguridad básica (reintentos y una cola de errores en el destino actual) |
| Reenviar todos los correos perdidos     | Poner una alarma si algo falla                                                            |

### Cómo lo defiendo ante quien insiste

Imagina que tu jefe dice: *"Los candidatos se quejan, atiéndelo ya."*

"Entiendo que es lo que más se ve y que los candidatos importan. Esta semana dedico 3 horas: cuento cuántos correos se perdieron, guardo la evidencia y pongo una red de seguridad. La solución completa la dejo para la semana 3, porque ahora mismo hay un riesgo mayor: si se pierde la base de datos, no hay forma de recuperarla. **Si me pides atender los correos ahora, dime qué quito: ¿la copia fuera del disco o la prueba de restauración?**"

### Cuando cambiaría de opinión

**Si pasa alguna de estas cosas, sí atiendo los correos antes:**

- Algún correo perdido tenía una **fecha límite o consecuencia legal** (por ejemplo, una invitación a entrevista).
- Son **demasiados afectados** para atenderlos uno por uno.
- El correo **vuelve a caer**.
