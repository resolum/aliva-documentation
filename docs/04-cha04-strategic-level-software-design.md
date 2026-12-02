# Capítulo 4: Strategic-Level Software Design

## 4.1. Strategic-Level Attribute-Driven Design (ADD)

### 4.1.1. Design Purpose

El propósito de este diseño es establecer una arquitectura que integre dos componentes complementarios. El primero, basado en IoT y Edge Computing, permite a la persona con discapacidad motora realizar de forma autónoma acciones cotidianas del hogar, tales como abrir puertas y ventanas o encender luces, mediante comandos de voz interpretados localmente por un modelo de aprendizaje automático, garantizando respuesta inmediata incluso sin conexión a Internet. El segundo componente sincroniza esta información en la nube y gestiona el cuidado de la persona asistida (horarios, medicamentos y tareas), habilitando que el cuidador reciba alertas, supervise remotamente el estado del hogar y coordine la atención. La arquitectura debe conectar ambos componentes mediante un flujo de eventos: las acciones y solicitudes generadas en el borde alimentan la capa de supervisión y comunicación en la nube, sin que la autonomía inmediata dependa de esa sincronización.

Como parte de este diseño, se plantea incorporar n8n, una plataforma de automatización de flujos de trabajo de código abierto que permite orquestar procesos mediante nodos visuales conectados a disparadores (webhooks, eventos o tareas programadas) y a servicios externos. En Alivia, n8n se implementaría como una capa de orquestación ubicada en la nube y conectada al backend, encargada de automatizar los procesos repetitivos y basados en tiempo que no forman parte de la lógica central del dominio, tales como el ciclo de escalamiento de alertas críticas (reenvío cada dos minutos hasta tres intentos y paso a pendiente crítica), la generación de recordatorios de medicamentos y asignaciones de cuidado, el envío de correos de confirmación y la notificación de incidencias de dispositivos. De esta forma, el backend publica los eventos relevantes y n8n coordina las integraciones con Firebase Cloud Messaging, SendGrid y otros servicios, lo que reduce el código de integración, facilita modificar los flujos sin redesplegar la API y mejora la trazabilidad de cada ejecución.

Desde la perspectiva de las arquitecturas emergentes, la solución adopta un enfoque híbrido que combina varios estilos complementarios. La arquitectura Edge-Fog-Cloud distribuye las responsabilidades en tres niveles: los dispositivos IoT en el borde capturan la voz y ejecutan las acciones físicas; la capa Fog, ubicada en el propio hogar, procesa localmente los comandos mediante el modelo de reconocimiento de voz y garantiza la autonomía de la persona asistida aun sin Internet; y la nube concentra la supervisión remota, la gestión del cuidado y la información histórica. Sobre esta distribución, la Arquitectura Orientada a Eventos (Event-Driven Architecture) desacopla los componentes, ya que las acciones, fallas y solicitudes de auxilio se publican como eventos a través de un message broker local y se sincronizan con la nube cuando existe conexión, siguiendo un enfoque offline-first que conserva los eventos pendientes sin duplicarlos. En la nube, el monolito modular organiza el backend en módulos alineados con los bounded contexts del dominio, lo que mantiene una baja complejidad operativa y permite evolucionar posteriormente hacia microservicios, mientras que la persistencia políglota separa los datos transaccionales de la telemetría de los dispositivos.

Así, Alivia combina Edge Computing, Internet de las Cosas e Inteligencia Artificial para que la persona con discapacidad motora severa deje de depender de un tercero en las acciones cotidianas de su hogar. Los dispositivos IoT hacen posible el contacto con el entorno: un micrófono con ESP32 escucha la voz de la persona y los actuadores físicos abren o cierran puertas y ventanas y encienden o apagan luces, de modo que una orden hablada reemplaza el gesto que la persona no puede hacer. La Inteligencia Artificial interpreta esa orden: un modelo ligero detecta la palabra de activación, transcribe el comando y lo compara con un vocabulario reducido de intenciones. Si la confianza es menor al 75 %, el sistema descarta la acción y pide repetir el comando, así que no ejecuta nada ambiguo sobre el entorno físico de una persona vulnerable. El Edge Computing garantiza que todo esto funcione dentro del hogar: la transcripción y la decisión se ejecutan en un nodo local, con un broker MQTT y comunicación alternativa por Bluetooth Low Energy cuando falla el Wi-Fi, y la respuesta llega en menos de 1,5 segundos aunque no haya Internet. Esto responde al hecho de que la mayoría del segmento no usa Internet y a la meta de que el 99 % de los usuarios sin red o con caídas siga completando sus actividades. Mientras tanto, los eventos locales se guardan y se sincronizan con la nube cuando hay conexión, lo que permite al cuidador recibir alertas, supervisar el hogar a distancia y configurar el sistema sin estar presente. Con ello Alivia apunta a las metas del proyecto: que la persona realice por sí misma al menos el 70 % de sus actividades básicas, que las intervenciones rutinarias del cuidador bajen 65 % y que el tiempo por actividad se reduzca 60 %.

| Tecnología              | Qué hace en Alivia                                                                                                                                                                                                              | Parte de la problemática que resuelve                                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IoT                     | Micrófono con ESP32 que captura la voz; actuadores de puerta, ventana y luz (firmware en C++, comunicación por MQTT); sensores y estado de dispositivos visibles para el cuidador                                               | La persona no puede accionar físicamente su entorno; el cuidador no sabe qué ocurre en el hogar sin estar presente                                              |
| Inteligencia Artificial | Detección de palabra de activación (TFLite Micro), transcripción local (motor tipo Vosk) y mapeo de intención con umbral de confianza del 75 %                                                                                  | La persona necesita dar órdenes sin usar las manos, y el sistema no debe actuar por error sobre puertas o luces                                                 |
| Edge Computing          | Arquitectura Edge-Fog-Cloud: procesamiento en un nodo local, broker MQTT local, failover Wi-Fi a BLE (alcance de 8 a 10 m), servicio Python y Flask con respuesta menor a 1,5 s, almacenamiento local y sincronización diferida | La dependencia de Internet, la latencia y la privacidad del audio dentro del hogar 1                                                                            |
| n8n                     | Orquestador que apoya al API en la nube a ejecutar procesos repetitivos como las notificaciones y alertas asociadas a medicamentos y la red de cuidado                                                                          | La dependencia de que el API haga todo y que permite integrar servicios que brinden apoyo a la solución sin necesidad de modificar la lógica de negocio del API |

### 4.1.2. Attribute-Driven Design Inputs

Esta sección presenta las funcionalidades principales y los escenarios de calidad que orientan las decisiones arquitectónicas de Alivia.

#### 4.1.2.1. Primary Functionality (Primary User Stories)

Se seleccionaron las épicas e historias de usuario que representan las funcionalidades esenciales de Alivia y que generan mayor impacto en su arquitectura. Estas se relacionan principalmente con el control por voz, la operación sin Internet, la supervisión remota, la gestión de alertas, la coordinación del cuidado y el monitoreo de dispositivos, considerando los atributos prioritarios de confiabilidad, usabilidad, performance, disponibilidad y observabilidad.

| Epic / User Story ID | Título                                                       | Descripción                                                                                                                                                                                                                                                                                                            | Criterios de Aceptación                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Relacionado con (Epic ID) |
| -------------------- | ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| **EP03**             | **Programación y ejecución de servicios técnicos**           | Gestiona la programación y ejecución de evaluaciones, instalaciones, incidencias y mantenimientos, incluyendo la consulta de bloques disponibles, la reserva de horarios, la asignación de técnicos, la disponibilidad de dispositivos, la evaluación de la vivienda, las pruebas y la activación del servicio.        | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | —                         |
| US11                 | Instalar y comprobar el servicio                             | **Como** técnico o instalador,<br>**quiero** instalar, configurar y comprobar los dispositivos incluidos,<br>**para** entregar el servicio funcionando correctamente.                                                                                                                                                  | **Escenario #1: Instalación satisfactoria**<br>Dado que la vivienda fue aprobada y el pago está confirmado,<br>cuando instala y prueba los dispositivos,<br>entonces registra resultados satisfactorios para luz, puerta, ventana y dispositivo de interacción por voz.<br><br>**Escenario #2: Falla durante la instalación**<br>Dado que un dispositivo no supera las pruebas,<br>cuando registra la falla,<br>entonces la instalación permanece pendiente y se coordina la corrección o reemplazo.<br><br>**Escenario #3: Activación con conformidad**<br>Dado que todas las pruebas fueron satisfactorias,<br>cuando el cliente confirma la recepción,<br>entonces se activa la suscripción y las funciones instaladas.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | EP03                      |
| **EP06**             | **Control autónomo y accesible del entorno doméstico**       | Permite que la persona asistida controle luces, puertas y ventanas mediante comandos de voz, reciba confirmaciones comprensibles y mantenga las acciones esenciales ante una interrupción de conexión.                                                                                                                 | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | —                         |
| US18                 | Controlar la iluminación mediante voz                        | **Como** persona con discapacidad motora severa,<br>**quiero** encender y apagar la luz mediante mi voz,<br>**para** controlar la iluminación sin depender de otra persona.                                                                                                                                            | **Escenario #1: Encendido exitoso**<br>Dado que la luz está disponible,<br>cuando solicita encenderla,<br>entonces la luz se enciende y se confirma el resultado de forma audible.<br><br>**Escenario #2: Apagado exitoso**<br>Dado que la luz está encendida,<br>cuando solicita apagarla,<br>entonces la luz se apaga y se confirma el resultado.<br><br>**Escenario #3: Luz sin respuesta**<br>Dado que la luz no responde,<br>cuando intenta controlarla,<br>entonces se informa la falla, no se afectan otros dispositivos y se avisa al cuidador.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | EP06                      |
| US19                 | Controlar la puerta mediante voz                             | **Como** persona con discapacidad motora severa,<br>**quiero** abrir o cerrar la puerta mediante mi voz,<br>**para** ingresar, salir o recibir ayuda con mayor autonomía.                                                                                                                                              | **Escenario #1: Apertura exitosa**<br>Dado que la puerta está disponible,<br>cuando solicita abrirla,<br>entonces la puerta se acciona y se confirma el resultado.<br><br>**Escenario #2: Cierre exitoso**<br>Dado que la puerta puede cerrarse,<br>cuando solicita su cierre,<br>entonces la puerta se acciona y se confirma el resultado.<br><br>**Escenario #3: Puerta atascada**<br>Dado que la puerta presenta un bloqueo,<br>cuando intenta accionarla,<br>entonces se informa la falla, se mantiene la condición segura y se alerta al cuidador.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | EP06                      |
| US20                 | Controlar la ventana mediante voz                            | **Como** persona con discapacidad motora severa,<br>**quiero** abrir o cerrar la ventana mediante mi voz,<br>**para** ventilar o proteger la habitación sin asistencia directa.                                                                                                                                        | **Escenario #1: Apertura exitosa**<br>Dado que la ventana está disponible,<br>cuando solicita abrirla,<br>entonces la ventana se acciona y se confirma el resultado.<br><br>**Escenario #2: Cierre exitoso**<br>Dado que la ventana puede cerrarse,<br>cuando solicita su cierre,<br>entonces la ventana se acciona y se confirma el resultado.<br><br>**Escenario #3: Ventana bloqueada**<br>Dado que presenta resistencia o no informa su estado,<br>cuando intenta accionarla,<br>entonces se detiene la acción, se informa la falla y se alerta al cuidador.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | EP06                      |
| US21                 | Mantener el control esencial sin Internet                    | **Como** persona con discapacidad motora severa,<br>**quiero** continuar controlando los dispositivos esenciales cuando se pierda Internet,<br>**para** no quedar sin autonomía por un problema de conexión.                                                                                                           | **Escenario #1: Control local disponible**<br>Dado que no existe conexión externa,<br>cuando solicita controlar un dispositivo disponible,<br>entonces la acción se procesa localmente y se confirma el resultado.<br><br>**Escenario #2: Conservación de eventos**<br>Dado que se realizan acciones durante la interrupción,<br>cuando todavía no existe conexión,<br>entonces los eventos quedan pendientes sin impedir el control local.<br><br>**Escenario #3: Restablecimiento de conexión**<br>Dado que existen eventos pendientes,<br>cuando se recupera la conexión,<br>entonces se incorporan al historial sin duplicarlos.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | EP06                      |
| **EP07**             | **Supervisión remota, alertas y solicitud de auxilio**       | Permite que el cuidador conozca estados relevantes, reciba alertas escritas y discretas, confirme su atención y sea informado ante solicitudes de auxilio o condiciones críticas.                                                                                                                                      | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | —                         |
| US22                 | Supervisar remotamente a la persona asistida                 | **Como** familiar o cuidador,<br>**quiero** consultar el estado de los dispositivos y los eventos recientes,<br>**para** conocer situaciones relevantes cuando estoy fuera del hogar.                                                                                                                                  | **Escenario #1: Consulta de estado**<br>Dado que está autorizado,<br>cuando consulta a la persona asistida,<br>entonces conoce el último estado disponible de los dispositivos.<br><br>**Escenario #2: Consulta del historial**<br>Dado que existen acciones y alertas,<br>cuando consulta los eventos recientes,<br>entonces conoce qué ocurrió, cuándo y qué dispositivo estuvo involucrado.<br><br>**Escenario #3: Información desactualizada**<br>Dado que la vivienda perdió la conexión,<br>cuando consulta el estado,<br>entonces se informa la última actualización y que pueden existir eventos pendientes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | EP07                      |
| US23                 | Recibir alertas escritas de rápida lectura                   | **Como** familiar o cuidador,<br>**quiero** recibir alertas escritas que identifiquen la necesidad y su prioridad,<br>**para** comprender rápidamente lo ocurrido incluso cuando no puedo escuchar audio.                                                                                                              | **Escenario #1: Alerta completa**<br>Dado que se detecta una situación que requiere atención,<br>cuando se genera la alerta,<br>entonces recibe la persona relacionada, necesidad, prioridad y momento.<br><br>**Escenario #2: Alerta crítica**<br>Dado que la situación es crítica,<br>cuando se genera la alerta,<br>entonces se diferencia su prioridad y se solicita confirmación.<br><br>**Escenario #3: Entrega pendiente**<br>Dado que el cuidador no tiene conexión,<br>cuando se intenta entregar la alerta,<br>entonces permanece pendiente y se entrega cuando vuelve a estar disponible.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | EP07                      |
| US24                 | Confirmar y atender alertas críticas                         | **Como** familiar o cuidador,<br>**quiero** confirmar, atender y resolver las alertas críticas,<br>**para** detener sus repeticiones y dejar constancia del seguimiento realizado.                                                                                                                                     | **Escenario #1: Confirmación oportuna**<br>Dado que el cuidador recibió una alerta crítica,<br>cuando confirma su recepción,<br>entonces se detienen las repeticiones y se registra quién la confirmó y cuándo.<br><br>**Escenario #2: Repetición sin confirmación**<br>Dado que la alerta continúa sin confirmación,<br>cuando transcurren dos minutos desde el último aviso,<br>entonces se genera otro intento hasta alcanzar un máximo de tres avisos.<br><br>**Escenario #3: Pendiente crítica**<br>Dado que concluyeron los tres avisos sin confirmación,<br>cuando transcurren seis minutos desde el primer aviso,<br>entonces la alerta queda como pendiente crítica y se registra en el historial.<br><br>**Escenario #4: Atención iniciada**<br>Dado que una alerta fue confirmada,<br>cuando el cuidador indica que comienza a atenderla,<br>entonces la alerta cambia a EN_ATENCIÓN y se registra el responsable y la hora de inicio.<br><br>**Escenario #5: Alerta resuelta**<br>Dado que la alerta se encuentra en atención,<br>cuando el cuidador registra el resultado de la intervención,<br>entonces la alerta cambia a RESUELTA y conserva el responsable, momento y resultado.<br><br>**Escenario #6: Confirmación sin resolución**<br>Dado que la alerta fue confirmada, pero todavía no fue atendida,<br>cuando el cuidador consulta su estado,<br>entonces permanece identificada como confirmada o en atención y no como resuelta.                                                                                | EP07                      |
| US25                 | Solicitar auxilio mediante voz                               | **Como** persona con discapacidad motora severa,<br>**quiero** solicitar ayuda mediante una expresión de voz,<br>**para** avisar rápidamente al cuidador cuando necesite asistencia.                                                                                                                                   | **Escenario #1: Solicitud reconocida**<br>Dado que el dispositivo de interacción por voz está disponible,<br>cuando pronuncia una expresión de auxilio reconocida,<br>entonces se genera una alerta crítica y se confirma el envío.<br><br>**Escenario #2: Cuidador confirma**<br>Dado que el cuidador recibió la alerta,<br>cuando confirma su recepción,<br>entonces la solicitud queda reconocida y la persona recibe una confirmación.<br><br>**Escenario #3: Solicitud sin confirmación**<br>Dado que ningún cuidador confirma la alerta,<br>cuando concluye el ciclo de avisos,<br>entonces permanece pendiente crítica sin garantizar ayuda presencial.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | EP07                      |
| **EP08**             | **Coordinación y continuidad del cuidado**                   | Permite organizar turnos, disponibilidad, transferencia de responsabilidad y rutinas relacionadas con alimentación, higiene y movilización. También permite coordinar la administración de medicamentos mediante horarios, recordatorios, asignación del cuidador responsable y confirmación de la atención realizada. | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | —                         |
| US26                 | Organizar turnos y disponibilidad                            | **Como** familiar o cuidador,<br>**quiero** registrar turnos y periodos de disponibilidad,<br>**para** saber quién tiene la responsabilidad principal en cada momento.                                                                                                                                                 | **Escenario #1: Turno registrado**<br>Dado que existe una red de cuidado,<br>cuando asigna un cuidador a un periodo,<br>entonces queda identificado como responsable del turno.<br><br>**Escenario #2: Consulta de disponibilidad**<br>Dado que existen turnos programados,<br>cuando consulta un periodo,<br>entonces conoce quién está disponible y quién está a cargo.<br><br>**Escenario #3: Superposición de turnos**<br>Dado que un cuidador ya tiene una responsabilidad coincidente,<br>cuando intenta asignar otro turno incompatible,<br>entonces se informa la coincidencia antes de confirmar.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | EP08                      |
| US28                 | Coordinar asignaciones de cuidado                            | **Como** familiar o cuidador,<br>**quiero** programar y registrar asignaciones de alimentación, higiene y movilización,<br>**para** reducir omisiones y coordinar las actividades cotidianas.                                                                                                                          | **Escenario #1: Asignación programada**<br>Dado que existe una persona asistida,<br>cuando registra una asignación y su horario,<br>entonces la asignación queda disponible para los responsables.<br><br>**Escenario #2: Asignación completada**<br>Dado que existe una asignación pendiente,<br>cuando registra su atención,<br>entonces quedan identificados la asignación, el responsable y el momento de realización.<br><br>**Escenario #3: Asignación vencida**<br>Dado que la asignación no fue confirmada,<br>cuando vence su horario,<br>entonces permanece identificada como pendiente.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | EP08                      |
| US29                 | Programar la administración de medicamentos                  | **Como** familiar o cuidador autorizado,<br>**quiero** registrar la programación y el responsable de los medicamentos previamente indicados,<br>**para** coordinar su administración sin modificar la indicación establecida.                                                                                          | **Escenario #1: Medicamento programado**<br>Dado que existe una indicación previamente establecida,<br>cuando registra el medicamento, horario, frecuencia, vigencia y responsable,<br>entonces se crea la programación correspondiente.<br><br>**Escenario #2: Información incompleta**<br>Dado que falta el medicamento, horario, frecuencia o persona asistida,<br>cuando intenta registrar la programación,<br>entonces se identifican los datos pendientes y no se completa el registro.<br><br>**Escenario #3: Responsable asignado**<br>Dado que existe una programación válida,<br>cuando se asigna un cuidador autorizado,<br>entonces queda registrado como responsable de las administraciones correspondientes.<br><br>**Escenario #4: Programación actualizada**<br>Dado que existe una nueva indicación válida,<br>cuando un usuario autorizado actualiza la programación,<br>entonces el cambio se aplica desde el momento definido y se conserva el historial anterior.<br><br>**Escenario #5: Programación suspendida**<br>Dado que la indicación fue suspendida por una fuente autorizada,<br>cuando se registra la suspensión,<br>entonces no se generan nuevas administraciones ni recordatorios desde la fecha establecida.<br><br>**Escenario #6: Modificación no autorizada**<br>Dado que el usuario no posee autorización o no existe una indicación que sustente el cambio,<br>cuando intenta modificar dosis, frecuencia u horario,<br>entonces la operación se rechaza y la programación vigente no se altera. | EP08                      |
| **EP09**             | **Supervisión, incidencias y mantenimiento de dispositivos** | Permite conocer la conexión, batería y funcionamiento de los dispositivos, registrar incidencias, adjuntar evidencias, consultar horarios técnicos disponibles y coordinar visitas de diagnóstico, mantenimiento, garantía o reemplazo.                                                                                | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | —                         |
| US30                 | Consultar el estado de los dispositivos                      | **Como** familiar o cuidador,<br>**quiero** conocer la conexión, batería y funcionamiento de los dispositivos,<br>**para** anticipar fallas que puedan afectar a la persona asistida.                                                                                                                                  | **Escenario #1: Dispositivos operativos**<br>Dado que los equipos informan su estado,<br>cuando consulta la instalación,<br>entonces conoce cuáles están disponibles y funcionando.<br><br>**Escenario #2: Batería baja**<br>Dado que un dispositivo alcanza el nivel preventivo,<br>cuando se actualiza su estado,<br>entonces se genera una alerta que identifica el equipo.<br><br>**Escenario #3: Dispositivo desconectado**<br>Dado que un equipo deja de responder,<br>cuando se detecta la pérdida de conexión,<br>entonces se informa el último estado y se registra la anomalía.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | EP09                      |
| US32                 | Gestionar mantenimiento y reemplazo                          | **Como** personal de soporte,<br>**quiero** registrar el diagnóstico, mantenimiento o reemplazo de un dispositivo,<br>**para** recuperar el servicio y conservar su trazabilidad.                                                                                                                                      | **Escenario #1: Mantenimiento completado**<br>Dado que un dispositivo puede repararse,<br>cuando se completa y comprueba el mantenimiento,<br>entonces se registra el resultado y vuelve a estar disponible.<br><br>**Escenario #2: Reemplazo por garantía**<br>Dado que el equipo cumple las condiciones de garantía,<br>cuando se aprueba el reemplazo,<br>entonces se registra el retiro y se asigna el nuevo equipo.<br><br>**Escenario #3: Garantía no aplicable**<br>Dado que la falla no cumple las condiciones,<br>cuando se evalúa la solicitud,<br>entonces se registra la justificación y se informa la alternativa.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | EP09                      |
| **EP10**             | **Administración de planes y suscripciones del hogar**       | Permite al personal autorizado gestionar planes, precios, condiciones comerciales y el ciclo de vida de las suscripciones asociadas con las cuentas del hogar.                                                                                                                                                         | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | —                         |
| US35                 | Consultar la trazabilidad de las operaciones técnicas        | **Como** administrador del negocio,<br>**quiero** consultar el historial de evaluaciones, instalaciones, incidencias, asignaciones y dispositivos,<br>**para** reconstruir la operación técnica de cada hogar.                                                                                                         | **Escenario #1: Consulta por periodo**<br>Dado que existen operaciones registradas,<br>cuando consulta un periodo,<br>entonces conoce qué acciones se realizaron, quién las ejecutó y cuándo.<br><br>**Escenario #2: Consulta por hogar u orden**<br>Dado que existe un hogar, una orden o un dispositivo,<br>cuando consulta su historial,<br>entonces obtiene los eventos relacionados en orden cronológico.<br><br>**Escenario #3: Cambio de asignación**<br>Dado que una orden fue reasignada o reprogramada,<br>cuando consulta su trazabilidad,<br>entonces visualiza el responsable anterior, el nuevo responsable, los horarios y el motivo del cambio.<br><br>**Escenario #4: Consulta sin resultados**<br>Dado que no existen operaciones para los criterios seleccionados,<br>cuando realiza la consulta,<br>entonces se informa que no se encontraron registros sin alterar la información.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | EP03                      |

#### 4.1.2.2. Quality Attribute Scenarios

Los escenarios de atributos de calidad son descripciones que se enfocan en el detalle y medición de cómo debería ser el comportamiento del sistema frente a los posibles estímulos que pueda recibir en un entorno dado. Para ello, se eligen los atributos de calidad primero y, luego, se asocian escenarios para verificar el comportamiento del sistema asociado al atributo elegido. De esta forma, se facilita la elección de tácticas para cumplir con estos escenarios. A continuación, se muestra la tabla con los escenarios descritos para Alivia:

<table>
    <tr>
        <th> Atributo </th>
        <th> Fuente </th>
        <th> Estímulo </th>
        <th> Artefacto </th>
        <th> Entorno </th>
        <th> Respuesta </th>
        <th> Medida </th>
    </tr>
    <tr>
        <td> Availability </td>
        <td> Dispositivo IoT </td>
        <td> Pérdida o degradación de la conexión wifi local </td>
        <td> Módulo de control y comunicación </td>
        <td> Operación normal con red wifi inestable </td>
        <td> Detectar la falla y restablecer la comunicación con el dispositivo IoT </td>
        <td> Tiempo de failover ≤ 2.5 s & 100% de acciones esenciales y soportadas localmente ejecutadas de forma offline </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando se produzca una pérdida o degradación de la conexión wifi local con el dispositivo IoT durante una operación normal, el módulo principal deberá detectar la falla y restablecer la comunicación con el dispositivo en un tiempo máximo de 2,5 segundos, permitiendo ejecutar el 100% de las acciones esenciales y soportadas localmente de forma offline. </td>
    </tr>
    <tr>
        <td> Availability </td>
        <td> Dispositivo móvil del usuario </td>
        <td> Pérdida temporal de conexión con el servicio en la nube </td>
        <td> Módulo de sincronización </td>
        <td> Operación normal </td>
        <td> Detectar la pérdida, restablecer la comunicación y sincronizar los cambios locales pendientes </td>
        <td> Reconexión completa en ≤ 5 s; 0% de pérdida de datos </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando el dispositivo móvil del usuario pierda temporalmente la conexión con el servicio en la nube durante una operación normal, el módulo de sincronización deberá detectar la pérdida, restablecer la comunicación con el servicio e iniciar la sincronización de los cambios pendientes en un tiempo máximo de 5 segundos, sin pérdida de datos. </td>
    </tr>
    <tr>
        <td> Availability </td>
        <td> Servicio externo integrado </td>
        <td> Detección de indisponibilidad </td>
        <td> Interfaz de integraciones </td>
        <td> Operación normal </td>
        <td> Detectar la falla a tiempo sin afectar al sistema </td>
        <td> 100% de las acciones esenciales que no dependen del servicio afectado se siguen ejecutando </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando alguno de los servicios externos integrados al sistema deje de estar disponible durante una operación normal, el módulo de integración deberá detectar la falla y permitir que el sistema continúe ejecutando el 100% de las acciones esenciales que no dependan directamente del servicio afectado. </td>
    </tr>
    <tr>
        <td> Security </td>
        <td> Usuario visitante </td>
        <td> Crear una cuenta nueva </td>
        <td> IAM </td>
        <td> Operación normal </td>
        <td> Aplicar derivación de clave a la contraseña antes de almacenarla </td>
        <td> 100% de contraseñas almacenadas mediante el mecanismo establecido </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando un usuario visitante cree una nueva cuenta en la plataforma durante una operación normal, el módulo de IAM deberá almacenar la contraseña mediante una función de derivación de claves resistente a ataques de fuerza bruta, utilizando los parámetros establecidos por la política de seguridad de la plataforma y sin almacenar la contraseña en texto plano. </td>
    </tr>
    <tr>
        <td> Security </td>
        <td> Cuidador de persona con discapacidad motora </td>
        <td> Iniciar sesión con sus credenciales correctas </td>
        <td> IAM </td>
        <td> Operación normal </td>
        <td> Autenticar y emitir un token de acceso asociado al rol </td>
        <td> Token con vigencia ≤ 30 minutos </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando un cuidador de una persona con discapacidad motora inicie sesión con credenciales válidas durante una operación normal, el módulo de IAM deberá autenticar al usuario y emitir un token de acceso temporal asociado a su rol, que permita acceder únicamente a los recursos autorizados y tenga una vigencia máxima de 30 minutos. </td>
    </tr>
    <tr>
        <td> Security </td>
        <td> Cuidador de persona con discapacidad motora </td>
        <td> Realizar acción en la plataforma </td>
        <td> IAM </td>
        <td> Operación normal </td>
        <td> Validar token de acceso antes de autorizar la acción </td>
        <td> Rechazo del 100% de acciones no autorizadas </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando un cuidador de una persona con discapacidad motora realice una acción en la plataforma durante una operación normal, el módulo de IAM deberá validar la vigencia y los permisos asociados al token de acceso antes de autorizar la acción, garantizando que el 100% de las acciones no autorizadas sean rechazadas. </td>
    </tr>
    <tr>
        <td> Performance </td>
        <td> Dispositivo móvil del usuario </td>
        <td> Recuperación de la conectividad con el servicio </td>
        <td> Módulo de sincronización </td>
        <td> Operación normal </td>
        <td> Procesar y enviar los cambios locales pendientes </td>
        <td> Sincronización completada de un lote de hasta 20 eventos pendientes de tamaño 100 KB ≤ 1.0s </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando el dispositivo móvil del usuario recupere la conectividad con el servicio en la nube durante una operación normal, el módulo de sincronización deberá procesar y enviar los cambios locales pendientes al servicio de hasta 20 eventos con un tamaño total de 100 KB, completando la sincronización en un tiempo máximo de 1 segundo. </td>
    </tr>
    <tr>
        <td> Performance </td>
        <td> Persona con discapacidad motora </td>
        <td> Solicitar ejecución de acción física </td>
        <td> Módulo de control y comunicación </td>
        <td> Operación normal </td>
        <td> Procesar el comando y delegarlo al dispositivo correspondiente </td>
        <td> Latencia de ejecución ≤ 1.5 s </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando una persona con discapacidad motora solicite la ejecución de una acción física durante una operación normal, el módulo de control y comunicación deberá procesar el comando y delegar su ejecución al dispositivo IoT correspondiente con una latencia máxima de 1,5 segundos. </td>
    </tr>
    <tr>
        <td> Performance </td>
        <td> Sistema </td>
        <td> Detección de escenario de evento crítico </td>
        <td> Módulo de alertas y notificaciones </td>
        <td> Operación normal </td>
        <td> Transmitir la información del evento al servicio externo de notificaciones </td>
        <td> Latencia de API a servicio de notificaciones ≤ 1.0s </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando el sistema detecte un evento crítico durante una operación normal, el módulo de alertas y notificaciones deberá transmitir la alerta al servicio externo de notificaciones con una latencia máxima de punto a punto de 1,0 segundo. </td>
    </tr>
    <tr>
        <td> Performance </td>
        <td> Dispositivo IoT </td>
        <td> Envío de telemetría </td>
        <td> Módulo de persistencia </td>
        <td> Operación normal </td>
        <td> Almacenar los registros asociados sin afectar las operaciones transaccionales y de sincronización </td>
        <td> Tiempo de persistencia ≤ 1.0 s </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando el sistema reciba datos de telemetría provenientes de los dispositivos IoT durante una operación normal, el módulo de persistencia deberá almacenar los registros de telemetría sin afectar las operaciones transaccionales y de sincronización, manteniendo un tiempo de procesamiento de almacenamiento inferior a 1.0 segundo. </td>
    </tr>
    <tr>
        <td> Interoperability </td>
        <td> Servicio externo integrado </td>
        <td> Falla o indisponibilidad en la comunicación </td>
        <td> Interfaz de integraciones </td>
        <td> Operación normal </td>
        <td> Detectar incompatibilidad y gestionar la interacción con el servicio afectado </td>
        <td> 100% de las interfaces de integración operativas se mantienen con formato y protocolos establecidos </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando alguno de los servicios externos integrados al sistema presente una falla de comunicación durante una operación normal, la interfaz de integración deberá identificar la incompatibilidad o error de comunicación y gestionar la interacción con el servicio externo sin afectar el intercambio de información con los demás servicios integrados, logrando que el 100% de las interfaces de integración operativas mantengan el formato y protocolo de comunicación establecido. </td>
    </tr>
    <tr>
        <td> Usability </td>
        <td> Persona con discapacidad motora severa </td>
        <td> Solicitar la ejecución de una acción física </td>
        <td> Módulo de control y comunicación </td>
        <td> Operación normal </td>
        <td> Ejecutar el comando y proporcionar una confirmación por voz de la acción realizada </td>
        <td> Confirmación en el 100% de las ejecuciones de comandos </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando una persona con discapacidad motora severa solicite la ejecución de una acción física durante una operación normal, el módulo de control y comunicación deberá ejecutar el comando y proporcionar una confirmación por voz de la acción realizada en el 100% de las ocasiones. </td>
    </tr>
    <tr>
        <td> Usability </td>
        <td> Persona con discapacidad motora severa </td>
        <td> Solicitar la ejecución de una acción física </td>
        <td> Módulo de control y comunicación </td>
        <td> Operación normal </td>
        <td> Activar la acción asociada a la frase clave </td>
        <td> 100% de las acciones ejecutadas se solicitan mediante comandos de voz </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando una persona con discapacidad motora severa solicite la ejecución de una acción física mediante un comando de voz durante una operación normal, el módulo de control y comunicación deberá permitir activar la acción asociada mediante una frase clave previamente definida, de modo que el 100% de las acciones esenciales puedan ser solicitadas mediante comandos de voz. </td>
    </tr>
    <tr>
        <td> Usability </td>
        <td> Persona con discapacidad motora severa </td>
        <td> Requerir asistencia de un cuidador </td>
        <td> Módulo de control y comunicación </td>
        <td> Operación normal </td>
        <td> Detectar la solicitud, priorizarla y activar el flujo de comunicación </td>
        <td> Procesar el flujo de comunicación el 100% de los escenarios de llamada de asistencia por necesidad </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando una persona con discapacidad motora severa requiera la asistencia de un cuidador durante una operación normal, el módulo de control y comunicación deberá detectar la solicitud de asistencia, priorizarla y activar el flujo de comunicación con el cuidador en el 100% de las ocasiones en que se genere este tipo de solicitud. </td>
    </tr>
    <tr>
        <td> Usability </td>
        <td> Cuidador de una persona con discapacidad motora severa </td>
        <td> Recibir solicitud de asistencia de la persona con discapacidad motora severa </td>
        <td> Aplicación cliente </td>
        <td> Operación normal </td>
        <td> Presentar la información de la solicitud de forma clara, estructurada y de fácil lectura </td>
        <td> Lograr identificar y responder a la solicitud el 100% de las ocasiones </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando un cuidador reciba una solicitud de asistencia proveniente de una persona con discapacidad motora severa durante una operación normal, la aplicación del cuidador deberá presentar la información de la solicitud de forma clara, estructurada y de fácil lectura, indicando la persona que requiere asistencia, el tipo de ayuda solicitada y su nivel de prioridad, permitiendo al cuidador identificar y responder a la solicitud en el 100% de las ocasiones. </td>
    </tr>
    <tr>
        <td> Reliability </td>
        <td> Persona con discapacidad motora severa </td>
        <td> Emitir un comando de voz para solicitar la ejecución de una acción física </td>
        <td> Módulo de control y comunicación (ML) </td>
        <td> Operación normal </td>
        <td> Interpretar el comando y delegar su ejecución </td>
        <td> Precisión del modelo ≥ 85%; umbral mínimo de confianza ≥ 75%; 0% de comandos ejecutados cuando la confianza del resultado no supera el umbral establecido </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando una persona con discapacidad motora severa emita un comando de voz para solicitar la ejecución de una acción física durante una operación normal, el módulo de control y comunicación deberá interpretar el comando y delegar su ejecución cuando la confianza de la predicción sea suficiente, o abstenerse de ejecutarlo cuando no alcance un umbral mínimo de 75% de confianza, alcanzando al menos un 85% de precisión del modelo. </td>
    </tr>
    <tr>
        <td> Observability </td>
        <td> Sistema </td>
        <td> Detección de evento interno </td>
        <td> Sección de estado del sistema </td>
        <td> Operación normal </td>
        <td> Mostrar la información respecto del cambio </td>
        <td> 100% de los eventos internos detectados se muestran con fecha, hora, dispositivo asociado, severidad y resultado </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando el sistema registre un evento interno, como un cambio de conexión, nivel de batería, detección de un comando o ejecución de una acción, durante una operación normal, la sección de estado del sistema de las aplicaciones cliente deberá mostrar la información correspondiente al evento, incluyendo fecha, hora, dispositivo asociado, severidad y resultado, en el 100% de los eventos registrados. </td>
    </tr>
    <tr>
        <td> Observability </td>
        <td> Sistema </td>
        <td> Cambio de estado de los dispositivos de control </td>
        <td> Sección de estado del sistema </td>
        <td> Operación normal </td>
        <td> Mostrar el estado actual de los dispositivos </td>
        <td> 100% de los eventos de cambio de estado deben ser notificados </td>
    </tr>
    <tr>
        <td colspan="7"> Cuando el sistema registre un cambio de estado de un dispositivo de control durante una operación normal, la sección de estado del sistema deberá mostrar su estado actual, indicando si se encuentra operativo o presenta una falla, y registrar el 100% de los cambios de estado detectados, generando una notificación asociada. </td>
    </tr>
</table>

#### 4.1.2.3. Constraints

En esta sección se explica detalladamente las restricciones tecnológicas que limitan el desarrollo del proyecto y, a su vez, el diseño de la arquitectura de software. Para ello, cada restricción está redactada en formato de historia de usuario y cuentan con criterios de aceptación para garantizar que cada una esté estandarizada y el equipo pueda conocer los requisitos tecnológicos asociados.

| Technical Story ID | Título                                                                      | Descripción                                                                                                                                                                                                                                                                                             | Criterios de Aceptación                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Relacionado con Epic (Epic ID) |
| :----------------- | :-------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------- |
| TS-01              | Registro de cuenta y verificación por correo                                | Como Web Developer,<br>quiero consumir los endpoints de registro y verificación de cuenta mediante un código enviado al correo electrónico,<br>para habilitar el acceso desde la aplicación web únicamente después de completar el segundo factor.                                                      | Escenario #1: Registro iniciado con correo nuevo (201 CREATED)<br><br>Dado que se envía POST /api/v1/auth/register con nombre, correo, teléfono, contraseña y aceptación de términos,<br>cuando el backend valida que el correo no está registrado y genera el código,<br>entonces responde 201 CREATED con accountId, correo parcialmente oculto y estado PENDING_VERIFICATION.<br><br>Escenario #2: Verificación de cuenta con código vigente (200 OK)<br><br>Dado que se envía POST /api/v1/auth/verify-email con accountId y un código vigente,<br>cuando el backend verifica que el código es correcto y no fue utilizado,<br>entonces responde 200 OK con el estado ACTIVE.<br><br>Escenario #3: Correo ya registrado en otra cuenta (409 CONFLICT)<br><br>Dado que se envía un correo asociado a otra cuenta,<br>cuando el backend verifica la duplicidad,<br>entonces responde 409 CONFLICT con un error asociado al campo email.<br><br>Escenario #4: Código incorrecto, vencido o reutilizado (400 BAD REQUEST)<br><br>Dado que se proporciona un código incorrecto, vencido o reutilizado,<br>cuando el backend ejecuta la validación,<br>entonces responde 400 BAD REQUEST y mantiene la cuenta sin activar.                                                                                                                                                                                                                                                                                                                                                                                                         | EP05                           |
| TS-03              | Autenticación y emisión de tokens                                           | Como Frontend Developer,<br>quiero consumir los endpoints de autenticación y renovación de sesión,<br>para permitir el acceso seguro desde las aplicaciones web y móvil.                                                                                                                                | Escenario #1: Login con credenciales válidas y emisión de tokens (200 OK)<br><br>Dado que se envía POST /api/v1/auth/login con correo y contraseña válidos,<br>cuando el backend verifica las credenciales y el estado de la cuenta,<br>entonces responde 200 OK con accessToken, refreshToken, vigencia, usuario y permisos.<br><br>Escenario #2: Credenciales incorrectas sin revelar el dato errado (401)<br><br>Dado que se envían credenciales inválidas,<br>cuando el backend no puede autenticar la cuenta,<br>entonces responde 401 UNAUTHORIZED sin revelar cuál credencial fue incorrecta.<br><br>Escenario #3: Login de cuenta pendiente de verificación (403 FORBIDDEN)<br><br>Dado que las credenciales corresponden a una cuenta PENDING_VERIFICATION,<br>cuando el backend valida su estado,<br>entonces responde 403 FORBIDDEN indicando que debe verificarse el correo.<br><br>Escenario #4: Renovación de sesión con token de renovación válido (200 OK)<br><br>Dado que se envía POST /api/v1/auth/refresh con un token de renovación válido,<br>cuando el backend verifica su vigencia,<br>entonces responde 200 OK con nuevos tokens.                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | EP05                           |
| TS-06              | Preautorización de pago y contratación asociada con el hogar                | Como Frontend Developer,<br>quiero consumir los endpoints de preautorización para iniciar y consultar la preautorización de una contratación vinculada con una cuenta de hogar,<br>para gestionar la retención temporal del importe sin activar todavía la suscripción.                                 | Escenario #1: Preautorización iniciada para hogar completo (201 CREATED)<br><br>Dado que se envía POST /api/v1/subscriptions/preauthorizations con Bearer Token, householdId, planId y referencia de pago<br>Cuando el hogar está completo y el backend solicita la retención<br>Entonces responde 201 CREATED con subscriptionId, paymentId y estado PREAUTHORIZED.<br><br>Escenario #2: Hogar sin datos obligatorios ni ubicación válida (422)<br><br>Dado que el hogar no posee la información obligatoria o una ubicación válida<br>Cuando se intenta iniciar la preautorización<br>Entonces responde 422 UNPROCESSABLE ENTITY sin solicitar la retención.<br><br>Escenario #3: Retención rechazada por el proveedor de pagos (422)<br><br>Dado que el proveedor de pagos rechaza la retención<br>Cuando el backend procesa la respuesta<br>Entonces responde 422 UNPROCESSABLE ENTITY con estado PAYMENT_REJECTED.<br><br>Escenario #4: Plan inexistente o inactivo (404 o 409)<br><br>Dado que el planId no existe o está inactivo<br>Cuando el backend valida la solicitud<br>Entonces responde 404 NOT FOUND o 409 CONFLICT sin solicitar el pago.<br><br>Escenario #5: Preautorización duplicada para el mismo hogar (409 CONFLICT)<br><br>Dado que existe una contratación vigente para el mismo hogar y proceso<br>Cuando se intenta crear otra preautorización<br>Entonces responde 409 CONFLICT.                                                                                                                                                                                                                    | EP02                           |
| TS-07              | Captura o liberación del importe                                            | Como Web Developer,<br>quiero consumir los endpoints de captura y liberación del importe para consultar el resultado económico posterior a la evaluación técnica,<br>para informar desde la aplicación web si el importe fue capturado, ajustado o liberado.                                            | Escenario #1: Dictamen compatible con captura del importe (200 OK)<br><br>Dado que se registra un dictamen compatible mediante POST /api/v1/installations/{installationId}/technical-verdict,<br>cuando el backend solicita la captura del importe,<br>entonces responde 200 OK con estados PAYMENT_CAPTURED e INSTALLATION_PENDING.<br><br>Escenario #2: Incompatibilidad definitiva con liberación de la preautorización<br><br>Dado que el dictamen indica incompatibilidad definitiva,<br>cuando el backend cancela la autorización,<br>entonces responde 200 OK con estado PREAUTHORIZATION_RELEASED.<br><br>Escenario #3: Adaptación parcial con ajuste de plan e importe (200 OK)<br><br>Dado que el dictamen excluye dispositivos inviables,<br>cuando el backend ajusta el plan y el importe,<br>entonces responde 200 OK con las nuevas condiciones.<br><br>Escenario #4: Proveedor de pagos sin respuesta (503 SERVICE UNAVAILABLE)<br><br>Dado que el proveedor no responde,<br>cuando el backend no puede confirmar la operación,<br>entonces responde 503 SERVICE UNAVAILABLE y mantiene el pago como PAYMENT_PROCESSING.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | EP03                           |
| TS-09              | Registro y finalización de instalación                                      | Como Frontend Developer,<br>quiero consumir el endpoint de finalización de instalación para registrar dispositivos, pruebas y conformidad de una instalación,<br>para permitir que el técnico active el servicio desde la aplicación web o móvil..                                                      | Escenario #1: Instalación completada con pruebas superadas (200 OK)<br><br>Dado que se envía POST /api/v1/installations/{installationId}/completion con dispositivos, ubicaciones, pruebas y conformidad,<br>cuando todos los componentes obligatorios superan las pruebas,<br>entonces responde 200 OK con instalación COMPLETED y suscripción ACTIVE.<br><br>Escenario #2: Finalización sin resultado de dispositivo obligatorio (400)<br><br>Dado que falta el resultado de un dispositivo obligatorio,<br>cuando el backend valida la finalización,<br>entonces responde 400 BAD REQUEST y mantiene la instalación IN_PROGRESS.<br><br>Escenario #3: Componente con prueba fallida bloquea activación (409)<br><br>Dado que un componente no supera la prueba,<br>cuando se intenta completar la instalación,<br>entonces responde 409 CONFLICT, registra la incidencia y evita la activación.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | EP03                           |
| TS-12              | Entrega móvil de alertas                                                    | Como Mobile Developer,<br>quiero consumir los endpoints de alertas para recibir alertas sobre solicitudes de auxilio y fallos críticos,<br>para informar inmediatamente al cuidador principal desde la aplicación móvil.                                                                                | Escenario #1: Creación de alerta con estado PENDING (201 CREATED)<br><br>Dado que se envía POST /api/v1/alerts con persona asistida, evento, prioridad y origen,<br>cuando el backend valida y clasifica la alerta,<br>entonces responde 201 CREATED con alertId y estado PENDING.<br><br>Escenario #2: Notificación móvil entregada al cuidador principal<br><br>Dado que existe una alerta válida y un cuidador principal,<br>cuando el backend solicita la notificación móvil,<br>entonces registra la entrega con persona, necesidad, prioridad y fecha.<br><br>Escenario #3: Alerta sin cuidador principal vinculado queda pendiente<br><br>Dado que no existe un cuidador principal vinculado,<br>cuando el backend determina el destinatario,<br>entonces conserva la alerta pendiente y registra la incidencia operativa.<br><br>Escenario #4: Servicio de notificaciones caído con reintento programado<br><br>Dado que la dependencia externa no responde,<br>cuando el backend intenta entregar la alerta,<br>entonces conserva el estado DELIVERY_PENDING y programa otro intento.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | EP07                           |
| TS-13              | Confirmación y escalamiento de alertas                                      | Como Frontend Developer,<br>quiero consumir los endpoints de alertas para confirmar alertas y consultar su estado,<br>para gestionar su atención desde las aplicaciones web y móvil.                                                                                                                    | Escenario #1: Confirmación de alerta pendiente por cuidador (200 OK)<br><br>Dado que se envía POST /api/v1/alerts/{alertId}/acknowledgements con Bearer Token,<br>cuando el backend valida al cuidador y la alerta pendiente,<br>entonces responde 200 OK con estado ACKNOWLEDGED y detiene las repeticiones.<br><br>Escenario #2: Repetición de alerta crítica sin confirmar cada dos minutos<br><br>Dado que una alerta crítica no fue confirmada,<br>cuando transcurren dos minutos desde el último intento,<br>entonces el backend genera otra entrega hasta un máximo de tres repeticiones.<br><br>Escenario #3: Alerta sin confirmación tras tres intentos pasa a PENDING_CRITICAL<br><br>Dado que concluyen los tres intentos sin confirmación,<br>cuando finaliza el ciclo de insistencia,<br>entonces el backend actualiza la alerta a PENDING_CRITICAL.<br><br>Escenario #4: Confirmación de alerta ya atendida (409 CONFLICT)<br><br>Dado que la alerta ya fue atendida,<br>cuando se intenta confirmarla nuevamente,<br>entonces responde 409 CONFLICT.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | EP07                           |
| TS-19              | Registro seguro del medio de pago en la aplicación web                      | Como Web Developer,<br>quiero consumir el endpoint de preparación de pago e integrar el formulario seguro de Stripe con la autorización temporal generada por el backend,<br>para que el cliente registre su tarjeta sin que Alivia reciba ni almacene sus datos sensibles.                             | Escenario #1: Formulario seguro de Stripe habilitado sin realizar cobro<br><br>Dado que el cliente desea registrar su medio de pago<br>Cuando la aplicación solicita POST /api/v1/payments/setup y el backend responde correctamente<br>Entonces recibe la autorización temporal, habilita el formulario seguro de Stripe y todavía no realiza ningún cobro.<br><br>Escenario #2: Datos de pago inválidos rechazados por Stripe sin cobro<br><br>Dado que el cliente proporciona datos incompletos o no válidos<br>Cuando Stripe verifica el medio de pago<br>Entonces la aplicación informa el motivo, no registra la tarjeta y no realiza ningún cobro.<br><br>Escenario #3: Backend o Stripe sin respuesta permite reintentar el registro<br><br>Dado que el backend o Stripe no responde dentro del tiempo establecido<br>Cuando la aplicación intenta preparar el registro del medio de pago<br>Entonces informa que la operación no pudo completarse, conserva el proceso pendiente y permite volver a intentarlo.<br><br>Escenario #4: Solo la clave pública se expone en la aplicación<br><br>Dado que se inspeccionan la aplicación y sus comunicaciones<br>Cuando se revisa la integración de pago<br>Entonces solo se expone la clave pública y ningún dato completo de tarjeta ni credencial privada de Stripe.                                                                                                                                                                                                                                                                                                      | EP02                           |
| TS-20              | Orquestación backend de pagos con Stripe                                    | Como Backend Developer,<br>quiero consumir la API de Stripe para crear preautorizaciones, capturar o liberar importes y administrar los pagos,<br>para aplicar el flujo de contratación diferida según la evaluación técnica.                                                                           | Escenario #1: Preautorización creada en Stripe sin almacenar tarjeta (201)<br><br>Dado que se envía POST /api/v1/subscriptions/preauthorizations con los datos válidos,<br>cuando Stripe autoriza la retención,<br>entonces responde 201 CREATED con paymentId y estado PREAUTHORIZED sin almacenar la tarjeta.<br><br>Escenario #2: Captura del pago tras vivienda compatible (CAPTURED)<br><br>Dado que la vivienda fue declarada compatible,<br>cuando el backend solicita la captura,<br>entonces actualiza el pago a CAPTURED y responde 200 OK.<br><br>Escenario #3: Liberación de la preautorización por incompatibilidad (RELEASED)<br><br>Dado que la vivienda resulta incompatible,<br>cuando el backend cancela la preautorización,<br>entonces actualiza el pago a RELEASED y responde 200 OK.<br><br>Escenario #4: Error o timeout de Stripe con idempotencia (422 o 503)<br><br>Dado que Stripe responde 4xx, 5xx o excede el tiempo,<br>cuando el backend no confirma el resultado,<br>entonces responde 422 o 503, conserva estado pendiente y evita duplicados mediante idempotencia.<br><br>Escenario #5: Clave secreta de Stripe protegida en respuestas y registros<br><br>Dado que se inspeccionan respuestas y registros,<br>cuando se ejecuta una operación,<br>entonces la clave secreta y los datos sensibles no se exponen.                                                                                                                                                                                                                                                                            | EP02                           |
| TS-21              | Procesamiento de webhooks de Stripe                                         | Como Backend Developer,<br>quiero disponer de un endpoint seguro para recibir y procesar eventos de Stripe,<br>para mantener sincronizados los estados de pagos, preautorizaciones y suscripciones.                                                                                                     | Escenario #1: Evento firmado de Stripe procesado (200 OK)<br><br>Dado que Stripe envía POST /api/v1/webhooks/stripe con un evento firmado,<br>cuando el backend verifica la firma,<br>entonces responde 200 OK y actualiza el estado.<br><br>Escenario #2: Evento con firma inválida rechazado (400 BAD REQUEST)<br><br>Dado que la solicitud no contiene una firma válida,<br>cuando el backend verifica su autenticidad,<br>entonces responde 400 BAD REQUEST sin modificar información.<br><br>Escenario #3: Evento duplicado ignorado sin repetir la operación (200 OK)<br><br>Dado que Stripe reenvía un evento procesado,<br>cuando el backend detecta el identificador externo,<br>entonces responde 200 OK sin duplicar la operación.<br><br>Escenario #4: Fallo temporal del backend permite reintento (500)<br><br>Dado que ocurre un fallo temporal,<br>cuando el backend no completa el evento,<br>entonces responde 500 INTERNAL SERVER ERROR y permite el reintento.<br><br>Escenario #5: Secreto del webhook ausente en los clientes<br><br>Dado que se inspeccionan los clientes,<br>cuando se revisan sus configuraciones,<br>entonces el secreto de webhooks no está incluido.                                                                                                                                                                                                                                                                                                                                                                                                                                 | EP02                           |
| TS-23              | Validación backend de ubicaciones del hogar con Google Maps                 | Como Backend Developer,<br>quiero consumir Google Maps para validar, normalizar y actualizar la ubicación de una cuenta de hogar,<br>para conservar una dirección consistente y auditable para evaluaciones, instalaciones e incidencias.                                                               | Escenario #1: Ubicación del hogar validada con Google Maps (200 OK)<br><br>Dado que se envía PUT /api/v1/households/{householdId}/location con dirección, coordenadas y placeId<br>Cuando Google Maps confirma la ubicación y el usuario está autorizado<br>Entonces responde 200 OK con estado VERIFIED.<br><br>Escenario #2: Dirección ambigua con varias coincidencias (422)<br><br>Dado que Google Maps devuelve varias coincidencias<br>Cuando el backend procesa la respuesta<br>Entonces responde 422 UNPROCESSABLE ENTITY sin reemplazar la ubicación vigente.<br><br>Escenario #3: Ubicación fuera de cobertura (422 ADDRESS_OUT_OF_COVERAGE)<br><br>Dado que las coordenadas no pertenecen a la zona atendida<br>Cuando el backend valida la cobertura<br>Entonces responde 422 con ADDRESS_OUT_OF_COVERAGE.<br><br>Escenario #4: Google Maps no disponible conserva ubicación anterior (503)<br><br>Dado que Google Maps responde 4xx, 5xx o timeout<br>Cuando no se completa la verificación<br>Entonces responde 503 SERVICE UNAVAILABLE y conserva la ubicación anterior.<br><br>Escenario #5: Cambio de ubicación auditado con órdenes marcadas para revisión<br><br>Dado que la ubicación fue actualizada correctamente<br>Cuando existen órdenes técnicas activas<br>Entonces se registra el valor anterior, el nuevo valor, el actor y se marcan las órdenes afectadas para revisión.<br><br>Escenario #6: Clave privada de Google Maps protegida en respuestas y registros<br><br>Dado que se inspeccionan respuestas y registros<br>Cuando se procesa una ubicación<br>Entonces la clave privada no aparece. | EP04                           |
| TS-24              | Integración con SendGrid                                                    | Como Backend Developer,<br>quiero consumir la API de SendGrid para enviar códigos de verificación y correos transaccionales,<br>para entregar comunicaciones con trazabilidad sin exponer credenciales.                                                                                                 | Escenario #1: Código de verificación enviado por SendGrid (201 CREATED)<br><br>Dado que se registra una cuenta,<br>cuando el backend genera un código y SendGrid acepta el mensaje,<br>entonces responde 201 CREATED y no incluye el código en la respuesta.<br><br>Escenario #2: Correo de confirmación por cambio de pago o instalación<br><br>Dado que un pago o instalación cambia de estado,<br>cuando el backend solicita el correo,<br>entonces SendGrid recibe la plantilla con datos permitidos.<br><br>Escenario #3: Destinatario rechazado por SendGrid registrado como REJECTED<br><br>Dado que SendGrid rechaza el destinatario,<br>cuando el backend procesa la respuesta,<br>entonces registra el envío como REJECTED.<br><br>Escenario #4: Error o timeout de SendGrid queda en PENDING_RETRY<br><br>Dado que SendGrid responde 5xx o timeout,<br>cuando el backend no confirma el envío,<br>entonces registra PENDING_RETRY y evita varios códigos vigentes.<br><br>Escenario #5: API Key de SendGrid solo disponible en backend<br><br>Dado que se inspeccionan clientes, respuestas y logs,<br>cuando se ejecuta el envío,<br>entonces la API Key permanece solo en backend.                                                                                                                                                                                                                                                                                                                                                                                                                                  | EP05                           |
| TS-25              | Integración backend con Firebase                                            | Como Backend Developer,<br>quiero consumir el servicio de Firebase para despachar alertas y recordatorios hacia dispositivos móviles,<br>para informar oportunamente al cuidador principal.                                                                                                             | Escenario #1: Notificación aceptada por Firebase con estado SENT<br><br>Dado que se genera una alerta válida,<br>cuando Firebase acepta el mensaje,<br>entonces se registra el identificador y estado SENT.<br><br>Escenario #2: Token expirado invalidado conservando la alerta<br><br>Dado que Firebase informa que el token expiró,<br>cuando el backend procesa la respuesta,<br>entonces invalida el token y conserva la alerta.<br><br>Escenario #3: Error temporal de Firebase con reintento (DELIVERY_PENDING)<br><br>Dado que Firebase responde 5xx o timeout,<br>cuando el backend no confirma la entrega,<br>entonces establece DELIVERY_PENDING y programa reintento.<br><br>Escenario #4: Payload de notificación con información mínima necesaria<br><br>Dado que se prepara una notificación,<br>cuando el backend construye el payload,<br>entonces incluye solo información necesaria.<br><br>Escenario #5: Credenciales administrativas de Firebase protegidas<br><br>Dado que se inspeccionan los clientes,<br>cuando se revisa Firebase,<br>entonces ninguna credencial administrativa está incluida.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | EP07                           |
| TS-26              | Registro móvil y recepción con Firebase                                     | Como Mobile Developer,<br>quiero consumir Firebase y el endpoint de dispositivos móviles para registrar de forma segura el token móvil,<br>para recibir y presentar las alertas destinadas al cuidador.                                                                                                 | Escenario #1: Registro del token móvil tras conceder permisos (201 o 200)<br><br>Dado que el cuidador inicia sesión y concede permisos,<br>cuando la app envía POST /api/v1/mobile-devices,<br>entonces el backend responde 201 o 200 y vincula el dispositivo.<br><br>Escenario #2: Alerta recibida con persona, necesidad y prioridad<br><br>Dado que Firebase entrega una notificación válida,<br>cuando la aplicación procesa el payload,<br>entonces presenta persona, necesidad y prioridad.<br><br>Escenario #3: Permiso de notificaciones denegado mantiene alertas internas<br><br>Dado que el cuidador rechaza las notificaciones,<br>cuando la app intenta registrar el dispositivo,<br>entonces informa la limitación y mantiene alertas internas.<br><br>Escenario #4: Actualización del token renovado por Firebase (PUT)<br><br>Dado que Firebase genera un token nuevo,<br>cuando la aplicación detecta el cambio,<br>entonces actualiza mediante PUT /api/v1/mobile-devices/{deviceId}/token.<br><br>Escenario #5: Paquete móvil sin credenciales administrativas de Firebase<br><br>Dado que se inspecciona el paquete móvil,<br>cuando se revisa Firebase,<br>entonces no contiene credenciales administrativas.                                                                                                                                                                                                                                                                                                                                                                                              | EP07                           |
| TS-28              | Integración cliente con Cloudinary                                          | Como Frontend Developer,<br>quiero consumir el endpoint de autorizaciones de carga y Cloudinary para subir fotografías mediante parámetros firmados,<br>para adjuntar evidencias desde las aplicaciones web y móvil.                                                                                    | Escenario #1: Fotografía cargada con parámetros firmados (201 CREATED)<br><br>Dado que se solicita POST /api/v1/media/upload-authorizations,<br>cuando el backend devuelve parámetros firmados y Cloudinary acepta la imagen,<br>entonces el cliente registra la referencia y recibe 201 CREATED.<br><br>Escenario #2: Archivo con tamaño o formato no permitido<br><br>Dado que el archivo supera el tamaño o formato permitido,<br>cuando el cliente o Cloudinary valida la carga,<br>entonces no registra la evidencia e informa el motivo.<br><br>Escenario #3: Parámetros firmados vencidos exigen nueva autorización<br><br>Dado que los parámetros ya no están vigentes,<br>cuando Cloudinary rechaza la operación,<br>entonces el cliente solicita una nueva autorización.<br><br>Escenario #4: Falla o timeout de Cloudinary permite reintentar la carga<br><br>Dado que Cloudinary responde 4xx, 5xx o timeout,<br>cuando el cliente carga la evidencia,<br>entonces conserva el formulario y permite reintentar.<br><br>Escenario #5: Secreto privado de Cloudinary no disponible en clientes<br><br>Dado que se inspeccionan clientes y red,<br>cuando se realiza una carga,<br>entonces el secreto privado no está disponible.                                                                                                                                                                                                                                                                                                                                                                                      | EP09                           |
| TS-38              | Desarrollo móvil nativo para Android e iOS                                  | Como Mobile Developer,<br>quiero implementar las aplicaciones móviles de Alivia de forma nativa con Kotlin para Android y Swift para iOS,<br>para utilizar las capacidades propias de accesibilidad, notificaciones y operación de cada plataforma.                                                     | Escenario #1: Compilación de aplicación Android nativa en Kotlin<br><br>Dado el proyecto móvil de Android<br>Cuando se compila el artefacto de distribución<br>Entonces se genera un APK o AAB desarrollado en Kotlin y compatible con las versiones definidas de Android.<br><br>Escenario #2: Compilación de aplicación iOS nativa en Swift<br><br>Dado el proyecto móvil de iOS<br>Cuando se compila el artefacto de distribución<br>Entonces se genera una aplicación desarrollada en Swift y compatible con las versiones definidas de iOS.<br><br>Escenario #3: Funciones requeridas operativas en Android e iOS<br><br>Dadas las aplicaciones Android e iOS<br>Cuando se ejecutan las pruebas funcionales<br>Entonces ambas permiten autenticación, supervisión y recepción de alertas según los permisos del cuidador.<br><br>Escenario #4: Verificación de Kotlin, Swift y ausencia de Flutter<br><br>Dados los repositorios y artefactos compilados<br>Cuando se inspeccionan sus dependencias y configuraciones<br>Entonces Android utiliza Kotlin, iOS utiliza Swift y no existe una dependencia de Flutter.<br><br>Escenario #5: Paquetes móviles sin credenciales ni secretos privados<br><br>Dados los paquetes móviles compilados<br>Cuando se inspeccionan sus configuraciones<br>Entonces no contienen credenciales administrativas ni secretos privados de los servicios integrados.                                                                                                                                                                                                                          | EP07                           |
| TS-40              | Administración backend de recursos en Cloudinary                            | Como Backend Developer,<br>quiero exponer servicios para autorizar, registrar y eliminar recursos almacenados en Cloudinary,<br>para mantener la trazabilidad y evitar operaciones no autorizadas.                                                                                                      | Escenario #1: Autorización temporal de carga firmada (200 OK)<br><br>Dado que se envía POST /api/v1/media/upload-authorizations,<br>cuando el backend valida permisos y restricciones,<br>entonces responde 200 OK con firma temporal y parámetros mínimos.<br><br>Escenario #2: Registro de recurso cargado en Cloudinary (201 CREATED)<br><br>Dado que se envía POST /api/v1/media-assets con el resultado de carga,<br>cuando el backend valida la referencia,<br>entonces responde 201 CREATED asociando el recurso.<br><br>Escenario #3: Eliminación autorizada de recurso (204 NO CONTENT)<br><br>Dado que se envía DELETE /api/v1/media-assets/{assetId},<br>cuando Cloudinary confirma la eliminación,<br>entonces responde 204 NO CONTENT y registra la operación.<br><br>Escenario #4: Falla de Cloudinary al eliminar conserva la referencia (503)<br><br>Dado que Cloudinary falla durante la eliminación,<br>cuando el backend no confirma el resultado,<br>entonces responde 503 y mantiene la referencia.<br><br>Escenario #5: Secreto de Cloudinary protegido en backend<br><br>Dado que se inspeccionan respuestas, logs y clientes,<br>cuando se administran recursos,<br>entonces el secreto permanece en backend.                                                                                                                                                                                                                                                                                                                                                                                            | EP09                           |
| TS-41              | Adopción de Spring Boot como framework backend sin costo de licenciamiento  | Como Solution Architect,<br>quiero fundamentar los servicios backend en el framework de código abierto Spring Boot,<br>para construir APIs REST robustas y escalables eliminando costos recurrentes por licencias de software comercial.                                                                | Escenario #1: Compilación del backend solo con dependencias open source<br><br>Dado el código base del backend desarrollado en Java,<br>cuando se compila y empaqueta la solución,<br>entonces se utilizan exclusivamente módulos de Spring Boot y librerías bajo licencias libres (Apache 2.0 / MIT) sin requerir licencias de servidor de aplicaciones comercial.<br><br>Escenario #2: Despliegue de APIs REST sobre servidor embebido sin costo<br><br>Dado el artefacto JAR ejecutable generado por Spring Boot,<br>cuando se inicia el servicio en el entorno de ejecución,<br>entonces el servidor embebido inicializa los endpoints REST de manera autónoma sin costos de middleware propietario.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | EP10                           |
| TS-42              | Despliegue de servicios y cargas de trabajo en Microsoft Azure              | Como DevOps Engineer,<br>quiero estandarizar la infraestructura y el despliegue de microservicios en Microsoft Azure,<br>para aprovechar créditos educativos/emprendedores y servicios gestionados garantizando alta disponibilidad.                                                                    | Escenario #1: Aprovisionamiento de backend en Azure con consumo monitoreado<br><br>Dado el manifiesto de infraestructura y configuración en la nube,<br>cuando se despliegan los servicios de backend y APIs,<br>entonces se aprovisionan en Azure App Service / Azure Container Instances bajo suscripción controlada con monitoreo de consumo.<br><br>Escenario #2: Secretos y cadenas de conexión recuperados desde Azure Key Vault<br><br>Dado el entorno de despliegue en Azure,<br>cuando los microservicios se conectan a recursos gestionados,<br>entonces las cadenas de conexión y secretos se recuperan de Azure Key Vault o App Configuration de forma segura.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | EP10                           |
| TS-43              | Ajuste arquitectural y cuotas de consumo ante recursos económicos limitados | Como Technical Lead,<br>quiero restringir el dimensionamiento de recursos en la nube a planes gratuitos o niveles de bajo consumo,<br>para asegurar la viabilidad técnica y operativa del proyecto dentro del presupuesto financiero limitado del equipo.                                               | Escenario #1: Ejecución dentro de tiers básicos o gratuitos (Free / B1)<br><br>Dado el plan de infraestructura cloud del proyecto,<br>cuando se configuran las instancias de cómputo y bases de datos,<br>entonces se seleccionan niveles Free o Basic (B1) con topes estrictos de consumo mensual para evitar cobros imprevistos.<br><br>Escenario #2: Alerta al equipo al alcanzar 80% del presupuesto en Azure<br><br>Dado el servicio de Azure Cost Management,<br>cuando el consumo proyectado alcanza el 80% del presupuesto asignado,<br>entonces se emite una notificación al equipo para optimizar cargas antes de agotar los fondos disponibles.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | EP10                           |
| TS-44              | Operación offline y cobertura de conectividad Bluetooth para actuadores     | Como Embedded Developer, quiero establecer una comunicación directa mediante bluetooth low energy (BLE) entre el nodo Edge y los actuadores cuando la comunicación Wi-Fi local no esté disponible, para mantener el control de las acciones esenciales sin depender de Internet ni del canal principal. | Escenario #1: Conexión BLE dentro del rango de cobertura<br><br>Dado que el nodo Edge y los módulos ESP32 operan dentro de una distancia máxima de 8 a 10 metros en línea de vista,<br>cuando el nodo Edge envía una instrucción por BLE,<br>entonces el actuador recibe el paquete de control y confirma su recepción satisfactoriamente.<br><br>Escenario #2: Actuador fuera de alcance BLE activa reintento controlado<br><br>Dado que un actuador supera la distancia de cobertura o sufre atenuación por muros estructurales,<br>cuando el nodo Edge no recibe confirmación en la ventana de tiempo definida,<br>entonces registra el estado de desconexión BLE y activa una rutina de reintento controlada.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | EP06                           |
| TS-45              | Alcance de hardware acotado a prototipo funcional de dispositivo IoT        | Como Product Owner,<br>quiero delimitar el entregable de hardware a un prototipo funcional en placa de desarrollo (ESP32/Raspberry Pi),<br>para validar la interacción domótica sin asumir los costos ni tiempos de diseño de PCB comercial y matricería industrial.                                    | Escenario #1: Validación funcional con hardware de prototipado<br><br>Dado el dispositivo IoT ensamblado sobre módulo de desarrollo ESP32 con sensores y actuadores cableados,<br>cuando se ejecuta la batería de pruebas de encendido, lectura y conmutación,<br>entonces el sistema valida la viabilidad del circuito y la lógica de control como prototipo funcional aceptado.<br><br>Escenario #2: Auditoría del prototipo sin exigir certificación industrial<br><br>Dado el proceso de evaluación del proyecto,<br>cuando se audita el entregable físico,<br>entonces se valida la interacción asistiva y estabilidad eléctrica sin exigir certificación industrial de carcasa final.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | EP06                           |
| TS-46              | Reconocimiento de voz calibrado para condiciones acústicas definidas        | Como Embedded Developer,<br>quiero calibrar la captura y el reconocimiento de voz en condiciones acústicas nominales y con ruido moderado,<br>para cumplir las métricas de usabilidad establecidas para los comandos asistivos.                                                                         | Escenario #1: Precisión en condiciones nominales<br><br>Dado un corpus representativo de comandos soportados con una relación señal-ruido igual o superior a 15 dB<br>Cuando se ejecutan las pruebas reproducibles de reconocimiento<br>Entonces el sistema alcanza una precisión de comandos igual o superior al 95 %.<br><br>Escenario #2: Precisión con ruido moderado<br><br>Dado el nivel de ruido ambiental moderado definido en el plan de pruebas<br>Cuando se ejecuta el mismo corpus de comandos<br>Entonces el sistema mantiene una precisión igual o superior al 90 %.<br><br>Escenario #3: Umbral de confianza operativo<br><br>Dado que una predicción obtiene una confianza inferior al 75 %<br>Cuando se valida el resultado individual<br>Entonces se rechaza la predicción, no se ejecuta ninguna acción física y se solicita repetir el comando.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | EP06                           |
| TS-47              | Persistencia transaccional y relacional de datos en PostgreSQL              | Como Backend Developer,<br>quiero implementar PostgreSQL como motor principal de base de datos relacional,<br>para garantizar integridad transaccional ACID, consistencia en cuentas, suscripciones y contratos sin costos de licencias propietarias.                                                   | Escenario #1: Transacción ACID con rollback ante fallo de integridad<br><br>Dado que se registran simultáneamente cambios en cuentas, pagos o asignación de dispositivos,<br>cuando el backend ejecuta la transacción relacional en PostgreSQL,<br>entonces se confirman los cambios de forma atómica o se realiza rollback ante cualquier fallo de integridad.<br><br>Escenario #2: Migraciones aplican claves foráneas e índices en PostgreSQL<br><br>Dado el ciclo de despliegue continuo de la aplicación,<br>cuando se aplican cambios estructurales de base de datos mediante scripts de migración,<br>entonces PostgreSQL aplica las restricciones de claves foráneas e índices asegurando la consistencia del esquema.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | EP02                           |
| TS-48              | Persistencia de telemetría y datos no estructurados en MongoDB              | Como Backend Developer,<br>quiero integrar una base de datos NoSQL MongoDB,<br>para registrar documentos flexibles de telemetría de sensores, bitácoras de eventos IoT y cargas variables sin esquemas rígidos.                                                                                         | Escenario #1: Almacenamiento de telemetría y eventos IoT<br><br>Dado que los dispositivos Edge y actuadores envían lecturas de estado con esquemas variables en formato JSON,<br>cuando el backend recibe los paquetes de telemetría,<br>entonces los almacena de forma asíncrona en colecciones de MongoDB indexadas por timestamp y deviceId.<br><br>Escenario #2: Consulta eficiente de series temporales de diagnóstico<br><br>Dado que se requiere consultar el historial de diagnósticos o fallas de un nodo,<br>cuando se ejecuta una búsqueda por rango temporal en MongoDB,<br>entonces la base de datos devuelve los documentos en menos de 200 ms sin sobrecargar la base relacional principal.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | EP09                           |
| TS-49              | Reconocimiento local de comandos de voz integrado en el Edge                | Como Embedded Developer,<br>quiero ejecutar directamente en el Edge de interacción por voz el modelo seleccionado,<br>para reconocer comandos localmente sin depender de Internet ni de un microservicio independiente.                                                                                 | Escenario #1: Inferencia local de comando sin conexión a Cloud<br><br>Dado que el modelo está instalado e inicializado en el Edge,<br>cuando el micrófono captura un comando válido,<br>entonces el Edge procesa la muestra localmente y obtiene la intención y su nivel de confianza sin conectarse a Cloud.<br><br>Escenario #2: Acción completa dentro del límite de 1.5 segundos<br><br>Dado un comando soportado,<br>cuando se ejecuta el procesamiento local,<br>entonces la inferencia permite mantener el flujo completo de la acción dentro del límite máximo de 1.5 segundos.<br><br>Escenario #3: Confianza inferior al 75% evita acción física<br><br>Dado que la predicción obtiene una confianza inferior al 75%,<br>cuando se valida el resultado,<br>entonces el Edge se abstiene de generar una acción física y solicita repetir la instrucción.<br><br>Escenario #4: Modelo no inicializado o muestra inválida sin acción física<br><br>Dado que el modelo no puede inicializarse o la muestra de audio es inválida,<br>cuando se intenta ejecutar la inferencia,<br>entonces se registra la falla, se evita ejecutar una acción física y se informa que el reconocimiento no está disponible.                                                                                                                                                                                                                                                                                                                                                                                                                 | EP06                           |

#### 4.1.2.4. Architectural Concerns

Una preocupación arquitectónica es una petición o expectativa por parte de los stakeholders frente a la arquitectura de software del sistema que deben ser consideradas durante el diseño. Por ejemplo, una preocupación puede estar relacionada a la seguridad de la plataforma; al cumplimiento de normas de regulación de privacidad de los datos; gestión de errores. Además, no necesariamente se relacionan con alguna funcionalidad, pues su alcance es hasta transversal, es decir, atraviesa varias funciones del sistema. A continuación, se presenta la tabla con las preocupaciones identificadas para el diseño de la arquitectura de software:

<table>
    <tr>
        <th> Concern ID </th>
        <th> Título </th>
        <th> Descripción </th>
    </tr>
    <tr>
        <td> AC001 </td>
        <td> Autonomía de la persona con discapacidad motora severa </td>
        <td> La solución debe facilitar que la persona con discapacidad motora severa pueda realizar actividades cotidianas dentro del hogar con la menor dependencia posible del cuidador, mediante mecanismos de interacción accesibles y control de dispositivos IoT. </td>
    </tr>
    <tr>
        <td> AC002 </td>
        <td> Seguridad y privacidad de los datos </td>
        <td> La arquitectura debe permitir que el sistema proteja la información personal, credenciales, solicitudes de asistencia, estados de los dispositivos y demás datos generados durante la interacción entre la persona con discapacidad motora severa, el cuidador y la plataforma. </td>
    </tr>
    <tr>
        <td> AC003 </td>
        <td> Seguridad ante fallos del modelo </td>
        <td> La arquitectura debe contemplar qué hacer cuando el modelo de aprendizaje no pueda interpretar un comando con suficiente confianza, evitando que una predicción incierta se convierta automáticamente en una acción física. </td>
    </tr>
    <tr>
        <td> AC004 </td>
        <td> Costo y disponibilidad de infraestructura </td>
        <td> Las decisiones arquitectónicas deben considerar los recursos económicos y tecnológicos disponibles para implementar y mantener sensores, dispositivos Edge, servicios de nube y aplicaciones cliente. </td>
    </tr>
    <tr>
        <td> AC005 </td>
        <td> Gestión de datos y telemetría </td>
        <td> La arquitectura debe permitir almacenar y gestionar adecuadamente los datos generados por sensores, dispositivos, comandos y eventos, considerando sus diferentes volúmenes, estructuras y frecuencias de generación. </td>
    </tr>
    <tr>
        <td> AC006 </td>
        <td> Mantenibilidad y evolución del modelo de aprendizaje </td>
        <td> La arquitectura debe permitir actualizar, evaluar y reemplazar el modelo de aprendizaje sin afectar innecesariamente el resto de los componentes de la solución. </td>
    </tr>
    <tr>
        <td> AC007 </td>
        <td> Privacidad en Edge Computing </td>
        <td> El procesamiento de comandos de voz y otros datos sensibles debería realizarse en el borde cuando sea viable, reduciendo la necesidad de transmitir información personal hacia servicios externos. </td>
    </tr>
    <tr>
        <td> AC008 </td>
        <td> Comunicación cuidador–persona </td>
        <td> La arquitectura debe facilitar el intercambio oportuno de solicitudes, confirmaciones, alertas y estados entre la persona con discapacidad motora severa y su cuidador. </td>
    </tr>
    <tr>
        <td> AC009 </td>
        <td> Seguridad de las acciones físicas </td>
        <td> Las acciones ejecutadas sobre dispositivos del hogar deben evitar comportamientos no deseados y contemplar mecanismos que impidan ejecutar comandos ambiguos o de baja confianza. </td>
    </tr>
    <tr>
        <td> AC010 </td>
        <td> Escalabilidad del entorno IoT </td>
        <td> La arquitectura debe permitir incorporar nuevos dispositivos, sensores, actuadores y funcionalidades sin requerir modificaciones extensas en los componentes existentes. </td>
    </tr>
</table>

### 4.1.3. Tactics

Las tácticas son decisiones de diseño de arquitectura de software que logran modificar la respuesta de la solución frente a estímulos para mejorar los atributos de calidad. A continuación, se define la lista de atributos de calidad identificados para la solución y las tácticas a emplear para satisfacer los escenarios de atributos de calidad que se definen para guiar la arquitectura de software.

<table>
    <tr>
        <th> Atributo de Calidad </th>
        <th> Táctica </th>
        <th> Descripción </th>
    </tr>
    <tr>
        <td rowspan="3"> Availability </td>
        <td> Failover </td>
        <td> Define la estrategia para cambiar el componente de comunicación principal (Wi-Fi) a uno secundario (BLE) en caso de que el principal falle de modo que el sistema siempre esté disponible para ejecutar acciones para la persona con discapacidad motora severa. </td>
    </tr>
    <tr>
        <td> Store-and-forward </td>
        <td> Define que los datos o eventos se guarden temporalmente de manera local en la aplicación móvil y en el nodo Edge en escenarios con conexión limitada y transmitir la información hacia el servicio en la nube cuando se recupere la conexión. </td>
    </tr>
    <tr>
        <td> Exception Handling </td>
        <td> Define que se debe integrar aislamiento de fallos en el sistema y reintentos controlados para asegurar que no se envíe información a servicios no disponibles o comprometidos. </td>
    </tr>
    <tr>
        <td rowspan="3"> Security </td>
        <td> Password Hashing </td>
        <td> Define el método de encriptación de las contraseñas de las cuentas usando KDF y Salt. </td>
    </tr>
    <tr>
        <td> Authenticate Users </td>
        <td> Define el método de identificación de los usuarios al acceder al sistema para evitar accesos de usuarios anónimos. </td>
    </tr>
    <tr>
        <td> Authorize Users </td>
        <td> Define que el sistema deba verificar el alcance de funcionalidades de los usuarios según su rol y qué acciones pueden ejecutar en el sistema para evitar accesos no autorizados mediante el uso de Role-Based Access Control (RBAC). </td>
    </tr>
    <tr>
        <td rowspan="3"> Performance </td>
        <td> Introduce Concurrency </td>
        <td> Define que se debe aplicar concurrencia en el proceso de sincronización de información y eventos, generación de alertas y envío de telemetría. </td>
    </tr>
    <tr>
        <td> Increase Resource Efficiency </td>
        <td> Define que se debe proporcionar una mayor capacidad de potencia computacional para el procesamiento de los comandos o hacer que una operación consuma una menor cantidad de recursos mediante una cola de procesamiento. </td>
    </tr>
    <tr>
        <td> Manage Resources </td>
        <td> Define que el sistema debe administrar eficientemente el uso de recursos como memoria, CPU y red en el entorno Edge. </td>
    </tr>
    <tr>
        <td rowspan="2"> Interoperability </td>
        <td> Use a Standard Protocol </td>
        <td> Define que el sistema debe utilizar un protocolo de comunicación estándar para transmitir información a los servicios externos. </td>
    </tr>
    <tr>
        <td> Anticorruption Layer </td>
        <td> Define que el sistema debe presentar una capa de traducción a modo de interfaz entre el sistema y los servicios externos para evitar contaminación de lógica interna. </td>
    </tr>
    <tr>
        <td> Use a Standard Data Model </td>
        <td> Define que se deben utilizar modelos internos estandarizados para la transferencia de datos entre el sistema y los servicios externos. </td>
    </tr>
    <tr>
        <td rowspan="4"> Usability </td>
        <td> Provide Feedback </td>
        <td> Define que el sistema debe informar al usuario sobre el estado de la ejecución de las acciones. </td>
    </tr>
    <tr>
        <td> Task-Oriented Information Presentation </td>
        <td> Define que las interfaces de información deben presentar la información de forma clara, estructurada y de fácil lectura para los usuarios. </td>
    </tr>
    <tr>
        <td> Intent Mapping </td>
        <td> Define el uso de frases clave para asociarlas a acciones que el usuario requiera ejecutar para cumplir una necesidad determinada. </td>
    </tr>
    <tr>
        <td> Support User Initiative </td>
        <td> Permite que el usuario pueda accionar los comandos cuando los necesite y que el sistema responda a esta iniciativa. </td>
    </tr>
    <tr>
        <td rowspan="3"> Reliability </td>
        <td> Confidence Threshold </td>
        <td> Define que el sistema debe calcular valores de confianza a sus respuestas antes de informar el resultado, lo que se traduce en la toma de decisiones si el sistema interpreta correctamente los comandos del usuario. </td>
    </tr>
    <tr>
        <td> Input Validation </td>
        <td> Define que el sistema debe presentar reglas para validar las entradas de información al sistema para mantenerlo seguro y confiable en sus respuestas. </td>
    </tr>
    <tr>
        <td> Safe Default & Abstention </td>
        <td> Define que el sistema debe abstenerse de ejecutar una acción física cuando el comando sea ambiguo, no alcance el umbral de confianza o no exista confirmación del actuador, solicitando al usuario repetir la instrucción. </td>
    </tr>
    <tr>
        <td rowspan="2"> Observability </td>
        <td> Maintain Audit Trail </td>
        <td> Define que el sistema debe dejar rastro de lo que ocurre en el sistema, ya sean eventos o acciones que el usuario realice en la plataforma. </td>
    </tr>
    <tr>
        <td> Heartbeat </td>
        <td> Adaptación de la táctica de disponibilidad, pero en este caso el sistema envía pulsos con información actual de los estados de los dispositivos IoT mediante logs estructurados y métricas como estado de la batería. </td>
    </tr>
</table>

### 4.1.4. Architectural Drivers Backlog

El Backlog de drivers de arquitectura fue conformado y priorizado tomando como base para juicio el Problem Statement de la solución descrito en el proceso Lean UX; los arquetipos formados a partir de información clave de los segmentos objetivos; los mapas de empatía y los mapas de impacto. A partir de estos recursos, se desarrolló el Quality Attribute Workshop para determinar cuáles son los drivers que deben ser tomados en cuenta para el diseño de la arquitectura de la solución. Para ello, se toman en cuenta los Functional Drivers que son capaces de modificar la arquitectura para su implementación; los Quality Attribute Drivers, los Constraints que limitan las decisiones de diseño y los Concerns que contemplan expectativas de los stakeholders.

Por otro lado, para la priorización del backlog, se tomaron en cuenta dos criterios: la importancia para los stakeholders y el impacto que el driver puede generar en la complejidad de la arquitectura. Para dar mayor sentido a la priorización, se colocaron en la parte superior de la tabla los drivers con mayor valor entregado a los stakeholders y los que mayor impacto generen en la toma de decisiones de diseño asociadas al entorno de Internet de las Cosas, procesamiento de comandos, sincronización en la nube y funciones de gestión del cuidado de la persona discapacitada. A continuación, se muestra la tabla priorizada de los drivers arquitectónicos.

| Driver ID | Título de Driver                                       | Descripción                                                                                                                                                                                                                                                                                                                           | Importancia para Stakeholders | Impacto en Architecture Technical Complexity |
| --------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | -------------------------------------------- |
| QAS-01    | Disponibilidad ante pérdida de Wi-Fi                   | Ante una pérdida o degradación de la conexión Wi-Fi local, el módulo de control y comunicación debe detectar la falla y restablecer la comunicación con el dispositivo IoT en un tiempo de failover ≤ 2,5 s, manteniendo la ejecución del 100% de las acciones esenciales soportadas localmente.                                      | High                          | High                                         |
| QAS-05    | Ejecución de acciones físicas                          | Ante una solicitud de acción física, el módulo de control y comunicación debe procesar el comando y delegarlo al dispositivo correspondiente con una latencia ≤ 1.5 s.                                                                                                                                                                | High                          | High                                         |
| QAS-03    | Interpretación confiable de comandos de voz            | Ante un comando de voz emitido por una persona con discapacidad motora severa, el módulo de control y comunicación debe interpretar y delegar su ejecución únicamente cuando la confianza del modelo alcance al menos un 75%, alcanzando ≥ 85% de precisión del modelo y 0% de comandos ejecutados por debajo del umbral establecido. | High                          | High                                         |
| QAS-13    | Confirmación audible de acciones                       | Ante una solicitud de acción física, el módulo de control y comunicación debe ejecutar el comando y proporcionar una confirmación por voz en el 100% de las ejecuciones.                                                                                                                                                              | High                          | High                                         |
| QAS-17    | Observabilidad de eventos internos                     | Ante la detección de un evento interno, la sección de estado del sistema debe mostrar la información del cambio con fecha, hora, dispositivo asociado, severidad y resultado en el 100% de los eventos detectados.                                                                                                                    | High                          | High                                         |
| QAS-18    | Observabilidad de dispositivos                         | Ante un cambio de estado de los dispositivos de control, la sección de estado del sistema debe mostrar el estado actual y notificar el cambio en el 100% de los eventos.                                                                                                                                                              | High                          | High                                         |
| QAS-07    | Entrega de eventos críticos                            | Ante la detección de un evento crítico, el módulo de alertas y notificaciones debe transmitir la información al servicio externo de notificaciones con una latencia desde el API hasta el servicio de notificaciones menor a 1 s.                                                                                                     | High                          | High                                         |
| QAS-02    | Recuperación y sincronización tras una desconexión     | Ante la pérdida temporal de conexión con el servicio en la nube, el módulo de sincronización debe detectar la pérdida, restablecer la comunicación y sincronizar los cambios locales pendientes en ≤ 5 s, sin pérdida de datos.                                                                                                       | High                          | High                                         |
| AC-01     | Autonomía de la persona con discapacidad motora severa | La arquitectura debe facilitar que la persona realice actividades cotidianas dentro del hogar con la menor dependencia posible del cuidador mediante interacción accesible y control de dispositivos IoT.                                                                                                                             | High                          | High                                         |
| AC-02     | Seguridad y privacidad de los datos                    | La arquitectura debe proteger información personal, credenciales, solicitudes de asistencia, estados de dispositivos y demás datos generados durante la interacción entre la persona con discapacidad motora severa, el cuidador y la plataforma.                                                                                     | High                          | High                                         |
| AC-03     | Seguridad ante fallos del modelo                       | La arquitectura debe contemplar el comportamiento del sistema cuando el modelo de aprendizaje no interprete un comando con suficiente confianza, evitando convertir una predicción incierta en una acción física.                                                                                                                     | High                          | High                                         |
| AC-07     | Privacidad en Edge Computing                           | El procesamiento de comandos de voz y otros datos sensibles debe realizarse en el borde cuando sea viable, reduciendo la necesidad de transmitir información personal hacia servicios externos.                                                                                                                                       | High                          | High                                         |
| AC-08     | Comunicación cuidador-persona                          | La arquitectura debe facilitar el intercambio oportuno de solicitudes, confirmaciones, alertas y estados entre la persona con discapacidad y su cuidador.                                                                                                                                                                             | High                          | High                                         |
| AC-09     | Seguridad de las acciones físicas                      | Las acciones ejecutadas sobre dispositivos del hogar deben evitar comportamientos no deseados e impedir la ejecución de comandos ambiguos o de baja confianza.                                                                                                                                                                        | High                          | High                                         |
| TS-33     | Operación offline y comunicación BLE                   | La solución debe establecer comunicación directa mediante Bluetooth Low Energy entre el nodo Edge y los actuadores cuando la comunicación Wi-Fi local no esté disponible, manteniendo el control dentro de un rango doméstico de 8 a 10 metros y gestionando pérdidas de alcance mediante reintentos controlados.                     | High                          | High                                         |
| TS-38     | Reconocimiento local mediante Python y Flask           | El nodo Edge debe ejecutar un servicio ligero en Python y Flask para procesar localmente comandos de voz e inferencia, respondiendo en menos de 1.5 s sin conexión a Internet y gestionando errores del modelo sin congelar el sistema Edge.                                                                                          | High                          | High                                         |
| TS-37     | Persistencia de telemetría en MongoDB                  | La arquitectura debe utilizar MongoDB para almacenar telemetría, eventos IoT y datos variables de forma asíncrona, permitiendo consultas temporales de diagnóstico sin sobrecargar la base relacional principal.                                                                                                                      | High                          | High                                         |
| TS-36     | Persistencia transaccional en PostgreSQL               | La arquitectura debe utilizar PostgreSQL como motor relacional principal para garantizar integridad transaccional ACID y consistencia en cuentas, suscripciones y contratos.                                                                                                                                                          | High                          | High                                         |
| TS-31     | Despliegue en Microsoft Azure                          | El monolito modular y cargas de trabajo deben desplegarse en Microsoft Azure mediante servicios gestionados, utilizando mecanismos seguros para la configuración y administración de secretos.                                                                                                                                        | High                          | High                                         |
| TS-32     | Restricción de recursos cloud                          | La arquitectura debe dimensionar los recursos de nube dentro de niveles gratuitos o básicos y controlar el consumo para mantener la viabilidad económica del proyecto.                                                                                                                                                                | High                          | High                                         |
| TS-25     | Integración backend con Firebase                       | El backend debe integrarse con Firebase para despachar alertas y recordatorios a dispositivos móviles, gestionando tokens inválidos, errores temporales, reintentos y protección de credenciales.                                                                                                                                     | High                          | High                                         |
| TS-26     | Recepción móvil mediante Firebase                      | La aplicación móvil debe integrarse con Firebase para registrar de forma segura el dispositivo y recibir alertas destinadas al cuidador, incluyendo renovación de tokens y manejo de permisos.                                                                                                                                        | High                          | High                                         |
| TS-12     | Entrega móvil de alertas                               | El sistema debe proporcionar servicios para recibir alertas de solicitudes de auxilio y fallos críticos, conservándolas pendientes y programando reintentos cuando la dependencia externa no esté disponible.                                                                                                                         | High                          | High                                         |
| TS-13     | Confirmación y escalamiento de alertas                 | El backend debe gestionar la confirmación de alertas, detener repeticiones cuando sean atendidas y generar hasta tres repeticiones antes de establecer una alerta como crítica pendiente.                                                                                                                                             | High                          | High                                         |
| US19      | Control de puerta mediante voz                         | La arquitectura debe permitir abrir y cerrar la puerta mediante voz, confirmar el resultado y mantener una condición segura ante bloqueos.                                                                                                                                                                                            | High                          | High                                         |
| US20      | Control de ventana mediante voz                        | La arquitectura debe permitir abrir y cerrar la ventana mediante voz, detener acciones ante bloqueos o estados desconocidos y alertar al cuidador.                                                                                                                                                                                    | High                          | High                                         |
| US21      | Control esencial sin Internet                          | La arquitectura debe permitir procesar localmente las acciones esenciales durante una interrupción de Internet, conservar eventos pendientes y sincronizarlos posteriormente sin duplicaciones.                                                                                                                                       | High                          | High                                         |
| TS-03     | Autenticación y emisión de tokens                      | La arquitectura debe disponer de servicios backend para autenticar usuarios, gestionar permisos y renovar sesiones mediante tokens de acceso y renovación.                                                                                                                                                                            | High                          | High                                         |
| US22      | Supervisión remota                                     | La arquitectura debe permitir al cuidador consultar remotamente el estado de dispositivos y eventos recientes, indicando cuando la información está desactualizada por pérdida de conexión.                                                                                                                                           | High                          | High                                         |
| US23      | Alertas escritas de rápida lectura                     | La arquitectura debe entregar al cuidador alertas escritas que identifiquen la persona, necesidad, prioridad y momento, manteniéndolas pendientes cuando no exista conectividad.                                                                                                                                                      | High                          | High                                         |
| AC-05     | Gestión de datos y telemetría                          | La arquitectura debe almacenar y gestionar adecuadamente los datos generados por sensores, dispositivos, comandos y eventos, considerando sus diferentes volúmenes, estructuras y frecuencias de generación.                                                                                                                          | High                          | High                                         |
| US24      | Confirmación y atención de alertas críticas            | La arquitectura debe gestionar confirmaciones de alertas críticas, detener repeticiones al ser atendidas y mantenerlas como pendientes críticas cuando no exista confirmación.                                                                                                                                                        | High                          | High                                         |
| US25      | Solicitud de auxilio mediante voz                      | La arquitectura debe permitir generar una alerta crítica mediante una expresión de voz reconocida, confirmar su envío y mantener la solicitud pendiente cuando ningún cuidador la confirme.                                                                                                                                           | High                          | High                                         |
| QAS-06    | Persistencia de telemetría                             | Ante el envío de telemetría desde un dispositivo IoT, el módulo de persistencia debe almacenar los registros sin afectar las operaciones transaccionales y de sincronización, con un tiempo de persistencia ≤ 1 s.                                                                                                                    | High                          | High                                         |
| QAS-08    | Integración con servicios externos                     | Ante una falla o indisponibilidad en la comunicación con un servicio externo, la interfaz de integraciones debe detectar la incompatibilidad y gestionar la interacción, manteniendo el 100% de las interfaces operativas con los formatos y protocolos establecidos.                                                                 | Medium                        | High                                         |
| QAS-09    | Continuidad ante servicios externos                    | Ante la detección de indisponibilidad de un servicio externo integrado, la interfaz de integraciones debe detectar oportunamente la falla sin afectar al sistema, manteniendo ejecutables el 100% de las acciones esenciales que no dependan del servicio afectado.                                                                   | Medium                        | High                                         |
| QAS-10    | Autenticación segura mediante tokens                   | Ante un inicio de sesión correcto del cuidador, IAM debe autenticarlo y emitir un token de acceso asociado a su rol con una vigencia máxima de 30 minutos.                                                                                                                                                                            | High                          | Medium                                       |
| QAS-04    | Seguridad de acciones autorizadas                      | Ante una acción realizada por un cuidador, IAM debe validar el token antes de autorizarla, rechazando el 100% de las acciones no autorizadas.                                                                                                                                                                                         | High                          | Medium                                       |
| QAS-11    | Protección de credenciales                             | Ante la creación de una cuenta, IAM debe aplicar derivación de clave a la contraseña antes de almacenarla, garantizando que el 100% de las contraseñas utilicen el mecanismo establecido.                                                                                                                                             | High                          | Medium                                       |
| QAS-12    | Sincronización rápida de cambios                       | Ante la recuperación de conectividad del dispositivo móvil con el servicio, el módulo de sincronización debe procesar y enviar los cambios locales pendientes, completando la sincronización en ≤ 1 s.                                                                                                                                | High                          | Medium                                       |
| QAS-14    | Asociación voz-acción                                  | Ante una solicitud de acción física, el módulo de control y comunicación debe activar la acción asociada a la frase clave, garantizando que el 100% de las acciones ejecutadas sean solicitadas mediante comandos de voz.                                                                                                             | High                          | Medium                                       |
| QAS-15    | Solicitud de asistencia                                | Ante la necesidad de asistencia de la persona con discapacidad, el módulo de control y comunicación debe detectar la solicitud, priorizarla y activar el flujo de comunicación en el 100% de los escenarios de llamada de asistencia.                                                                                                 | High                          | Medium                                       |
| QAS-16    | Interfaz de asistencia para cuidadores                 | Ante la recepción de una solicitud de asistencia, la aplicación cliente debe presentar la información de forma clara, estructurada y de fácil lectura, permitiendo identificar y responder a la solicitud en el 100% de las ocasiones.                                                                                                | High                          | Medium                                       |
| AC-06     | Mantenibilidad del modelo ML                           | La arquitectura debe permitir actualizar, evaluar y reemplazar el modelo de aprendizaje sin afectar innecesariamente al resto de componentes de la solución.                                                                                                                                                                          | Medium                        | High                                         |
| AC-10     | Escalabilidad del entorno IoT                          | La arquitectura debe permitir incorporar nuevos dispositivos, sensores, actuadores y funcionalidades sin requerir modificaciones extensas en los componentes existentes.                                                                                                                                                              | Medium                        | High                                         |
| AC-04     | Costo y disponibilidad de infraestructura              | Las decisiones arquitectónicas deben considerar los recursos económicos y tecnológicos disponibles para sensores, dispositivos Edge, servicios cloud y aplicaciones cliente.                                                                                                                                                          | High                          | Medium                                       |
| TS-01     | Registro y verificación de cuentas                     | La arquitectura debe proporcionar servicios para registrar cuentas y verificar el correo mediante un código antes de activar el acceso a la aplicación web.                                                                                                                                                                           | Medium                        | High                                         |
| TS-19     | Integración segura de medios de pago                   | La aplicación web debe integrar Stripe mediante un formulario seguro y autorización temporal, evitando que Alivia reciba o almacene datos sensibles de tarjetas.                                                                                                                                                                      | Medium                        | High                                         |
| TS-20     | Orquestación de pagos con Stripe                       | El backend debe integrar Stripe para crear preautorizaciones, capturar o liberar importes, gestionar errores y timeouts y evitar operaciones duplicadas mediante idempotencia.                                                                                                                                                        | Medium                        | High                                         |
| US35      | Trazabilidad de la operación                           | La arquitectura debe permitir consultar las operaciones realizadas sobre clientes, suscripciones, instalaciones y dispositivos, identificando acciones, responsables y momentos.                                                                                                                                                      | Medium                        | High                                         |
| TS-21     | Procesamiento de webhooks de Stripe                    | El backend debe disponer de un endpoint seguro para recibir eventos firmados de Stripe, validar su autenticidad, evitar duplicados y permitir reintentos ante errores temporales.                                                                                                                                                     | Medium                        | High                                         |
| TS-24     | Integración con SendGrid                               | El backend debe integrarse con SendGrid para enviar códigos de verificación y correos transaccionales, gestionando rechazos, errores, reintentos y protección de credenciales.                                                                                                                                                        | Medium                        | High                                         |
| US18      | Control de iluminación mediante voz                    | La arquitectura debe permitir que la persona con discapacidad controle la iluminación mediante comandos de voz, confirme el resultado y gestione fallas sin afectar otros dispositivos.                                                                                                                                               | High                          | Medium                                       |
| US30      | Consulta del estado de dispositivos                    | La arquitectura debe permitir consultar conexión, batería y funcionamiento de dispositivos, generando alertas ante niveles preventivos o pérdida de conexión.                                                                                                                                                                         | Medium                        | High                                         |
| TS-23     | Validación de direcciones con Google Maps              | El backend debe integrarse con Google Maps para validar y normalizar direcciones, gestionando direcciones ambiguas, zonas fuera de cobertura, indisponibilidad y protección de claves.                                                                                                                                                | Medium                        | High                                         |
| US32      | Mantenimiento y reemplazo de dispositivos              | La arquitectura debe registrar diagnóstico, mantenimiento y reemplazo de dispositivos, conservando trazabilidad y recuperando el servicio cuando corresponda.                                                                                                                                                                         | Medium                        | High                                         |
| US11      | Instalación y comprobación del servicio                | La solución debe permitir instalar, configurar y comprobar los dispositivos incluidos, registrando resultados satisfactorios o fallas antes de activar las funciones instaladas.                                                                                                                                                      | High                          | Medium                                       |
| TS-28     | Integración cliente con Cloudinary                     | Las aplicaciones web y móvil deben integrar Cloudinary mediante parámetros firmados para cargar fotografías, gestionar archivos inválidos, firmas vencidas y errores del proveedor.                                                                                                                                                   | Medium                        | High                                         |
| TS-29     | Administración de recursos en Cloudinary               | El backend debe autorizar, registrar y eliminar recursos almacenados en Cloudinary, manteniendo trazabilidad, control de permisos y protección de secretos.                                                                                                                                                                           | Medium                        | High                                         |
| TS-35     | Reconocimiento de voz en ambiente controlado           | El reconocimiento de voz debe calibrarse para un ambiente con ruido moderado, alcanzando una confianza superior al 75% en comandos pronunciados hasta 2 metros y descartando capturas con ruido excesivo.                                                                                                                             | High                          | Medium                                       |
| TS-34     | Hardware limitado a prototipo funcional                | El entregable físico debe limitarse a un prototipo funcional basado en placas de desarrollo ESP32/Raspberry Pi, sin requerir PCB comercial ni matricería industrial.                                                                                                                                                                  | Medium                        | Medium                                       |
| TS-09     | Registro y finalización de instalación                 | La arquitectura debe proporcionar servicios para registrar dispositivos, pruebas y conformidad de una instalación, evitando activar el servicio cuando existan pruebas incompletas o fallidas.                                                                                                                                        | Medium                        | Medium                                       |
| TS-30     | Uso de Spring Boot                                     | Los servicios backend deben construirse sobre Spring Boot y librerías de código abierto, permitiendo APIs REST mediante un servidor embebido sin costos de middleware propietario.                                                                                                                                                    | Medium                        | Medium                                       |
| TS-27     | Desarrollo móvil exclusivo para Android                | La aplicación móvil debe limitarse al ecosistema Android, generando únicamente APK/AAB compatibles con las versiones de SDK definidas y excluyendo dependencias de iOS.                                                                                                                                                               | Medium                        | Medium                                       |
| TS-06     | Preautorización de pago                                | El backend debe disponer de servicios para iniciar y consultar la preautorización de una contratación, gestionando retenciones temporales y evitando contrataciones duplicadas.                                                                                                                                                       | Low                           | Medium                                       |
| TS-07     | Captura o liberación del importe                       | El backend debe gestionar el resultado económico posterior a la evaluación técnica, capturando, ajustando o liberando el importe según el resultado de la evaluación.                                                                                                                                                                 | Low                           | Medium                                       |

El Backlog solo incluye los elementos que pueden afectar algunas de las decisiones importantes sobre la arquitectura de la solución. Para los stakeholders, los principales drivers son la disponibilidad, la seguridad, el rendimiento, la usabilidad y la confiabilidad ya que para cumplir con estos requerimientos es necesario establecer algunas decisiones arquitectónicas especiales, por ejemplo, la computación de borde, el failover para los errores de conectividad, la sincronización de datos, la autenticación y autorización, la integración con servicios de terceros, la persistencia diferenciada y el monitoreo de dispositivos y eventos. Lo mismo ocurre con las preocupaciones arquitectónicas que afectan las decisiones arquitectónicas y que fueron incluidas en el Backlog, las cuales incluyen la autonomía de la persona con discapacidad, la privacidad de los datos, la seguridad de las acciones físicas, la comunicación con el cuidador y la evolución del modelo de Aprendizaje Automático.

Por otro lado, las restricciones también son parte integral del Backlog ya que las tecnologías y condiciones como Android, Spring Boot, Azure, BLE, PostgreSQL, MongoDB, Python/Flask y el alcance del hardware restringen las alternativas disponibles para guiar el diseño de la arquitectura. En cuanto a las historias de usuario, solo se han incluido las que requieren de decisiones arquitectónicas, particularmente las relacionadas con la funcionalidad fuera de línea, el control de dispositivos, el monitoreo remoto, las alertas, la solicitud de ayuda, la trazabilidad y el manejo del estado de los dispositivos. Las historias de usuario que pueden ser manejadas dentro de los componentes existentes y sin tener que afectar la arquitectura del sistema no se consideran drivers de la arquitectura. Es por eso que la estructura del Backlog intenta incluir solamente aquellos aspectos que impactan la arquitectura del sistema y no toda la funcionalidad del producto.

### 4.1.5. Architectural Design Decisions

A continuación, se resume las decisiones tomadas por el equipo para el diseño de la arquitectura de software tras desarrollar el método de Attribute-Driven Design tomando en cuenta el Backlog de drivers arquitectónicos. De esta forma, se asociaron las decisiones a los drivers identificados para la solución tomando varios candidatos para evaluar el nivel de relación y satisfacción respecto del driver. Luego, para cada candidato, se registró un pro y un contra de modo que facilitó al análisis y la decisión final del patrón a usar para cada driver.

<table>
    <tr>
        <td colspan="2"></td>
        <th colspan="2">Pattern 1 — Seleccionado</th>
        <th colspan="2">Pattern 2 — Alternativa</th>
        <th colspan="2">Pattern 3 — Alternativa</th>
    </tr>
    <tr>
        <th>Driver ID</th>
        <th>Título de Driver</th>
        <td>Pro</td>
        <td>Con</td>
        <td>Pro</td>
        <td>Con</td>
        <td>Pro</td>
        <td>Con</td>
    </tr>
    <tr>
        <td>AD-QA-01</td>
        <td>Continuidad de las acciones esenciales ante pérdida de Wi-Fi</td>
        <td><strong>Edge Computing + control local</strong> — Permite ejecutar acciones esenciales sin depender de Internet y reduce la latencia. Además, se tomó como decisión incluir failover para preservar la continuidad del funcionamiento del sistema.</td>
        <td>Requiere procesamiento y lógica de control en el Edge.</td>
        <td><strong>Store-and-Forward</strong> — Conserva operaciones pendientes para ejecutarlas o sincronizarlas posteriormente.</td>
        <td>No garantiza por sí mismo la ejecución inmediata de acciones.</td>
        <td><strong>Failover Wi-Fi/BLE</strong> — Proporciona un canal alternativo de comunicación ante una falla.</td>
        <td>Incrementa la infraestructura, configuración y complejidad de comunicación.</td>
    </tr>
    <tr>
        <td>AD-QA-02</td>
        <td>Interpretación confiable de comandos de voz</td>
        <td><strong>Confidence Threshold + Abstención</strong> — Evita ejecutar acciones cuando la confianza está por debajo del umbral establecido.</td>
        <td>Requiere calibrar el umbral y gestionar comandos no reconocidos.</td>
        <td><strong>Fallback Model</strong> — Permite recurrir a un segundo modelo ante determinados fallos.</td>
        <td>Requiere entrenar, validar y mantener otro modelo.</td>
        <td><strong>Human-in-the-Loop</strong> — Permite intervención humana ante casos ambiguos.</td>
        <td>No siempre es viable para acciones inmediatas en el hogar.</td>
    </tr>
    <tr>
        <td>AD-QA-03</td>
        <td>Recuperación y sincronización después de una desconexión</td>
        <td><strong>Store-and-Forward</strong> — Conserva localmente los cambios hasta recuperar conectividad y evita pérdida de información.</td>
        <td>Requiere almacenamiento temporal y mecanismos de sincronización.</td>
        <td><strong>Retry con Backoff</strong> — Reduce intentos repetitivos durante una interrupción de comunicación.</td>
        <td>No garantiza la conservación de todos los cambios pendientes.</td>
        <td><strong>Idempotency Key</strong> — Evita duplicaciones cuando una operación es reenviada.</td>
        <td>No resuelve por sí sola el almacenamiento temporal de cambios.</td>
    </tr>
    <tr>
        <td>AD-QA-04</td>
        <td>Aislamiento ante fallos de servicios externos</td>
        <td><strong>Circuit Breaker</strong> — Evita llamadas repetitivas hacia un servicio externo que presenta fallas y protege al sistema interno.</td>
        <td>Requiere configurar estados, umbrales y políticas de recuperación.</td>
        <td><strong>Retry Controlado</strong> — Permite recuperar fallos temporales de comunicación.</td>
        <td>Puede aumentar la latencia si el servicio permanece caído.</td>
        <td><strong>Fallback</strong> — Permite continuar mediante una funcionalidad alternativa.</td>
        <td>Requiere definir y mantener comportamientos alternativos.</td>
    </tr>
    <tr>
        <td>AD-QA-05</td>
        <td>Respuesta rápida para la ejecución de acciones físicas</td>
        <td><strong>Control local en Edge</strong> — Reduce la dependencia de la red y permite procesar comandos cerca del actuador.</td>
        <td>Requiere capacidad computacional y lógica de control local.</td>
        <td><strong>Bounded Execution Time</strong> — Establece límites temporales para las operaciones.</td>
        <td>Controla el tiempo máximo, pero no reduce necesariamente la latencia.</td>
        <td><strong>Procesamiento en Cloud</strong> — Centraliza la capacidad de procesamiento y simplifica su administración.</td>
        <td>La comunicación con la nube introduce latencia y dependencia de conectividad.</td>
    </tr>
    <tr>
        <td>AD-QA-06</td>
        <td>Sincronización rápida de cambios pendientes</td>
        <td><strong>Procesamiento asíncrono</strong> — Permite sincronizar información sin bloquear las operaciones principales.</td>
        <td>Requiere controlar estados pendientes y errores.</td>
        <td><strong>Batch Processing</strong> — Agrupa múltiples cambios y reduce el número de comunicaciones.</td>
        <td>Puede aumentar el retraso la disponibilidad de los recursos.</td>
        <td><strong>Connection Pooling</strong> — Reduce el costo de establecer conexiones repetidamente.</td>
        <td>Aumenta la configuración y administración de conexiones.</td>
    </tr>
    <tr>
        <td>AD-QA-07</td>
        <td>Entrega oportuna de alertas críticas</td>
        <td><strong>Message Queue</strong> — Desacopla la generación y entrega de alertas y permite gestionar mensajes pendientes.</td>
        <td>Introduce infraestructura y administración adicional.</td>
        <td><strong>Priority Queue</strong> — Permite procesar primero las alertas de mayor criticidad.</td>
        <td>Requiere definir reglas de prioridad y mecanismos de gestión.</td>
        <td><strong>Comunicación síncrona</strong> — Permite implementar un flujo directo de solicitud y respuesta.</td>
        <td>Genera mayor acoplamiento y puede bloquear al emisor.</td>
    </tr>
    <tr>
        <td>AD-QA-08</td>
        <td>Persistencia de telemetría sin afectar operaciones transaccionales</td>
        <td><strong>Persistencia asíncrona</strong> — Evita que el almacenamiento de telemetría bloquee las operaciones críticas.</td>
        <td>Requiere controlar datos pendientes y posibles fallos de persistencia.</td>
        <td><strong>Buffer de telemetría</strong> — Absorbe temporalmente grandes cantidades de datos.</td>
        <td>Requiere controlar capacidad, saturación y recuperación.</td>
        <td><strong>Persistencia síncrona</strong> — Garantiza que el dato sea almacenado antes de continuar.</td>
        <td>Puede incrementar la latencia de las operaciones principales.</td>
    </tr>
    <tr>
        <td>AD-QA-09</td>
        <td>Protección de credenciales de usuarios</td>
        <td><strong>Password Hashing mediante KDF + Salt</strong> — Protege las contraseñas mediante una función resistente a ataques de fuerza bruta.</td>
        <td>Requiere seleccionar y configurar adecuadamente el KDF.</td>
        <td><strong>IAM centralizado</strong> — Centraliza autenticación, identidad y políticas de acceso.</td>
        <td>Introduce dependencia de un componente o servicio de identidad.</td>
        <td><strong>Cifrado reversible</strong> — Permite recuperar el valor original cuando es necesario.</td>
        <td>No es apropiado para almacenar contraseñas.</td>
    </tr>
    <tr>
        <td>AD-QA-10</td>
        <td>Autenticación segura y emisión de credenciales temporales</td>
        <td><strong>JWT con expiración</strong> — Permite emitir credenciales con tiempo de vida limitado.</td>
        <td>La revocación inmediata requiere mecanismos complementarios.</td>
        <td><strong>Access Token + Refresh Token</strong> — Permite mantener sesiones prolongadas sin renovar constantemente la autenticación.</td>
        <td>Aumenta la complejidad de gestión de tokens.</td>
        <td><strong>Sesiones server-side</strong> — Permite controlar centralmente las sesiones activas.</td>
        <td>Requiere mantener estado en el servidor.</td>
    </tr>
    <tr>
        <td>AD-QA-11</td>
        <td>Control de acceso según rol del cuidador</td>
        <td><strong>RBAC</strong> — Permite asociar permisos a roles definidos y controlar el acceso de manera estructurada.</td>
        <td>Requiere definir y mantener correctamente los roles.</td>
        <td><strong>Policy Enforcement Point</strong> — Centraliza la aplicación de políticas de autorización.</td>
        <td>Requiere definir una infraestructura específica de políticas.</td>
        <td><strong>Least Privilege</strong> — Limita cada usuario a los permisos estrictamente necesarios.</td>
        <td>Es un principio de seguridad y necesita complementarse con un mecanismo de autorización.</td>
    </tr>
    <tr>
        <td>AD-QA-12</td>
        <td>Interoperabilidad con servicios externos</td>
        <td><strong>Adapter</strong> — Aísla las interfaces externas y traduce sus estructuras al modelo interno.</td>
        <td>Introduce una capa adicional de adaptación.</td>
        <td><strong>Standard Protocol</strong> — Facilita la comunicación entre sistemas compatibles con estándares comunes.</td>
        <td>No resuelve por sí mismo diferencias semánticas entre sistemas.</td>
        <td><strong>Common Data Model</strong> — Establece una representación común para los datos intercambiados.</td>
        <td>Requiere acordar y mantener un modelo de datos común.</td>
    </tr>
    <tr>
        <td>AD-QA-13</td>
        <td>Aislamiento de fallos en integraciones externas</td>
        <td><strong>Anti-Corruption Layer</strong> — Protege el modelo interno frente a cambios o particularidades del sistema externo.</td>
        <td>Agrega una capa de traducción y mantenimiento.</td>
        <td><strong>Circuit Breaker</strong> — Evita que las llamadas a un servicio externo fallido se propaguen al sistema.</td>
        <td>No resuelve diferencias estructurales o semánticas.</td>
        <td><strong>Facade</strong> — Simplifica y centraliza el acceso a una integración.</td>
        <td>No necesariamente protege el modelo interno frente a cambios externos.</td>
    </tr>
    <tr>
        <td>AD-QA-14</td>
        <td>Evolución y mantenimiento del modelo de Machine Learning</td>
        <td><strong>Model Versioning</strong> — Permite identificar, comparar y recuperar versiones específicas del modelo. Además, se realiza una combinación con Rollback para volver a una versión estable.</td>
        <td>Requiere administrar versiones y metadatos.</td>
        <td><strong>Canary Deployment</strong> — Permite introducir una nueva versión gradualmente.</td>
        <td>Incrementa la complejidad del despliegue.</td>
        <td><strong>Rollback</strong> — Permite regresar rápidamente a una versión previamente validada.</td>
        <td>Necesita disponer de versiones anteriores correctamente gestionadas.</td>
    </tr>
    <tr>
        <td>AD-QA-15</td>
        <td>Confirmación de ejecución de acciones mediante voz</td>
        <td><strong>Voice Feedback</strong> — Informa directamente al usuario que la acción solicitada fue ejecutada.</td>
        <td>Requiere gestionar mensajes y respuestas de voz.</td>
        <td><strong>Visual Feedback</strong> — Presenta información sobre el resultado de la operación en la interfaz.</td>
        <td>Puede no ser accesible cuando el usuario no está observando la interfaz.</td>
        <td><strong>Haptic Feedback</strong> — Utiliza señales físicas para comunicar el resultado.</td>
        <td>Requiere hardware compatible.</td>
    </tr>
    <tr>
        <td>AD-QA-16</td>
        <td>Interacción mediante frases de voz asociadas a acciones</td>
        <td><strong>Intent Mapping</strong> — Relaciona las intenciones reconocidas con acciones específicas.</td>
        <td>Requiere mantener las relaciones entre intenciones y acciones.</td>
        <td><strong>Task Model</strong> — Representa las tareas que el usuario puede realizar.</td>
        <td>No resuelve por sí mismo la interpretación del lenguaje.</td>
        <td><strong>Support User Initiative</strong> — Permite que el usuario inicie espontáneamente una interacción.</td>
        <td>No garantiza que el comando sea interpretado correctamente.</td>
    </tr>
    <tr>
        <td>AD-QA-17</td>
        <td>Gestión de solicitudes de auxilio</td>
        <td><strong>Event-Driven Communication</strong> — Propaga solicitudes sin acoplar directamente al emisor y receptor.</td>
        <td>Requiere infraestructura y gestión de eventos.</td>
        <td><strong>Priority Queue</strong> — Permite atender primero las solicitudes de mayor criticidad.</td>
        <td>Requiere establecer criterios de prioridad.</td>
        <td><strong>Comunicación síncrona</strong> — Permite realizar comunicación directa entre componentes.</td>
        <td>Genera mayor acoplamiento y dependencia temporal.</td>
    </tr>
    <tr>
        <td>AD-QA-18</td>
        <td>Presentación clara de alertas al cuidador</td>
        <td><strong>Task-Oriented UI</strong> — Organiza la información de acuerdo con las acciones que debe realizar el cuidador.</td>
        <td>Requiere diseñar la interfaz considerando las tareas prioritarias.</td>
        <td><strong>Notification Prioritization</strong> — Ordena las alertas según su criticidad.</td>
        <td>No define por sí sola la estructura completa de la interfaz.</td>
        <td><strong>Support User Initiative</strong> — Permite al cuidador responder o interactuar cuando lo considere necesario.</td>
        <td>No garantiza una presentación clara y jerarquizada.</td>
    </tr>
    <tr>
        <td>AD-QA-19</td>
        <td>Trazabilidad de eventos y operaciones</td>
        <td><strong>Structured Logging</strong> — Registra eventos con atributos uniformes que facilitan búsqueda y análisis. Se toma en cuenta también la combinación con Correlation ID y logs estructurados (fecha, hora, severidad). </td>
        <td>Requiere definir una estructura de logs consistente.</td>
        <td><strong>Event Store</strong> — Conserva eventos para reconstruir operaciones.</td>
        <td>Introduce mayores requerimientos de almacenamiento.</td>
        <td><strong>Correlation ID</strong> — Relaciona eventos pertenecientes a una misma operación.</td>
        <td>No proporciona por sí mismo persistencia ni visualización.</td>
    </tr>
    <tr>
        <td>AD-QA-20</td>
        <td>Visualización del estado actual de dispositivos IoT</td>
        <td><strong>Device State Registry</strong> — Mantiene una representación centralizada del estado actual de los dispositivos.</td>
        <td>Requiere mantener actualizado el registro.</td>
        <td><strong>Heartbeat</strong> — Permite detectar periódicamente si un dispositivo continúa disponible.</td>
        <td>No representa necesariamente todos los estados funcionales.</td>
        <td><strong>Event Notification</strong> — Notifica inmediatamente los cambios de estado.</td>
        <td>Requiere mecanismos adicionales para obtener el estado actual.</td>
    </tr>
    <tr>
        <td>AD-AC-01</td>
        <td>Autonomía de la persona con discapacidad</td>
        <td><strong>Edge-First Architecture</strong> — Prioriza capacidades locales y reduce la dependencia de servicios externos.</td>
        <td>Requiere distribuir parte de la lógica hacia el Edge.</td>
        <td><strong>Offline-First</strong> — Diseña las funcionalidades considerando la ausencia de conectividad.</td>
        <td>Incrementa la complejidad de sincronización.</td>
        <td><strong>Cloud-First</strong> — Centraliza procesamiento y administración de recursos.</td>
        <td>Aumenta la dependencia de Internet.</td>
    </tr>
    <tr>
        <td>AD-AC-02</td>
        <td>Privacidad de información procesada en el Edge</td>
        <td><strong>Local Processing</strong> — Permite procesar información sensible dentro del entorno local mediante Flask, Python y una base de datos SQLite.</td>
        <td>Requiere capacidad de procesamiento local.</td>
        <td><strong>Data Minimization</strong> — Reduce la cantidad de información recopilada y almacenada.</td>
        <td>Requiere determinar qué datos son realmente necesarios.</td>
        <td><strong>Encryption in Transit</strong> — Protege los datos durante su transmisión.</td>
        <td>No evita que los datos tengan que salir del entorno local.</td>
    </tr>
    <tr>
        <td>AD-AC-03</td>
        <td>Seguridad ante errores del modelo de Machine Learning</td>
        <td><strong>Safe Default</strong> — Ante incertidumbre o fallo, adopta un comportamiento que evita acciones potencialmente peligrosas.</td>
        <td>Requiere definir explícitamente el comportamiento seguro para cada acción.</td>
        <td><strong>Confidence Threshold</strong> — Impide ejecutar comandos con confianza inferior al umbral.</td>
        <td>Requiere calibración adecuada del umbral.</td>
        <td><strong>Human-in-the-Loop</strong> — Permite validar manualmente situaciones ambiguas.</td>
        <td>Puede introducir demoras y depender de disponibilidad humana.</td>
    </tr>
    <tr>
        <td>AD-AC-04</td>
        <td>Escalabilidad del entorno IoT</td>
        <td><strong>Gateway Pattern</strong> — Centraliza comunicación y administración de múltiples dispositivos IoT.</td>
        <td>El gateway puede convertirse en un punto adicional de dependencia.</td>
        <td><strong>Device Registry</strong> — Facilita registrar, identificar y administrar dispositivos.</td>
        <td>No resuelve por sí solo la comunicación entre dispositivos.</td>
        <td><strong>Event-Driven Architecture</strong> — Desacopla productores y consumidores de eventos.</td>
        <td>Incrementa la complejidad operacional.</td>
    </tr>
    <tr>
        <td>AD-AC-05</td>
        <td>Gestión de datos y telemetría</td>
        <td><strong>Polyglot Persistence</strong> — Permite utilizar PostgreSQL para transacciones y MongoDB para telemetría.</td>
        <td>Requiere administrar más de una tecnología de persistencia.</td>
        <td><strong>Data Pipeline</strong> — Facilita transportar y transformar grandes volúmenes de telemetría.</td>
        <td>Introduce componentes adicionales.</td>
        <td><strong>Schema Evolution</strong> — Permite adaptar las estructuras de datos a nuevas necesidades.</td>
        <td>No define por sí misma dónde ni cómo se almacenarán los datos.</td>
    </tr>
    <tr>
        <td>AD-C-17</td>
        <td>Spring Boot como framework backend sin costo de licenciamiento</td>
        <td><strong>Monolito modular Spring Boot</strong> — Cumple directamente la restricción tecnológica y proporciona soporte para APIs backend.</td>
        <td>Requiere experiencia en el ecosistema Java/Spring.</td>
        <td><strong>Quarkus</strong> — Ofrece buen rendimiento y bajo consumo de recursos.</td>
        <td>No corresponde al framework establecido para el backend.</td>
        <td><strong>Node.js</strong> — Permite desarrollar APIs rápidamente mediante JavaScript/TypeScript.</td>
        <td>Implicaría modificar el stack tecnológico establecido.</td>
    </tr>
    <tr>
        <td>AD-C-20</td>
        <td>Operación offline y cobertura Bluetooth para actuadores</td>
        <td><strong>Edge + Bluetooth Local</strong> — Permite controlar actuadores localmente sin conexión a Internet.</td>
        <td>Requiere administrar comunicación y emparejamiento Bluetooth.</td>
        <td><strong>Wi-Fi Local</strong> — Permite conectar múltiples dispositivos dentro de la red doméstica.</td>
        <td>Puede depender de la disponibilidad de la red Wi-Fi.</td>
        <td><strong>Gateway IoT</strong> — Centraliza la comunicación con los dispositivos físicos.</td>
        <td>Introduce un componente adicional que debe mantenerse operativo.</td>
    </tr>
    <tr>
        <td>AD-C-21</td>
        <td>Hardware limitado a un prototipo funcional IoT</td>
        <td><strong>Arquitectura modular IoT</strong> — Permite desarrollar el prototipo manteniendo interfaces para futuras ampliaciones.</td>
        <td>Requiere definir interfaces y responsabilidades desde etapas tempranas.</td>
        <td><strong>Arquitectura monolítica IoT</strong> — Reduce la cantidad inicial de componentes.</td>
        <td>Dificulta la sustitución y evolución de componentes.</td>
        <td><strong>Hardware heterogéneo</strong> — Permite experimentar con diferentes dispositivos y tecnologías.</td>
        <td>Aumenta la complejidad de integración y pruebas.</td>
    </tr>
    <tr>
        <td>AD-C-22</td>
        <td>Reconocimiento de voz calibrado para un espacio acústicamente controlado</td>
        <td><strong>Modelo de voz optimizado localmente</strong> — Permite ajustar el reconocimiento a las condiciones acústicas previstas.</td>
        <td>Puede perder precisión fuera del entorno para el cual fue calibrado.</td>
        <td><strong>Modelo generalista</strong> — Puede adaptarse a una mayor variedad de ambientes.</td>
        <td>Puede requerir más recursos computacionales.</td>
        <td><strong>Cancelación de ruido</strong> — Mejora la calidad de la señal de audio antes del reconocimiento.</td>
        <td>Introduce procesamiento adicional y puede requerir calibración.</td>
    </tr>
    <tr>
        <td>AD-C-23</td>
        <td>Persistencia transaccional relacional en PostgreSQL</td>
        <td><strong>PostgreSQL</strong> — Cumple la restricción y proporciona soporte para consistencia y transacciones relacionales.</td>
        <td>Requiere modelado y administración de estructuras relacionales.</td>
        <td><strong>MySQL</strong> — Ofrece capacidades relacionales y transaccionales maduras.</td>
        <td>No corresponde a la tecnología definida para la solución.</td>
        <td><strong>MongoDB</strong> — Proporciona flexibilidad para estructuras de datos variables.</td>
        <td>No es la alternativa establecida para operaciones transaccionales relacionales.</td>
    </tr>
    <tr>
        <td>AD-C-24</td>
        <td>Persistencia de telemetría y datos no estructurados en MongoDB</td>
        <td><strong>MongoDB</strong> — Se adapta a estructuras variables y datos de telemetría generados por dispositivos IoT.</td>
        <td>Requiere definir adecuadamente índices y estrategias de almacenamiento.</td>
        <td><strong>PostgreSQL JSONB</strong> — Permite almacenar datos semiestructurados dentro de la misma tecnología relacional.</td>
        <td>Reduce la cantidad de tecnologías de persistencia.</td>
        <td><strong>Time-Series Database</strong> — Está optimizada para datos asociados temporalmente.</td>
        <td>Introduce una tecnología adicional al ecosistema.</td>
    </tr>
    <tr>
        <td>AD-C-25</td>
        <td>Reconocimiento local de comandos de voz mediante Python/Flask</td>
        <td><strong>Microservicio Python/Flask en Edge</strong> — Permite encapsular el modelo y ejecutarlo localmente cerca de la fuente de datos.</td>
        <td>Agrega un servicio independiente que debe desplegarse y mantenerse.</td>
        <td><strong>Integración directa en Spring Boot</strong> — Reduce la cantidad de servicios independientes.</td>
        <td>Mezcla responsabilidades y tecnologías dentro del backend.</td>
        <td><strong>Servicio cloud de reconocimiento</strong> — Reduce los recursos computacionales requeridos localmente.</td>
        <td>Depende de Internet y contradice el requisito de procesamiento local.</td>
    </tr>
</table>

### 4.1.6. Quality Attribute Scenario Refinements

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 1</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>Pérdida o degradación de la conexión Wi-Fi con el dispositivo IoT durante una operación normal.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Lograr que el 100% de las personas discapacitadas que no cuenten con Internet o experimenten una caída de la red sigan utilizando el sistema para completar sus actividades diarias.<br><br>Incrementar en 70% la proporción de actividades básicas del hogar que pueda realizar la persona discapacitada sin requerir asistencia de terceros.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Disponibilidad, Confiabilidad y Rendimiento.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Se pierde o degrada la conexión Wi-Fi necesaria para comunicarse con los dispositivos IoT.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Red Wi-Fi o infraestructura de conectividad externa.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal del sistema en una vivienda, con ausencia temporal de conectividad Wi-Fi o Internet.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Módulo Edge de control y comunicación, dispositivos IoT y enlace Bluetooth Low Energy.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema detecta la pérdida de conectividad Wi-Fi y cambia a comunicación local mediante BLE para continuar ejecutando las acciones esenciales.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>La conmutación hacia BLE debe completarse en un máximo de 500 ms y las acciones esenciales deben permanecer disponibles durante la pérdida de conectividad externa.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Cómo se detectará la pérdida de conectividad? ¿Qué acciones se consideran esenciales durante una interrupción? ¿Qué información debe permanecer disponible localmente?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>Se debe definir el mecanismo de detección de falla, la estrategia de conmutación Wi-Fi/BLE y la sincronización del estado local con la nube después de recuperar la conexión.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 2</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>Recuperación de la conexión del dispositivo móvil o servicio después de una desconexión temporal.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Lograr que el 100% de las personas discapacitadas que no cuenten con Internet o experimenten una caída de la red sigan utilizando el sistema para completar sus actividades diarias.<br><br>Reducir en 60% el tiempo promedio requerido para que la persona discapacitada pueda completar una actividad básica del hogar.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Disponibilidad, Rendimiento y Confiabilidad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Se recupera la conexión entre el dispositivo móvil y el servicio en la nube después de una interrupción temporal.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Infraestructura de conectividad y dispositivo móvil.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal posterior a una pérdida temporal de conectividad, con cambios locales pendientes de sincronización.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Módulo de sincronización del dispositivo móvil y servicio backend.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema detecta la reconexión, recupera los cambios locales pendientes y los sincroniza con el servicio en la nube sin perder ni duplicar información.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>La sincronización debe completarse en un máximo de 5 segundos, sin pérdida ni duplicación de datos.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Cómo se identificarán los cambios pendientes? ¿Cómo se resolverán conflictos entre información local y remota? ¿Cómo se garantizará la idempotencia de las operaciones?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La arquitectura requiere persistencia temporal local, identificación de cambios, control de duplicados y una estrategia para resolver conflictos durante la sincronización.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 3</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>Un servicio externo integrado presenta una falla, indisponibilidad o respuesta inválida durante una operación normal.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Lograr que el 100% de las personas discapacitadas que no cuenten con Internet o experimenten una caída de la red sigan utilizando el sistema para completar sus actividades diarias.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Disponibilidad, Interoperabilidad y Seguridad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Un servicio externo deja de responder, excede el tiempo de espera o devuelve una respuesta inválida.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Servicio externo integrado con la solución.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal con una dependencia externa temporalmente indisponible.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Interfaz de integración y componente encargado de consumir el servicio externo.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema detecta la falla, evita que esta se propague hacia otros componentes y rechaza o deriva la operación afectada según la estrategia definida.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de las acciones esenciales que no dependan del servicio afectado deben permanecer disponibles.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Qué servicios externos son críticos? ¿Qué operaciones pueden continuar sin ellos? ¿Cuándo debe reintentarse una solicitud y cuándo debe aplicarse un mecanismo alternativo?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>Las dependencias externas pueden convertirse en puntos únicos de falla si no se aíslan mediante mecanismos de detección, reintento controlado y fallback.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 4</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>La persona con discapacidad solicita mediante voz la ejecución de una acción física sobre un dispositivo del hogar.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Reducir en 60% el tiempo promedio requerido para que la persona discapacitada pueda completar una actividad básica del hogar.<br><br>Incrementar en 70% la proporción de actividades básicas del hogar que pueda realizar sin requerir asistencia de terceros.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Rendimiento y Usabilidad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>La persona emite un comando de voz válido para ejecutar una acción física.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Persona con discapacidad motora.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal del sistema con conectividad local disponible.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Modelo de ML, módulo Edge de control y comunicación y actuador IoT.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema interpreta el comando y delega la acción al dispositivo físico correspondiente.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>La delegación de la acción debe completarse en un máximo de 1,5 segundos desde la recepción del comando válido.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿El límite de 1,5 segundos incluye únicamente la delegación o también la activación física? ¿Qué componente aporta mayor latencia al flujo de ejecución?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>Una dependencia innecesaria de servicios cloud puede incrementar la latencia; por ello, debe determinarse qué procesamiento puede realizarse localmente.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 5</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>Después de recuperar la conectividad, el sistema procesa los cambios almacenados localmente y los envía al backend.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Reducir en 60% el tiempo promedio requerido para completar una actividad básica del hogar.<br><br>Lograr continuidad del sistema durante interrupciones de conectividad.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Rendimiento, Disponibilidad y Confiabilidad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>El dispositivo recupera la conectividad y dispone de operaciones locales pendientes de sincronización.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Módulo de conectividad y almacenamiento local.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Reconexión después de una interrupción temporal.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Módulo de sincronización, almacenamiento local y backend.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema procesa y envía los cambios pendientes de manera asíncrona sin bloquear las operaciones principales.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El procesamiento y envío de cambios pendientes debe completarse en un máximo de 1 segundo para el volumen definido de operaciones.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Cuántos cambios pendientes deben procesarse dentro del límite? ¿El procesamiento debe ejecutarse en paralelo? ¿Cómo se evita bloquear operaciones transaccionales?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La sincronización puede competir por recursos con las operaciones normales si no se desacopla mediante procesamiento asíncrono.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 6</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>El sistema detecta un evento crítico que requiere notificación a un cuidador.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Reducir en 65% el número de intervenciones de familiares o cuidadores requeridas.<br><br>Reducir en 75% la cantidad de tareas rutinarias que familiares o cuidadores deben realizar directamente en representación de la persona discapacitada.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Rendimiento, Disponibilidad y Usabilidad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Se detecta un evento crítico que requiere la atención del cuidador.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Módulo de detección de eventos de la solución.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal con disponibilidad del canal de comunicación externo.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Módulo de alertas, cola de mensajes y servicio externo de notificaciones.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema genera una alerta priorizada y la entrega al servicio externo de notificaciones para su distribución al cuidador.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>La entrega al servicio externo debe completarse en un máximo de 2 segundos desde la generación del evento.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Qué eventos deben considerarse críticos? ¿Cómo se priorizan las alertas? ¿Qué ocurre si el servicio externo no está disponible?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>El mecanismo de notificación debe identificar prioridad de los mensajes para evitar pérdida de eventos críticos.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 7</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>Un nuevo usuario registra una cuenta proporcionando una contraseña.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Garantizar la protección de las cuentas utilizadas para la supervisión y coordinación del cuidado.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Seguridad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>El usuario proporciona una contraseña durante el registro.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Usuario que registra una nueva cuenta.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Proceso normal de registro de usuarios.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Módulo IAM y almacenamiento de credenciales.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema procesa la contraseña mediante una función de derivación de claves resistente a ataques de fuerza bruta y almacena únicamente el resultado correspondiente.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de las contraseñas debe almacenarse mediante el mecanismo definido y ninguna contraseña debe conservarse en texto plano.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Qué algoritmo y parámetros se utilizarán? ¿Cómo se gestionarán los valores salt? ¿Dónde se almacenarán los parámetros de seguridad?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La selección y configuración de la función de derivación de claves afecta directamente al diseño del componente de autenticación y persistencia.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 8</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>Un cuidador proporciona credenciales válidas para acceder a la plataforma.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Permitir la supervisión y coordinación remota del cuidado mediante un acceso controlado.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Seguridad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Solicitud de inicio de sesión con credenciales válidas.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Cuidador de una persona con discapacidad motora.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal de la plataforma.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Módulo IAM y servicio de autenticación.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema autentica al cuidador y emite un token temporal asociado a su identidad y permisos.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El token debe tener una vigencia máxima de 30 minutos y permitir únicamente el acceso correspondiente al rol autorizado.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Qué información debe contener el token? ¿Cómo se revocará antes de su expiración? ¿Cómo se gestionará su renovación?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La arquitectura debe diferenciar autenticación, emisión de credenciales y autorización para limitar la exposición de los recursos.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 9</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>Un cuidador autenticado intenta ejecutar una acción o acceder a un recurso de la plataforma.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Permitir que los cuidadores gestionen las actividades correspondientes a sus responsabilidades sin acceder a recursos no autorizados.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Seguridad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Solicitud de acceso o ejecución de una acción sobre un recurso protegido.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Cuidador autenticado.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal de los servicios protegidos.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Módulo IAM y servicios que exponen recursos protegidos.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema valida el token y los permisos asociados al rol antes de permitir la operación solicitada.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de las solicitudes no autorizadas deben ser rechazadas y deben existir 0 acciones no autorizadas ejecutadas exitosamente.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Qué roles existirán? ¿Qué recursos puede consultar o modificar cada rol? ¿Dónde se aplicará la política de autorización?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La autorización debe aplicarse consistentemente para evitar diferencias de seguridad entre los distintos servicios de la solución.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 10</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>La solución necesita intercambiar información con servicios externos para completar una funcionalidad.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Mantener la capacidad de integrar servicios externos sin comprometer la continuidad de las funciones esenciales del sistema.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Interoperabilidad, Modificabilidad y Disponibilidad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Un componente interno solicita o envía información a un servicio externo.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Componente interno de la solución.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal con disponibilidad del servicio externo.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Adaptador o interfaz de integración con el servicio externo.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El adaptador transforma y transmite la información utilizando el protocolo y formato requerido por el servicio externo.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de las integraciones deben utilizar interfaces y formatos definidos que permitan intercambiar correctamente la información requerida.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Qué protocolos y formatos utilizará cada integración? ¿Cómo se aislarán los cambios del proveedor externo? ¿Cómo se gestionarán versiones incompatibles?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>Las dependencias directas con proveedores externos pueden incrementar el acoplamiento y dificultar la sustitución o evolución de servicios.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 11</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>Una integración externa presenta una respuesta inválida o deja de estar disponible durante una operación.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Lograr continuidad de las funciones esenciales ante fallos de servicios externos.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Interoperabilidad, Disponibilidad y Modificabilidad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>La integración recibe un timeout, error de comunicación o respuesta incompatible.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Servicio externo.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal con indisponibilidad o comportamiento inesperado del servicio externo.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Adaptador de integración y componente consumidor.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema aísla la falla del servicio externo y evita que el error se propague hacia componentes internos no relacionados.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de los fallos de la integración deben quedar contenidos en el límite definido para dicha dependencia.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Qué componente será responsable de detectar y aislar el fallo? ¿Qué comportamiento alternativo se ejecutará? ¿Cuándo se permitirá nuevamente la comunicación?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>Se requiere desacoplar las dependencias externas y controlar la propagación de errores mediante mecanismos de aislamiento.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 12</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>El modelo de Machine Learning utilizado para interpretar comandos requiere una actualización debido a cambios en datos, desempeño o necesidades funcionales.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Incrementar en 70% la proporción de actividades básicas del hogar que pueda realizar la persona discapacitada sin requerir asistencia de terceros.<br><br>Incrementar en 60% el nivel de autonomía percibida por las personas discapacitadas.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Confiabilidad, Modificabilidad y Mantenibilidad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Se dispone de una nueva versión del modelo de Machine Learning.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Proceso de entrenamiento y mantenimiento del modelo ML.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Entorno de mantenimiento y actualización del sistema.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Modelo ML desplegado en el servicio de inferencia Edge.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema registra la nueva versión, permite validarla y sustituir la versión activa de manera controlada.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>Cada versión desplegada debe estar identificada y asociada a su configuración y métricas de validación correspondientes.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Cómo se identificará cada versión? ¿Qué criterios deben cumplirse antes del despliegue? ¿Cómo se recuperará una versión anterior?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La evolución del modelo requiere mecanismos de versionado, validación y recuperación que eviten sustituir una versión funcional por otra degradada.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 13</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>La persona con discapacidad solicita una acción física y necesita conocer mediante voz si esta fue ejecutada correctamente.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Incrementar en 60% el nivel de autonomía percibida por las personas discapacitadas.<br><br>Incrementar en 70% la proporción de actividades básicas realizadas sin asistencia.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Usabilidad y Confiabilidad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Se recibe y ejecuta correctamente un comando de voz válido.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Persona con discapacidad motora.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal del sistema dentro de la vivienda.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Módulo de control, actuador y mecanismo de salida de voz.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema proporciona una confirmación audible que informa el resultado de la acción solicitada.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de las acciones ejecutadas correctamente deben generar una confirmación mediante voz.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿La confirmación debe indicar solamente que la orden fue recibida o que la acción física terminó correctamente? ¿Cómo se comunicarán los errores?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La confirmación debe basarse en el resultado real de la acción y no únicamente en la recepción del comando.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 14</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>La persona con discapacidad utiliza una frase de voz para solicitar una acción del sistema.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Incrementar en 70% la proporción de actividades básicas del hogar que pueda realizar la persona discapacitada sin requerir asistencia de terceros.<br><br>Incrementar en 60% el nivel de autonomía percibida.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Usabilidad, Confiabilidad y Rendimiento.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>El usuario pronuncia una frase clave asociada a una acción disponible.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Persona con discapacidad motora.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal dentro de un espacio acústicamente controlado.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Servicio de reconocimiento de voz y componente de mapeo de intenciones.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema identifica la intención asociada a la frase y genera el comando correspondiente.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de las categorías esenciales definidas debe contar con una frase válida asociada a una acción.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Qué frases se consideran válidas? ¿Cómo se gestionarán variaciones de pronunciación? ¿Cómo se diferenciarán frases similares con intenciones distintas?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>El diseño debe limitar la ambigüedad de las frases y establecer reglas de mapeo entre intención, comando y acción física.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 15</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>La persona con discapacidad necesita asistencia y solicita auxilio mediante un comando de voz.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Reducir en 65% el número de intervenciones de familiares o cuidadores requeridas.<br><br>Reducir en 75% la cantidad de tareas rutinarias que familiares o cuidadores deben realizar directamente.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Usabilidad, Disponibilidad y Rendimiento.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>La persona emite un comando de voz correspondiente a una solicitud de auxilio.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Persona con discapacidad motora.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal dentro de la vivienda.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Modelo de ML, módulo de comunicación y servicio de alertas.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema identifica la solicitud, genera una alerta prioritaria y activa el flujo de comunicación con el cuidador correspondiente.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de los escenarios de solicitud de auxilio definidos deben activar correctamente el flujo de comunicación correspondiente.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Cómo se diferenciará una solicitud de auxilio de una orden normal? ¿Qué prioridad tendrá? ¿Qué sucede si el cuidador no responde?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La solicitud de auxilio debe tener un flujo diferenciado y priorizado para evitar que sea tratada como una operación ordinaria.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 16</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>El cuidador recibe una solicitud de asistencia generada por la persona con discapacidad.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Reducir en 65% el número de intervenciones de familiares o cuidadores requeridas.<br><br>Reducir en 75% la cantidad de tareas rutinarias que familiares o cuidadores deben realizar directamente en representación de la persona discapacitada.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Usabilidad y Rendimiento.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>El cuidador recibe una alerta relacionada con una solicitud de asistencia.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Sistema de alertas generado por la persona con discapacidad.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal de la aplicación móvil del cuidador.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Aplicación móvil del cuidador y componente de presentación de alertas.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>La aplicación presenta la alerta de forma clara, legible y estructurada, permitiendo al cuidador identificar la situación y responder.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de las alertas recibidas correctamente deben presentar la información necesaria para identificar y responder a la solicitud.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Qué información debe mostrarse primero? ¿Cómo se diferenciarán las alertas críticas de las informativas? ¿Qué acciones podrá realizar el cuidador directamente desde la alerta?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La interfaz debe priorizar la información necesaria para la toma de acción sin sobrecargar al cuidador con información secundaria.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 17</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>Se produce un evento o cambio relevante dentro de la operación del sistema.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Reducir en 65% el número de intervenciones de familiares o cuidadores requeridas mediante una mejor supervisión del sistema.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Observabilidad, Confiabilidad y Seguridad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Se genera un evento interno relacionado con un dispositivo, usuario, comando, alerta o cambio de estado.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Dispositivos IoT y componentes internos de la solución.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal o durante la ocurrencia de una condición excepcional.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Mecanismo de logging estructurado y almacenamiento de eventos.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema registra el evento con información suficiente para reconstruir y consultar la operación realizada.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de los eventos relevantes debe registrar fecha, hora, dispositivo, severidad y resultado de la operación.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Qué eventos requieren trazabilidad? ¿Qué información mínima debe almacenarse? ¿Cómo se relacionarán eventos generados por distintos componentes?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La solución necesita una estructura de eventos consistente para relacionar operaciones distribuidas y facilitar la supervisión y diagnóstico.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="3" align="left">Scenario Refinement for Scenario 18</th>
    </tr>
    <tr>
        <th colspan="2" align="left">Scenario(s)</th>
        <td>Se produce un cambio de estado en un dispositivo IoT y el cuidador necesita conocer su condición actual.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Business Goals</th>
        <td>Reducir en 65% el número de intervenciones de familiares o cuidadores requeridas.<br><br>Reducir en 75% la cantidad de tareas rutinarias que familiares o cuidadores deben realizar directamente.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Relevant Quality Attributes</th>
        <td>Observabilidad, Disponibilidad y Usabilidad.</td>
    </tr>
    <tr>
        <th rowspan="6" align="left">Scenario Components</th>
        <th align="left">Stimulus</th>
        <td>Un dispositivo IoT cambia de estado operativo o deja de reportar información.</td>
    </tr>
    <tr>
        <th align="left">Stimulus Source</th>
        <td>Dispositivo IoT o mecanismo de monitoreo de conectividad.</td>
    </tr>
    <tr>
        <th align="left">Environment</th>
        <td>Operación normal, incluyendo posibles interrupciones temporales de comunicación.</td>
    </tr>
    <tr>
        <th align="left">Artifact (If known)</th>
        <td>Registro de estado de dispositivos y aplicación de supervisión del cuidador.</td>
    </tr>
    <tr>
        <th align="left">Response</th>
        <td>El sistema actualiza el estado del dispositivo y permite visualizar si se encuentra operativo, en falla o temporalmente no disponible.</td>
    </tr>
    <tr>
        <th align="left">Response Measure</th>
        <td>El 100% de los cambios de estado detectados debe reflejarse en el registro correspondiente y notificarse cuando la condición requiera atención.</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Questions</th>
        <td>¿Cómo se determinará que un dispositivo continúa operativo cuando está temporalmente desconectado? ¿Cuál será el intervalo máximo permitido para considerar un estado como vigente?</td>
    </tr>
    <tr>
        <th colspan="2" align="left">Issues</th>
        <td>La arquitectura debe distinguir entre estado actual, último estado conocido y estado desconocido para evitar presentar información desactualizada como si fuera actual.</td>
    </tr>
</table>

### 4.1.7. Failure Matrix

La matriz de fallas (_Failure Matrix_) consolida el análisis preventivo de los posibles modos de falla identificados en la arquitectura estratégica de Alivia, abarcando desde la capa física IoT y los nodos Edge en el hogar hasta el backend en Microsoft Azure, las bases de datos y los servicios externos integrados. Para cada escenario se especifica su causa potencial, el impacto sobre la autonomía y seguridad de la persona asistida, el nivel de criticidad, el mecanismo de detección y la estrategia de mitigación o recuperación derivada de las tácticas y decisiones arquitectónicas definidas.

<table>
    <tr>
        <th>ID</th>
        <th>Componente / Capa</th>
        <th>Modo de Falla</th>
        <th>Causa Potencial</th>
        <th>Impacto en el Sistema</th>
        <th>Criticidad</th>
        <th>Mecanismo de Detección</th>
        <th>Mitigación y Recuperación (Táctica / Decisión ADD)</th>
    </tr>
    <tr>
        <td>FM-01</td>
        <td>Edge de Micrófono y Modelo ML (Python / Flask)</td>
        <td>Comando de voz no reconocido, interpretación ambigua o baja confianza en la inferencia (&lt; 75 %).</td>
        <td>Ruido ambiental elevado (SNR &lt; 15 dB), distancia superior a 2 metros, variaciones de pronunciación o error al inicializar el modelo local.</td>
        <td>Riesgo de ejecutar una acción física no deseada (como abrir puertas o ventanas) o impedir la interacción por voz del usuario.</td>
        <td>Alta</td>
        <td>Evaluación del puntaje de confianza (&lt; 75 %), validación de muestra de audio y registro de error en logs locales del Edge.</td>
        <td><strong>Confidence Threshold + Safe Default &amp; Abstention</strong> (<code>AD-QA-02</code>, <code>AD-AC-03</code>, <code>TS-49</code>): abstenerse de accionar dispositivos físicos, solicitar repetición mediante <em>Voice Feedback</em> (<code>AD-QA-15</code>) y aislar fallos del modelo sin bloquear el servicio Flask.</td>
    </tr>
    <tr>
        <td>FM-02</td>
        <td>Conectividad Local y Message Broker (Wi-Fi / MQTT)</td>
        <td>Pérdida o degradación de la red Wi-Fi doméstica o indisponibilidad temporal del broker de mensajería local.</td>
        <td>Falla o reinicio del router del hogar, interferencia electromagnética o caída momentánea del proceso local del broker.</td>
        <td>Interrupción en la transmisión de comandos hacia los actuadores, comprometiendo el límite de latencia (≤ 1,5 s) y la continuidad operativa.</td>
        <td>Alta</td>
        <td>Ausencia de confirmación (ACK) en la ventana definida o pérdida de <em>Heartbeat</em> entre el nodo Edge y los módulos ESP32.</td>
        <td><strong>Failover Wi-Fi → BLE + Edge Computing</strong> (<code>AD-QA-01</code>, <code>TS-33</code>): conmutar automáticamente al canal directo Bluetooth Low Energy en rango doméstico (8–10 m) en ≤ 2,5 s, manteniendo el 100 % de acciones esenciales offline con reintentos controlados.</td>
    </tr>
    <tr>
        <td>FM-03</td>
        <td>Hardware IoT y Actuadores (ESP32, puertas, ventanas, luces)</td>
        <td>Bloqueo físico del actuador, agotamiento de batería o falta de respuesta tras enviar una orden.</td>
        <td>Obstrucción mecánica en puerta o ventana, corte de suministro eléctrico, descarga de batería o salida de cobertura BLE.</td>
        <td>Riesgo para la integridad física del usuario e inconsistencia entre el estado real del dispositivo y la vista de supervisión del cuidador.</td>
        <td>Crítica</td>
        <td>Supervisión periódica por <em>Heartbeat</em> (<code>AD-QA-20</code>), lectura de nivel de batería y verificación obligatoria de confirmación del actuador.</td>
        <td><strong>Safe Default + Device State Registry</strong> (<code>US19</code>, <code>US20</code>, <code>AD-AC-03</code>): detener inmediatamente la maniobra ante bloqueo o estado desconocido, conservar el último estado conocido en SQLite local y generar una alerta preventiva o crítica al cuidador.</td>
    </tr>
    <tr>
        <td>FM-04</td>
        <td>Conectividad Cloud y Módulo de Sincronización (Edge / App Móvil)</td>
        <td>Interrupción temporal o prolongada de Internet entre la vivienda o el móvil y la API en la nube.</td>
        <td>Caída del proveedor de Internet (ISP), pérdida de datos móviles del cuidador o indisponibilidad temporal de red externa.</td>
        <td>Imposibilidad de actualizar el estado remoto en tiempo real y riesgo de pérdida o duplicación de eventos al reconectar.</td>
        <td>Alta</td>
        <td>Errores de conexión HTTPS hacia la API central y comparación de la marca temporal de última sincronización.</td>
        <td><strong>Store-and-Forward + Idempotency Key</strong> (<code>AD-QA-03</code>, <code>QAS-02</code>): almacenar eventos localmente en SQLite (Edge y móvil), continuar la operación local sin Internet, advertir al cuidador que la vista puede estar desactualizada y sincronizar en ≤ 5 s con <em>Retry con Backoff</em> sin duplicar registros.</td>
    </tr>
    <tr>
        <td>FM-05</td>
        <td>Evolución y Despliegue de Software y Modelos ML (Edge / Cloud)</td>
        <td>Degradación de precisión tras actualizar el modelo de voz o regresión funcional por un despliegue defectuoso.</td>
        <td>Despliegue de un modelo ML no calibrado para el ambiente acústico del hogar o inconsistencias de configuración entre staging y producción.</td>
        <td>Incremento de comandos rechazados o falsos positivos en el hogar, o interrupción del servicio tras una liberación.</td>
        <td>Media</td>
        <td>Pruebas automatizadas de regresión acústica (precisión &lt; 85 % / 90–95 %) y monitoreo de errores post-despliegue.</td>
        <td><strong>Model Versioning + Rollback + IaC</strong> (<code>AD-QA-14</code>): versionar modelos ML con capacidad de reversión inmediata a la última versión estable y estandarizar despliegues reproducibles mediante Terraform, imágenes en Azure Container Registry y flujos de GitHub Actions.</td>
    </tr>
</table>

A partir de esta matriz, cada modo de falla crítico queda cubierto por al menos una táctica arquitectónica y un mecanismo de detección verificable, lo que permite profundizar en el diseño estratégico guiado por el dominio (DDD) en la siguiente sección asegurando la resiliencia, privacidad y autonomía operativa de Alivia.

## 4.2. Strategic-Level Domain-Driven Design (DDD)

En esta sección se aborda el enfoque de Strategic-Level Domain-Driven Design (DDD), el cual permite definir una visión global del sistema a partir de la identificación y organización de los distintos dominios del negocio. A través de este enfoque, el equipo establece los bounded contexts, delimita responsabilidades y analiza las relaciones entre las diferentes áreas funcionales.

### 4.2.1. Design-Level Eventstorming

En esta sección se presenta el Design-Level Event Storming, técnica utilizada para detallar el comportamiento del sistema mediante la identificación de eventos, comandos, actores, políticas, modelos de lectura, sistemas externos y agregados. Este enfoque permite profundizar en los bounded contexts definidos previamente y comprender con mayor precisión las interacciones dentro del dominio.

A partir del Big Picture EventStorming, el equipo identificó los siguientes pain points distribuidos en los distintos flujos del negocio. Estos puntos de fricción representan situaciones sin resolver en la operación actual y constituyeron el punto de partida para el diseño detallado del sistema:

**Flujo de registro y autenticación de cuenta:**

- **"¿La autenticación de dos pasos es obligatoria?"**: Existía ambigüedad sobre si el segundo factor de verificación debía exigirse a todos los cuidadores o solo en ciertos casos. Este pain point evidenció la necesidad de modelar explícitamente el flujo de validación del segundo factor como parte del inicio de sesión.

**Flujo de contratación y pago:**

- **"Tras 'Preautorización de pago rechazada', ¿existe un evento de reintento o de notificación al usuario, o el flujo termina ahí sin salida?"**: No estaba definido el proceso a seguir cuando el proveedor de pagos rechaza la retención temporal del importe, dejando al cliente sin una vía clara para continuar la contratación.
- **"¿Qué pasa si el cliente rechaza la adaptación propuesta?"**: El flujo de adaptación del plan tras una evaluación técnica parcialmente viable no contemplaba el escenario en que el cliente decide no aceptar el nuevo plan ofrecido.

**Flujo de operación sin Internet:**

- **"Si se genera una alerta de auxilio, ¿el cuidador podrá visualizarla?"**: No estaba resuelto cómo se garantiza la entrega de una alerta crítica generada durante una interrupción de conectividad, un escenario especialmente sensible dado que la solución exige respuesta inmediata ante solicitudes de auxilio.
- **"¿Qué pasa si se pierde la conexión por mucho tiempo?"**: El flujo de sincronización no definía un comportamiento ante interrupciones prolongadas, más allá del reintento estándar contemplado para restablecer la comunicación.

**Flujo de rutinas y medicación:**

- **"¿El recordatorio de medicamento debe coincidir con el horario exacto del medicamento?"**: No estaba definido si el recordatorio se dispara en el mismo instante de la toma programada o con cierta antelación, lo cual afecta directamente el diseño del comando de programación de rutinas.

**Flujo de mantenimiento y soporte técnico:**

- **"¿Para quién es este informe técnico (cliente, startup, auditoría)?"**: El destinatario y nivel de detalle del informe técnico generado tras una evaluación no estaba definido, lo cual condiciona qué información debe exponer el modelo de lectura correspondiente.

**Flujo de alertas y notificaciones:**

- **"¿Qué convierte una notificación en una alerta pendiente crítica?"**: No existía un criterio explícito sobre el umbral o condición que escala una notificación regular a una alerta pendiente crítica, más allá del ciclo de repeticiones ya definido.
- **"¿Qué pasa si el cuidador no responde la notificación a tiempo?"**: El flujo de escalamiento no contemplaba una acción posterior una vez agotado el ciclo de reintentos.

**Flujo de control por voz:**

- **"¿Si no reconoce la captura, se notifica al cuidador o el flujo simplemente termina ahí?"**: Ante un comando de voz no reconocido, no estaba definido si el sistema debía escalar la situación al cuidador o limitarse a solicitar la repetición del comando a la persona asistida.

**Flujo de evaluación técnica e instalación:**

- **"¿Cuál es el criterio para dar un veredicto de la viabilidad de la vivienda?"**: El umbral técnico exacto que determina si una vivienda es viable, parcialmente viable o no viable no estaba explícito más allá de la compatibilidad general de dispositivos.
- **"¿Qué pasa cuando una vivienda se declara no viable?"**: No estaba resuelto si el cliente puede volver a solicitar una evaluación en el futuro o si el proceso de contratación queda cerrado definitivamente.
- **"¿Qué significa exactamente 'parcialmente viable'?"**: No estaba claro si este veredicto implica excluir ciertos dispositivos del plan o si habilita una instalación reducida sujeta a una futura ampliación.

Estos pain points del Big Picture evidenciaron las principales brechas operativas del negocio de Alivia y orientaron las decisiones de diseño del sistema. Aquellos directamente relacionados con la autonomía de la persona con discapacidad motora severa, el control confiable de dispositivos IoT mediante voz, la continuidad ante fallas de conectividad y la comunicación oportuna con el cuidador fueron priorizados en el Design-Level EventStorming, ya que constituyen el núcleo de valor de la solución Alivia. Los pain points relacionados con reglas comerciales o administrativas internas (como el destinatario final de un informe técnico o el criterio exacto para una vivienda parcialmente viable) fueron registrados como contexto del problema pero se resolvieron a nivel de política y modelo de lectura, sin requerir un rediseño estructural de los bounded contexts definidos.

A partir de este análisis, el equipo avanzó con la construcción del modelo detallado identificando los siguientes pain points específicos para resolver dentro del Design-Level:

- **"¿La autenticación de dos pasos es obligatoria?"**: Resuelto mediante el modelado del comando Validar segundo factor dentro del flujo de inicio de sesión en IAM.
- **"¿Qué pasa si se pierde la conexión por mucho tiempo?"**: Resuelto estableciendo una política de conservación local de eventos y su sincronización diferida en el bounded context de Operación Offline / Edge.
- **"¿Si no reconoce la captura, se notifica al cuidador o el flujo simplemente termina ahí?"**: Resuelto mediante una política de reintento de captura y el evento Comando de voz no reconocido en Control por Voz.
- **"¿Qué convierte una notificación en una alerta pendiente crítica?"**: Resuelto mediante la política de escalamiento automático tras el ciclo de repeticiones en el bounded context de Alertas y Notificaciones.
- **"¿Cuál es el criterio para dar un veredicto de la viabilidad de la vivienda?"**: Resuelto mediante el modelo de lectura de compatibilidad de dispositivos que el técnico consulta antes de emitir su dictamen, en el bounded context de Evaluación Técnica e Instalación.

Con estos pain points identificados y priorizados, el equipo avanzó con la construcción del modelo completo siguiendo los nueve pasos del Design-Level Event Storming.

Con el fin de mantener la consistencia y facilitar la interpretación del modelo, el equipo definió una convención de colores para los post-its utilizados:

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/9e4DRat.png" alt="event-storming-color-convention" width="500px">
</div>

Con el fin de mantener la consistencia y facilitar la interpretación del modelo, el equipo definió una convención de colores para los post-its utilizados durante la tercera fase del Design-Level Event Storming. Esta convención permitió identificar de manera visual los distintos elementos del dominio, tales como eventos, comandos, actores, políticas, modelos de lectura y sistemas externos, facilitando la comprensión de las relaciones y flujos dentro del sistema.

#### Paso 1: Eventos(Event)

El primer paso consistió en la identificación de los eventos de dominio del sistema. Un evento de dominio representa un hecho relevante que ya ocurrió dentro del negocio y se expresa en tiempo pasado. En esta técnica los eventos se representan con tarjetas de color naranja.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/YOlPY5L.png" alt="event storming paso 1 event">
</div>

En la imagen se ve la sesión de identificación de eventos, donde las tarjetas naranjas aparecen distribuidas en columnas sin un orden cronológico, agrupadas según el flujo del negocio al que pertenecen. Se distinguen eventos de identidad y acceso (`Cuenta creada`, `Sesión iniciada`, `Segundo factor de autenticación validado`), de suscripción y pago (`Plan seleccionado`, `Cobro confirmado`, `Cobro rechazado`, `Suscripción activada`), de evaluación e instalación (`Vivienda declarada viable`, `Instalación completada`, `Dispositivo registrado`), de control por voz (`Comando de voz capturado`, `Luz encendida`, `Puerta abierta`, `Solicitud de auxilio pronunciada`), de cuidado (`Cuidador principal asignado`, `Turno de cuidado creado`, `Rutina de alimentación programada`), de alertas (`Alerta enviada`, `Alerta cerrada`, `Prioridad de alerta asignada`, `Historial de alertas actualizado`), de rutinas de cuidado (`Rutina creada`, `Rutina completada`, `Rutina eliminada`, `Rutina de higiene programada`, `Rutina de movilización programada`), de dispositivos (`Nivel de batería actualizado`, `Estado del dispositivo actualizado`, `Dispositivos reservados`, `Dispositivo clasificado`) y de telemetría y sincronización (`Batería baja detectada`, `Falla del micrófono registrada`, `Conexión a Internet perdida`, `Evento almacenado localmente`, `Pérdida de comunicación detectada`, `Sincronización completada`).

#### Paso 2: Líneas de tiempo(Timelines)

El segundo paso consistió en organizar los eventos de dominio dentro de líneas de tiempo por cada bounded context del sistema. El objetivo fue establecer el orden cronológico natural en que los hechos ocurren dentro de cada flujo.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/wBNStYI.png" alt="event storming paso 2 time-line">
</div>

En la imagen se ven cuatro líneas de tiempo. La de registro de cuenta de IAM recorre `Datos de contacto registrados` → `Consentimiento de tratamiento de datos registrado` → `Correo de verificación enviado` → `Correo verificado` → `Persona asistida registrada` → `Cuenta creada`. La de inicio y cierre de sesión de IAM recorre `Credenciales validadas` → `Segundo factor de autenticación validado` → `Sesión iniciada` → `Sesión cerrada`, con las derivaciones `Acceso rechazado` y `Código de verificación vencido`, además del flujo `Recuperación de contraseña solicitada` → `Contraseña restablecida`. La de Perfiles recorre `Datos personales ingresados` → `Foto agregada` → `Perfil de usuario creado` → `Perfil actualizado`. La de Pagos y Suscripciones recorre `Planes comparados` → `Subscripción seleccionada` → `Datos bancarios ingresados` → `Importe autorizado temporalmente`, con las derivaciones `Preautorización de pago rechazada` y `Verificación de viabilidad`, y se bifurca en `Cobro confirmado` → `Cuenta habilitada` / `Suscripción activada`, o `Cobro rechazado` → `Importe retenido liberado` → `Monto devuelto`, además de `Adaptación del plan propuesta` → `Plan adaptado aceptado`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/AtOEH0r.png" alt="event storming paso 2 time-line">
</div>

En la imagen se ven seis líneas de tiempo. La de gestión del negocio recorre `Negocio registrado` → `Información del negocio actualizada`. La de administración recorre `Administrador registrado` → `Información del administrador actualizada`. La de gestión de empleados incluye `Empleado despedido`, `Acceso revocado`, `Empleado suspendido` y el flujo `Empleado registrado` → `Cuenta creada` → `Información del empleado actualizada`. La de evaluación técnica recorre `Evaluación técnica solicitada` → `Visita técnica programada` → `Técnico asignado` → `Instalación eléctrica evaluada` → `Compatibilidad de dispositivos determinada`, bifurcándose en `Vivienda declarada viable` o `Vivienda declarada parcialmente viable`. Una línea breve registra `Datos personales registrados` → `Cuidador principal asignado`. Finalmente, la línea de instalación recorre `Instalación programada` → `Instalación iniciada` → `Dispositivos instalados` → `Dispositivo registrado` → `Dispositivo asignado a la vivienda` → `Instalación completada`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/tAqxSI6.png" alt="event storming paso 2 time-line">
</div>

En la imagen se ven varias líneas de tiempo. La de contratos de cuidadores incluye `Contrato creado`, `Contrato renovado`, `Contrato culminado` y `Contrato suspendido`. La de invitación y vinculación de cuidadores incluye `Invitación enviada`, `Familiar registrado`, `Labores de cuidado asignadas`, `Información actualizada`, `Labor de cuidado creada`, `Labor asignada a cuidador`, y el flujo `Responsabilidades de cuidador asignadas` → `Cuidador invitado` → `Correo enviado`, que deriva en `Invitación aceptada` → `Cuidador adicional vinculado` o en `Invitación rechazada`. La de incidencias técnicas recorre `Alerta técnica generada` → `Incidencia de soporte creada` → `Mantenimiento programado` → `Diagnóstico técnico realizado` → `Dispositivo reparado` → `Servicio restablecido`, junto con la línea del informe técnico `Evidencias técnicas registradas` → `Informe técnico generado` → `Evaluación técnica completada`. Por último, se registra `Dispositivo objetivo identificado` → `Dispositivo clasificado`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/FeA7oFq.png" alt="event storming paso 2 time-line">
</div>

En la imagen se ve la línea de tiempo de gestión de turnos de cuidadores: `Cuidador creado`, `Turno asignado`, `Horario creado`, `Reviso sus asignaciones`, `Cumplió sus asignaciones`, `Cuidador desvinculado` y `Cuidador principal reemplazado`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/jwxHtx6.png" alt="event storming paso 2 time-line">
</div>

En la imagen se ve la línea de tiempo de Comunicaciones/Notificaciones. El flujo principal recorre `Notificación generada` → `Notificación enviada al cuidador principal` → `Prioridad de notificación asignada`. A partir de ahí, `Notificación atendida` conduce a `Notificación confirmada por el cuidador` → `Notificación cerrada` → `Historial de notificaciones actualizado`, mientras que la falta de atención deriva en `Notificación repetida`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/4TASs79.png" alt="event storming paso 2 time-line">
</div>

En la imagen se ven varias líneas de tiempo. La de sincronización recorre `Conexión a Internet perdida` → `Pérdida de comunicación detectada` → `Evento almacenado localmente` y, al recuperar la red, `Conexión restablecida` → `Sincronización iniciada` → `Eventos sincronizados` → `Sincronización completada`. La de Analíticas registra `Métricas obtenidas`, `Venta concluida` y `Telemetría obtenida`. La de control por voz recorre `Comando de voz capturado` → `Comando de voz procesado` → `Dispositivo objetivo identificado` → `Acción confirmada por voz`, de donde se derivan el flujo de emergencia `Solicitud de auxilio pronunciada` → `Solicitud de auxilio reconocida` y las acciones sobre la vivienda (`Ventana cerrada`, `Ventana abierta`, `Puerta abierta`, `Puerta cerrada`, `Luz encendida`, `Luz apagada`).

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/TAxlQCQ.png" alt="event storming paso 2 time-line">
</div>

En la imagen se ven las líneas de tiempo de Telemetría y de gestión de dispositivos de Activos/Bienes. La de telemetría registra las fallas detectadas (`Falla de puerta registrada`, `Falla de iluminación registrada`, `Falla del micrófono registrada`, `Batería baja detectada`, `Falla de ventana registrada`), que convergen en `Estado del dispositivo actualizado` → `Estado del dispositivo informado`, junto con las derivaciones `Dispositivo desconectado` y `Comando de voz no reconocido`. La de gestión de dispositivos incluye `Credenciales de autorización por dispositivo ingresado` → `Dispositivo asignado a casa`; `Dispositivo seleccionado` → `Dispositivo entrenado con voz del discapacitado` → `Configuración confirmada`; y `Dispositivo desasignado de la casa` → `Telemetría del dispositivo desactivada`.

#### Paso 3: Puntos de dolor(Pain Points)

El tercer paso incorporó la identificación de los pain points dentro de los flujos ya organizados. Los pain points se representan con tarjetas en forma de rombo de color morado y señalan fricciones, dudas o decisiones de diseño pendientes que el equipo detectó al revisar las líneas de tiempo.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/tBXFsYi.png" alt="event storming paso 3 pain-point">
</div>

En esta captura se observan los flujos de registro de cuenta e inicio de sesión de IAM, junto con los eventos de asignación de rol y acceso. El pain point aparece bajo `Segundo factor de autenticación validado` y cuestiona si la autenticación de dos pasos es obligatoria.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/uEvCCRS.png" alt="event storming paso 3 pain-point">
</div>

En esta captura se observa la línea de tiempo de Pagos y Suscripciones con dos pain points. El primero aparece tras `Preautorización de pago rechazada` y cuestiona si existe un evento de reintento o de notificación al usuario, o si el flujo termina sin salida. El segundo aparece tras `Adaptación del plan propuesta` y plantea qué ocurre si el cliente rechaza la adaptación.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/sKc3DEk.png" alt="event storming paso 3 pain-point">
</div>

En esta captura se presenta el flujo de operación sin conexión con dos pain points. El primero, ubicado bajo `Pérdida de comunicación detectada`, cuestiona si el cuidador podrá visualizar una alerta de auxilio generada sin conexión. El segundo, bajo `Evento almacenado localmente`, plantea qué sucede si la conexión se pierde por mucho tiempo.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/6VVsydk.png" alt="event storming paso 3 pain-point">
</div>

En esta captura se observa el flujo de Perfiles, que va de `Datos personales ingresados` a `Perfil actualizado` e incluye la recuperación de contraseña. En este flujo no se identificaron pain points.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/ujGKige.png" alt="event storming paso 3 pain-point">
</div>

En esta captura se presenta el flujo de control por voz en Activos/Bienes. El pain point aparece tras `Comando de voz no reconocido` y cuestiona si se reintenta la captura, se notifica al cuidador o el flujo simplemente termina.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/O2VHBgS.png" alt="event storming paso 3 pain-point">
</div>

En esta captura se muestran los flujos de invitación de cuidadores. En el segundo, el pain point aparece junto a `Cuidador adicional vinculado`, `Cuidador desvinculado` y `Cuidador principal reemplazado`, y plantea qué ocurre con las responsabilidades del cuidador desvinculado.

<div style="display: flex; align-items: center;">
<img src="https://imgur.com/71INAkG.png" alt="event storming paso 3 pain-point">

</div>

En esta captura se presentan los flujos de incidencia técnica y de notificaciones con tres pain points. En la incidencia, uno cuestiona para quién es el informe técnico. En las notificaciones, uno cuestiona qué convierte una notificación en una alerta pendiente crítica y otro qué pasa si el cuidador no responde a tiempo.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/atJJjej.png" alt="event storming paso 3 pain-point">
</div>

En esta captura se observa el flujo de evaluación e instalación con tres pain points. Uno cuestiona el criterio para el veredicto de viabilidad de la vivienda, otro qué pasa cuando se declara no viable, y otro qué significa que sea parcialmente viable y que la contratación no se cancele.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/qCpVkr3.png" alt="event storming paso 3 pain-point">
</div>

En esta captura se muestra el flujo de telemetría, desde `Dispositivo objetivo identificado` hasta `Estado del dispositivo informado`. En este flujo no se identificaron pain points.

Se identificaron catorce pain points distribuidos en los bounded contexts con mayor ambigüedad de diseño. Cada uno señala una decisión pendiente que deberá resolverse durante el Design-Level EventStorming:

- **"¿La autenticación de dos pasos es obligatoria?"** en IAM. Cuestiona si el `Segundo factor de autenticación validado` es un paso obligatorio dentro del flujo de inicio de sesión o si depende del rol o de la configuración del usuario.
- **"¿Qué pasa con las responsabilidades del cuidador desvinculado?"** en Profiles. Plantea qué ocurre con las tareas y responsabilidades asignadas cuando se produce `Cuidador desvinculado` o `Cuidador principal reemplazado`.
- **"Tras 'Preautorización de pago rechazada', ¿existe un evento de reintento o de notificación al usuario, o el flujo termina ahí sin salida?"** en Payment and Subscriptions. Identifica que el flujo de contratación carece de un camino de recuperación cuando la preautorización es rechazada.
- **"¿Qué pasa si el cliente rechaza la adaptación propuesta?"** en Payment and Subscriptions. Señala la ausencia de un evento alternativo posterior a `Adaptación del plan propuesta` cuando el cliente no acepta los cambios.
- **"¿Cuál es el criterio para dar un veredicto de la viabilidad de la vivienda?"** en Gestión de operaciones técnicas. Cuestiona qué reglas determinan que la vivienda sea declarada viable, parcialmente viable o no viable tras `Compatibilidad de dispositivos determinada`.
- **"¿Qué pasa cuando la vivienda se declara no viable?"** en Gestión de operaciones técnicas. Plantea el destino del proceso de contratación, en particular su relación con la liberación del importe retenido.
- **"¿Qué será parcialmente viable, qué significa que la contratación no se cancela?"** en Gestión de operaciones técnicas. Busca aclarar qué implica una vivienda parcialmente viable y cómo continúa la contratación en ese escenario.
- **"¿Para quién es este informe (cliente, startup, Resolum, auditoría)?"** en Gestión de operaciones técnicas. Define el destinatario del `Informe técnico generado` y, con ello, su contenido y nivel de detalle.
- **"¿Qué convierte una notificación en una alerta pendiente crítica?"** en Communications. Cuestiona la regla que determina cuándo una notificación pasa a `Notificación marcada pendiente crítica`.
- **"¿Qué pasa si el cuidador no responde la notificación a tiempo?"** en Communications. Plantea el comportamiento esperado ante la falta de confirmación, relacionado con `Notificación repetida` y con la `Confirmación de notificación duplicada`.
- **"¿Se reintenta la captura, se notifica al cuidador, o el flujo simplemente termina ahí?"** en Activos/Bienes. Identifica la falta de un camino de salida tras `Comando de voz no reconocido`.
- **"¿Cómo se registra un medicamento indicado, sin recomendar cambios de dosis?"** en Asistencia Médica. Cuestiona cómo se modela `Medicamento previamente indicado registrado` respetando que el sistema solo coordina la administración y no modifica el tratamiento.
- **"Si se genera una alerta de auxilio, ¿el cuidador podrá visualizar la alerta?"** en Tracking. Señala el riesgo de que, sin conexión, la alerta generada no llegue al cuidador.
- **"¿Qué pasa si se pierde la conexión por mucho tiempo?"** en Tracking. Plantea los límites del almacenamiento local y de la sincronización posterior tras una desconexión prolongada.

#### Paso 4: Puntos de inflexión(Pivotal Points)

El cuarto paso incorporó la identificación de los pivotal points, representados como líneas verticales dentro de los flujos de cada bounded context. Estos puntos señalan los momentos de transición más relevantes en el recorrido del sistema, donde el flujo cambia de fase, de resultado o de responsabilidad.

<div style="display: flex; align-items: center;">
    <img src="https://imgur.com/WBeWOtK.png" alt="event storming paso 4 pivotal-point">
</div>

En esta captura se observan los flujos de registro de cuenta e inicio de sesión de IAM. El pivotal point se ubica en `Cuenta creada`, que marca el cambio entre el flujo de registro (`Datos de contacto registrados`, `Consentimiento de tratamiento de datos registrado`, `Correo verificado`, `Correo de verificación enviado` y `Persona asistida registrada`) y el flujo de autenticación (`Credenciales validadas`, `Segundo factor de autenticación validado`, `Sesión iniciada`, `Acceso rechazado` y `Código de verificación vencido`).

<div style="display: flex; align-items: center;">
<img src="https://imgur.com/t9X2CPd.png" alt="event storming paso 4 pivotal-point">

</div>

En esta captura se muestra el flujo de Pagos y Suscripciones. El pivotal point se ubica en `Cuenta habilitada`, que marca el cierre del proceso de contratación tras `Cobro confirmado` y `Suscripción activada`, o tras `Plan adaptado aceptado`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/xtwQ1Qb.png" alt="event storming paso 4 pivotal-point">
</div>

En esta captura se observa el flujo de operación sin conexión de Seguimiento, desde `Conexión a Internet perdida` hasta `Sincronización completada`. El flujo avanza de forma continua, sin un pivotal point que cambie de fase o de responsabilidad.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/PSL7IhR.png" alt="event storming paso 4 pivotal-point">
</div>

En esta captura se muestran el flujo de ajuste del plan y el de registro y recuperación de acceso. Ambos avanzan de forma continua, sin pivotal points.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/kXkMbYh.png" alt="event storming paso 4 pivotal-point">
</div>

En esta captura se presenta el flujo de Perfiles, desde `Datos personales ingresados` hasta `Perfil actualizado`, junto con la recuperación de contraseña. Ambos avanzan de forma continua, sin pivotal points.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/TsFZx8b.png" alt="event storming paso 4 pivotal-point">
</div>

En esta captura se observa el flujo de control por voz de Activos/Bienes. Se bifurca en resultados alternativos, como `Comando de voz no reconocido` o las acciones sobre puertas, ventanas y luces, sin un pivotal point que cambie de contexto o de responsabilidad.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/krM3qaY.png" alt="event storming paso 4 pivotal-point">
</div>

En esta captura se muestran los flujos de incidencia técnica y de notificaciones. Ambos avanzan de forma continua o se bifurcan en resultados alternativos, sin pivotal points.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/PHaWX3h.png" alt="event storming paso 4 pivotal-point">
</div>

En esta captura se observa el flujo de evaluación e instalación de Gestión de operaciones técnicas. La evaluación se bifurca en `Vivienda declarada no viable`, `Vivienda declarada viable` y `Vivienda declarada parcialmente viable`, sin un pivotal point que separe responsabilidades.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/7nWp3NY.png" alt="event storming paso 4 pivotal-point">
</div>

En esta captura se muestra el flujo de telemetría de Seguimiento, desde `Dispositivo objetivo identificado` y `Dispositivo clasificado` hasta `Estado del dispositivo actualizado` y `Estado del dispositivo informado`, pasando por las fallas de puerta, iluminación, micrófono y ventana y la batería baja. El flujo se abre en múltiples condiciones detectadas que convergen en un mismo resultado, sin un pivotal point que cambie de fase o de responsabilidad.

El equipo reconoció pivotal points en los siguientes momentos:

- En **Gestión de Identidad y Acceso (IAM)**, la creación de la cuenta (`Cuenta creada`) marca el cambio entre el flujo de registro, protagonizado por un visitante, y los flujos de autenticación y asignación de acceso, protagonizados por un usuario ya registrado. Este evento representa el cambio de actor y de intención dentro del contexto.
- En **Pagos y Suscripciones**, la habilitación de la cuenta (`Cuenta habilitada`) marca el cierre del proceso de contratación. A partir de este punto, el cliente deja de ser un prospecto en proceso de pago y pasa a contar con una suscripción activa y operativa.
- En **Asistencia Médica**, la transición hacia `Asignación completada`, `Asignación vencida` y `Asignación eliminada` marca el cierre del ciclo de vida de una asignación. Es el momento en que el resultado de la atención queda definido y deja de estar pendiente para el cuidador.

En los contextos de **Perfiles**, **Seguimiento**, **Comunicaciones**, **Activos/Bienes** y **Gestión de operaciones técnicas** no se marcaron pivotal points en las capturas, ya que sus flujos mantienen una secuencia continua o se bifurcan en resultados alternativos (por ejemplo, la viabilidad de la vivienda o el reconocimiento del comando de voz) sin un cambio de contexto o de responsabilidad que justificara una separación explícita.

#### Paso 5: Comandos(Comandos)

El quinto paso consistió en identificar los comandos del sistema. Un comando representa la intención de un actor de provocar un cambio de estado en el dominio. Los comandos se representan con tarjetas de color azul y se ubican antes del evento de dominio que producen.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/zeIyPsA.png" alt="event storming paso 5 comandos">
</div>

En esta captura se observan los flujos de registro de cuenta e inicio de sesión de IAM. El comando Registrar cuenta da inicio a la secuencia `Datos de contacto registrados`, `Consentimiento de tratamiento de datos registrado`, `Correo verificado`, `Correo de verificación enviado`, `Persona asistida registrada` y `Cuenta creada`. El comando Iniciar sesión da inicio a `Credenciales validadas` y `Segundo factor de autenticación validado`, que derivan en `Sesión iniciada`, `Acceso rechazado` o `Código de verificación vencido`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/OGea3to.png" alt="event storming paso 5 comandos">
</div>

En esta captura se muestra el flujo de contratación de suscripción de Pagos y Suscripciones. El comando Contratar suscripción precede a `Plan comparado`, `Plan seleccionado` y `Cuenta bancaria seleccionada`, mientras que el comando Confirmar contratación precede a los resultados del pago: `Cobro confirmado`, `Suscripción activada` y `Cuenta habilitada`, o `Cobro rechazado` e `Importe retenido liberado`, además de la adaptación del plan propuesta.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/LqsadhC.png" alt="event storming paso 5 comandos">
</div>

En esta captura se presenta el flujo de ajuste del plan. El comando Ajustar plan produce los eventos `Plan e importes ajustados` y `Cambios aceptados`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/eC8HB1W.png" alt="event storming paso 5 comandos">
</div>

En esta captura se observa el flujo de operación sin conexión de Seguimiento. El comando Operar sin conexión precede a `Conexión a Internet perdida` y da lugar a la detección de la pérdida de comunicación, el almacenamiento local del evento, el restablecimiento de la conexión y la sincronización de los eventos.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/KFR1sp2.png" alt="event storming paso 5 comandos">
</div>

En esta captura se muestran tres flujos de IAM. El comando Registrar y recuperar acceso precede a `Correo ingresado`, `Contraseña ingresada`, `Correo de bienvenida enviado` y `Cuenta creada`, con la derivación `Correo de recuperación enviado`. El comando Asignar rol y acceso produce `Rol asignado`, `Empleado creado` y `Acceso asignado`. Los comandos Invitar cuidador y Gestionar cuidador dan lugar al flujo de invitación (`Responsabilidades de cuidador asignadas`, `Cuidador invitado`, `Correo enviado`, `Invitación aceptada` o `Invitación rechazada`) y a la gestión posterior (`Cuidador adicional vinculado`, `Cuidador desvinculado` y `Cuidador principal reemplazado`).

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/yht1GXF.png" alt="event storming paso 5 comandos">
</div>

En esta captura se presentan los flujos de Perfiles. El comando Crear perfil de usuario precede a `Datos personales ingresados`, `Perfil de usuario creado`, `Cuidador principal asignado`, `Preferencias de comunicación registradas` y `Perfil actualizado`. El comando Recuperar contraseña produce `Recuperación de contraseña solicitada` y `Contraseña restablecida`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/N2MiPbJ.png" alt="event storming paso 5 comandos">
</div>

En esta captura se observa el flujo de Asistencia Médica. Los comandos Crear horario, Crear asignación y Programar rutina producen `Horario creado`, `Asignación programada` y `Rutina creada`, seguidos de `Cuidador asignado` y las rutinas de alimentación, medicamento e higiene. El comando Gestionar asignaciones da lugar a `Superposición de turnos detectada`, `Medicamento previamente indicado registrado` y `Asignación marcada como pendiente`, que concluyen en `Asignación completada`, `Asignación vencida` o `Asignación eliminada`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/Rusp0oC.png" alt="event storming paso 5 comandos">
</div>

En esta captura se muestra el flujo de control por voz de Activos/Bienes. El comando Emitir comando de voz precede a `Comando de voz capturado`, `Comando de voz procesado`, `Dispositivo objetivo identificado` y `Acción confirmada por voz`, con la derivación `Comando de voz no reconocido`. El comando Accionar dispositivo por voz se asocia a `Dispositivo desconectado` y a las acciones resultantes sobre ventanas, puertas y luces, además de la solicitud de auxilio.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/Wk76dnC.png" alt="event storming paso 5 comandos">
</div>

En esta captura se presentan los flujos de incidencia técnica y de notificaciones. El comando Atender incidencia técnica precede a `Alerta técnica generada`, `Incidencia de soporte creada`, `Mantenimiento programado`, `Diagnóstico técnico realizado`, `Dispositivo reparado` y `Servicio restablecido`, y el comando Generar informe técnico produce `Evidencias técnicas registradas`, `Informe técnico generado` y `Evaluación técnica completada`. En las notificaciones, el comando Generar notificación da lugar a `Alerta generada`, `Recordatorio generado`, `Notificación enviada al cuidador principal` y `Prioridad de notificación asignada`, mientras que el comando Confirmar notificación conduce a `Notificación atendida`, `Notificación confirmada por el cuidador`, `Notificación cerrada` e `Historial de notificaciones actualizado`.

<div style="display: flex; align-items: center;">
    <img src="https://imgur.com/0Vns74z.png" alt="event storming paso 5 comandos">
</div>

En esta captura se observa el flujo de evaluación e instalación de Gestión de operaciones técnicas. El comando Solicitar y evaluar vivienda precede a la secuencia que va de `Contratación iniciada desde la app web` hasta `Compatibilidad de dispositivos determinada`, y se bifurca en los resultados de viabilidad. Tras `Vivienda declarada viable`, el comando Instalar dispositivos produce `Instalación programada`, `Instalación iniciada`, `Dispositivos instalados`, `Dispositivo registrado`, `Dispositivo asignado a la vivienda` e `Instalación completada`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/ZvBOki3.png" alt="event storming paso 5 comandos">
</div>

En esta captura se muestran los flujos de telemetría de Seguimiento. El comando Monitorear dispositivo precede al registro de fallas de puerta, iluminación, micrófono y ventana y a la detección de batería baja, mientras que el comando Reportar dispositivo precede a `Dispositivo objetivo identificado` y `Dispositivo clasificado`. Ambos flujos convergen en `Estado del dispositivo actualizado` y `Estado del dispositivo informado`.

El equipo incorporó los comandos en cada línea de tiempo de la siguiente manera:

- En **Gestión de Identidad y Acceso (IAM)** se definieron: Registrar cuenta, Iniciar sesión, Registrar y recuperar acceso, Asignar rol y acceso, Invitar cuidador y Gestionar cuidador.
- En **Perfiles** se definieron: Crear perfil de usuario y Recuperar contraseña.
- En **Pagos y Suscripciones** se definieron: Contratar suscripción, Confirmar contratación y Ajustar plan.
- En **Seguimiento** se definieron: Monitorear dispositivo, Reportar dispositivo y Operar sin conexión.
- En **Asistencia Médica** se definieron: Crear horario, Crear asignación, Programar rutina y Gestionar asignaciones.
- En **Comunicaciones** se definieron: Generar notificación y Confirmar notificación.
- En **Activos/Bienes** se definieron: Emitir comando de voz y Accionar dispositivo por voz.
- En **Gestión de operaciones técnicas** se definieron: Solicitar y evaluar vivienda, Instalar dispositivos, Atender incidencia técnica y Generar informe técnico.

#### Paso 6: Políticas y actores(Policies and Actors)

El sexto paso incorporó al modelo los actores y las políticas del sistema. Los actores se representan con tarjetas pequeñas de color amarillo y son quienes emiten los comandos dentro de cada flujo. Las políticas son reglas de negocio automáticas que, ante la ocurrencia de un evento, disparan un nuevo comando o acción sin intervención humana directa, y se representan con tarjetas de color lila.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/aGMum6B.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se presentan los flujos de registro de cuenta e inicio de sesión. El actor Cuidador emite el comando Registrar cuenta, mientras que los actores Administrador, Cuidador y Empleado emiten el comando Iniciar sesión. Los flujos cubren la verificación del correo, la creación de la cuenta, la validación de credenciales, el segundo factor de autenticación y el resultado de la sesión. En estos flujos no se identificaron políticas.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/0iqb253.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se observa el flujo de contratación de suscripción y pago, donde el actor Cuidador emite los comandos Contratar suscripción y Confirmar contratación. Aquí se identificó la política _Stripe retiene el pago_, disparada tras `Importe autorizado temporalmente`, de modo que la retención temporal del importe se ejecuta automáticamente en el proveedor de pagos sin activar todavía la suscripción ni el cobro definitivo.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/nbydbMJ.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se muestra el flujo de operación sin conexión, iniciado por el comando Operar sin conexión a partir del evento `Conexión a Internet perdida`. El flujo recorre la detección de la pérdida de comunicación, el almacenamiento local del evento, el restablecimiento de la conexión y la sincronización. Este flujo no es iniciado por un actor humano y no se identificaron políticas, por lo que sus pain points se resolverán en los pasos posteriores.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/irjlhmD.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se prensentan la gestión de asignaciones y la gestión de horarios, donde el actor Cuidador emite los comandos Crear horario, Crear asignación, Gestionar asignaciones. En este flujo se creó la política de Gestionar al cuidador creado

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/TRLHTLQ.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se observan los flujos de creación de perfil y de recuperación de contraseña, donde el actor Cuidador emite los comandos Crear perfil de usuario y Recuperar contraseña. El primero deriva en `Datos personales ingresados`, `Perfil de usuario creado`, `Cuidador principal asignado`, `Preferencias de comunicación registradas` y `Perfil actualizado`. Se registraron una política `Inicializar perfil`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/R9DebJM.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se observa el flujo de control por voz, donde el actor Persona con discapacidad emite los comandos Emitir comando de voz y Accionar dispositivo por voz. Estos comandos derivan en la captura, el procesamiento y la confirmación del comando, en las acciones sobre puertas, ventanas y luces, y en la solicitud de auxilio. En este flujo no se identificaron políticas.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/uLhmwuk.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se muestra el flujo de invitación y gestión de cuidadores, donde el actor Cuidador emite los comandos Invitar cuidador y Gestionar cuidador. Aquí se identificó la política _Se vincula el cuidador dentro de la misma cuenta_, disparada tras `Invitación aceptada`, para asociar automáticamente al cuidador invitado a la red de cuidado de la persona asistida y generar el evento `Cuidador adicional vinculado`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/9WU9Mcd.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se presentan los flujos de atención de incidencias, informe técnico y notificaciones. El actor Técnico emite los comandos Atender incidencia técnica y Generar informe técnico, mientras que el actor Cuidador emite el comando Confirmar notificación y el comando Generar alerta da inicio al flujo de notificaciones. Aquí se identificó la política _Técnico toma notas del incidente_, disparada tras `Servicio restablecido`, para dejar registro de lo ocurrido antes de ejecutar el comando Generar informe técnico.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/ymOm1Rp.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se observa el flujo de evaluación de vivienda e instalación, donde el actor Cuidador emite el comando Solicitar y evaluar vivienda. El flujo recorre la evaluación técnica hasta determinar la compatibilidad de dispositivos y, en este punto, se identificó la política _El técnico activa la cuenta_, disparada tras `Vivienda declarada viable`, que habilita el servicio y da paso al comando Instalar dispositivos.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/YBZwANB.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se muestran los flujos de monitoreo y reporte de dispositivos, donde el actor Técnico emite el comando Monitorear dispositivo y el actor Cuidador emite el comando Reportar dispositivo. Ambos derivan en el registro de fallas, la detección de batería baja y la actualización e información del estado del dispositivo. En estos flujos no se identificaron políticas.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/dZXc97a.png" alt="event storming paso 6 policies-actors">
</div>

En esta captura se presentan los flujos de registro del familiar, gestión de labores de cuidado e invitación al cuidador. El actor Familiar emite los comandos Registrar familiar y Actualizar información del familiar, así como Registrar labor de cuidado y Asignar responsable para la asignación de labores. A partir del comando Invitar cuidador se asignan las responsabilidades del cuidador, se genera el evento `Cuidador invitado` y se envía el correo de invitación, que puede derivar en `Invitación rechazada` o en `Invitación aceptada`. En este último caso se identificó la política _Se crea una cuenta para el cuidador_, disparada tras `Invitación aceptada`, que habilita el acceso del cuidador adicional vinculado a la cuenta.

El equipo identificó como actor principal al **Cuidador**, presente en la mayoría de los bounded contexts: registro de cuenta, recuperación de acceso, creación de perfil, invitación y gestión de cuidadores, contratación de suscripción, gestión de turnos, horarios y asignaciones, confirmación de notificaciones, reporte de dispositivos y solicitud de evaluación de vivienda. El **Administrador** fue identificado en IAM, tanto en el flujo de asignación de roles y acceso como en el de inicio de sesión, donde también participa el actor **Empleado**. El **Técnico** fue identificado en Seguimiento (monitoreo de dispositivos) y en Gestión de operaciones técnicas (atención de incidencias y generación del informe técnico). El **Gestor de suscripciones** fue identificado en Pagos y Suscripciones para el ajuste de planes e importes. Finalmente, la **Persona con discapacidad** fue identificada en Activos/Bienes como emisora de los comandos de voz que accionan los dispositivos del hogar.

Las políticas identificadas por bounded context son las siguientes:

- En **Pagos y Suscripciones:** _Stripe retiene el pago_, disparada tras `Importe autorizado temporalmente`, de modo que la retención temporal del importe se ejecuta automáticamente en el proveedor de pagos sin activar todavía la suscripción ni el cobro definitivo.
- En **Perfiles:** _Se vincula el cuidador dentro de la misma cuenta_, disparada tras `Invitación aceptada`, para asociar automáticamente al cuidador invitado a la red de cuidado de la persona asistida y generar el evento `Cuidador adicional vinculado`.
- En **Gestión de operaciones técnicas:** _El técnico activa la cuenta_, disparada tras `Vivienda declarada viable`, para habilitar el servicio y dar paso al comando `Instalar dispositivos`; y _Técnico toma notas del incidente_, disparada tras `Servicio restablecido`, para dejar registro de lo ocurrido antes de ejecutar el comando `Generar informe técnico`.

En los contextos de **IAM**, **Seguimiento**, **Asistencia Médica**, **Comunicaciones** y **Activos/Bienes** no se identificaron políticas, ya que sus flujos son iniciados directamente por la intervención de un actor o por eventos de telemetría, sin reglas automáticas adicionales que dispararan nuevos comandos. Las reglas de reintento, escalamiento y conservación local de eventos que surgieron de los pain points se resolverán en los pasos posteriores del modelo.

### 4.2.2. Candidate Context Discovery

Luego de identificar los eventos, flujos, comandos y políticas del dominio, el equipo avanzó con la detección de contextos candidatos. Esta fase les permitió organizar los elementos vinculados de acuerdo con su cohesión funcional y las reglas de negocio que compartían, lo que facilitó la definición de los futuros Bounded Contexts. De este modo, el equipo logro modelar el dominio de Aliva en contextos con responsabilidades claramente separadas.

#### Paso 7: Modelos de lectura(Read models)

El séptimo paso consistió en identificar los modelos de lectura del sistema. Los read models se representan con tarjetas de color verde y corresponden a las vistas o pantallas que los actores necesitan consultar antes de emitir un comando.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/ShxkaMq.png" alt="event storming paso 7 read-models">
</div>

En esta captura se observan los flujos de creación de perfil y recuperación de contraseña, donde el read model _Vista de perfil_ es consultado por el Cuidador antes de emitir los comandos Crear perfil de usuario y Recuperar contraseña.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/IuBF2B6.png" alt="event storming paso 7 read-models">
</div>

En esta captura se muestran los flujos de monitoreo y reporte de dispositivos. El read model _Gestión de estado de dispositivo_ es consultado por el Técnico antes de monitorear los dispositivos, y _Reportar incidencias_ es consultado por el Cuidador antes de reportar un dispositivo.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/ADuIWQ3.png" alt="event storming paso 7 read-models">
</div>

En esta captura se muestra el flujo de contratación de suscripción, donde el read model _Planes de suscripción_ es consultado por el Cuidador antes de contratar, y _Detalle de pago_ es consultado antes de confirmar la contratación.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/YqQK5gp.png" alt="event storming paso 7 read-models">
</div>

En esta captura se muestra el flujo de generación y confirmación de notificaciones. El comando Generar notificación produce `Notificación generada`, `Notificación enviada al cuidador principal` y `Prioridad de notificación asignada`, flujo donde se registró el pain point _¿Qué convierte una notificación en una alerta pendiente crítica?_. El read model _Panel de notificaciones_ es consultado por el Cuidador antes de emitir el comando Confirmar notificación, que deriva en `Notificación atendida`, `Notificación repetida`, `Notificación confirmada por el cuidador`, `Notificación cerrada` y `Historial de notificaciones actualizado`; aquí se identificó el pain point _¿Qué pasa si el cuidador no responde la notificación a tiempo?_.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/zrjEWiS.png" alt="event storming paso 7 read-models">
</div>

En esta captura se presenta el flujo de atención de incidencias técnicas y generación del informe técnico, donde los read models _Reportar incidencias_ y _Formulario de incidente técnico_ son consultados por el Técnico antes de emitir los comandos Atender incidencia técnica y Generar informe técnico.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/tt6IZ3d.png" alt="event storming paso 7 read-models">
</div>

En esta captura se muestran los flujos de creación de perfil de usuario y de perfil de hogar, donde los read models _Vista de perfil_ y _Vista de perfil del hogar_ son consultados por el Cuidador antes de emitir los comandos Crear perfil de usuario y Crear perfil de hogar.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/yAq0WUA.png" alt="event storming paso 7 read-models">
</div>

En esta captura se observa el flujo de obtención de métricas, donde el read model _Dashboard principal_ es consultado por el Administrador, el Gestor de suscripciones y el Cuidador antes de calcular métricas globales, ventas y rendimiento de dispositivos.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/QHAY2YT.png" alt="event storming paso 7 read-models">
</div>

En esta captura se presentan los flujos de asignaciones e incidencias técnicas. Los read models _Gestor de horarios_, _Gestor de asignaciones_ y _Edición de asignaciones_ son consultados por el Cuidador al crear horarios, crear asignaciones, programar rutinas y gestionar asignaciones. Además, _Reportar incidencias_ y _Formulario de incidente técnico_ son consultados por el Técnico al atender una incidencia y generar el informe técnico.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/hmTrwXR.png" alt="event storming paso 7 read-models">
</div>

En esta captura se observan los flujos de control por voz y de gestión de dispositivos. La Persona con discapacidad emite los comandos Emitir comando de voz y Accionar dispositivo por voz, flujo donde se registró el pain point _¿Se reintenta la captura, se notifica al cuidador, o el flujo simplemente termina ahí?_ ante un `Comando de voz no reconocido`. El read model _Gestión del dispositivo_ es consultado por el Cuidador antes de registrar, configurar y desactivar un dispositivo. Además, se identificaron las políticas _Ejecutar acciones_ y _Enviar datos capturados de los dispositivos_, que se disparan automáticamente tras eventos como `Solicitud de auxilio reconocida`, `Puerta abierta/cerrada`, `Ventana abierta/cerrada` y `Luz encendida/apagada`, junto con la política _Visualizar métricas_ derivada de la telemetría de los dispositivos.

El equipo incorporó los read models en los siguientes bounded contexts:

- En **Gestión de Identidad y Acceso (IAM):** _Vista de registro_, consultada por el Cuidador antes de registrar su cuenta; _Vista de inicio de sesión_, consultada por el Cuidador, el Administrador y el Empleado antes de iniciar sesión; _Recuperar contraseña_, consultada por el Cuidador al registrar o recuperar su acceso; _Gestión de empleados_, consultada por el Administrador al asignar roles y accesos; _Lista de cuidadores_, consultada por el Cuidador antes de invitar a un nuevo cuidador; y _Gestión de cuidador_, consultada al desvincular o reemplazar a un cuidador.
- En **Perfiles:** _Vista de perfil_, consultada por el Cuidador al crear su perfil de usuario y al recuperar su contraseña.
- En **Pagos y Suscripciones:** _Planes de suscripción_, consultada por el Cuidador antes de contratar una suscripción; _Detalle de pago_, consultada antes de confirmar la contratación; y _Dashboard de gestión de suscripciones_, consultada por el Gestor de suscripciones antes de ajustar un plan.
- En **Seguimiento:** _Reportar incidencias_, consultada por el Cuidador al reportar un dispositivo; y _Gestión de estado de dispositivo_, consultada por el Técnico al monitorear los dispositivos instalados.
- En **Asistencia Médica:** _Gestor de horarios_, consultada por el Cuidador al crear un horario y al programar una rutina; _Gestor de asignaciones_, consultada al crear una asignación; y _Edición de asignaciones_, consultada al gestionar asignaciones ya programadas.
- En **Comunicaciones:** _Notificación de alerta_, consultada por el Cuidador antes de confirmar una notificación.
- En **Gestión de operaciones técnicas:** _Orden de evaluación de vivienda_, consultada por el Cuidador al solicitar la evaluación de su vivienda; _Reportar incidencias_, consultada por el Técnico al atender una incidencia técnica; y _Formulario de incidente técnico_, consultada por el Técnico antes de generar el informe técnico.

En el contexto de **Activos/Bienes** no se identificaron read models, ya que la Persona con discapacidad interactúa exclusivamente mediante comandos de voz, sin consultar vistas previas para emitir sus comandos.

#### Paso 8: Sistemas externos(External Systems)

El octavo paso consistió en incorporar al modelo los sistemas externos. Los sistemas externos se representan con tarjetas de color rojo y corresponden a servicios ajenos al dominio propio de Alivia que participan en los flujos de negocio.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/CVxA6RH.png" alt="event storming paso 8 external-systems">
</div>

En esta captura se observa el flujo de monitoreo y reporte de dispositivos. Se identifica **Firebase Cloud Messaging**, ubicado junto a las fallas registradas y antes de `Estado del dispositivo actualizado`, encargado de enviar la notificación push al cuidador sobre el estado del dispositivo.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/J6xY4Fo.png" alt="event storming paso 8 external-systems">
</div>

En esta captura se observa el flujo de invitación de cuidadores. Se identifica **Sendgrid**, asociado al comando Invitar cuidador, encargado de enviar el correo de invitación tras el evento `Cuidador invitado`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/ktVvNnl.png" alt="event storming paso 8 external-systems">
</div>

En esta captura se presentan el flujo de operación sin conexión y el de ajuste de plan. En estos flujos no se identificaron sistemas externos, ya que se resuelven íntegramente dentro del dominio de Alivia.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/DgSHyvO.png" alt="event storming paso 8 external-systems">
</div>

En esta captura se observan los flujos de registro de cuenta e inicio de sesión de IAM. Se identifica **Sendgrid**, encargado de enviar el correo de verificación tras el registro y el código del segundo factor de autenticación, además del correo de recuperación de contraseña.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/7S6n0YC.png" alt="event storming paso 8 external-systems">
</div>

En esta captura se muestra el flujo de contratación de suscripción y pago. Se identifica **Stripe**, asociado al comando Contratar suscripción y a la retención temporal del importe (`Importe autorizado temporalmente`), encargado de procesar la preautorización y el cobro de la suscripción.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/AC88WpI.png" alt="event storming paso 8 external-systems">
</div>

En esta captura se observa el flujo de evaluación de vivienda e instalación. En este flujo no se identificaron sistemas externos, ya que la evaluación, la instalación y la activación se resuelven dentro del dominio de Alivia.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/JTWiVPb.png" alt="event storming paso 8 external-systems">
</div>

En esta captura se observa el flujo de evaluación de vivienda. Se identifica **Google Maps**, asociado al comando Solicitar y evaluar vivienda, utilizado para ubicar la vivienda antes de determinar su viabilidad.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/MMfvJZt.png" alt="event storming paso 8 external-systems">
</div>

En esta captura se observan los flujos de registro del negocio y del administrador. Se identifica **Google Maps**, asociado al comando Registrar negocio, utilizado para ubicar geográficamente el negocio registrado.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/Wy7eoDk.png" alt="event storming paso 8 external-systems">
</div>

En esta captura se observa el flujo de control por voz. Se identifican dos dispositivos físicos: el **Dispositivo de micrófono y altavoz**, asociado al evento `Comando de voz capturado`, y el **Dispositivo con servos**, asociado al evento `Acción confirmada por voz`, que acciona físicamente las puertas y ventanas del hogar.

El equipo identificó cuatro sistemas externos y dos dispositivos físicos que interactúan con el dominio:

- **Stripe** presente en Pagos y Suscripciones, encargado de procesar la preautorización y el cobro de la suscripción. Aparece asociado al comando Contratar suscripción y a la retención temporal del importe (`Importe autorizado temporalmente`).
- **Sendgrid** presente en Gestión de Identidad y Acceso (IAM), responsable del envío de correos electrónicos. Interviene en el flujo de inicio de sesión, para el envío del código del segundo factor de autenticación (junto a `Credenciales validadas` y `Segundo factor de autenticación validado`), y en el flujo de invitación de cuidadores, para el envío del correo de invitación tras el evento `Correo enviado`.
- **Cloudinary API** presente en Perfiles, utilizado para la carga y almacenamiento de las imágenes del perfil de usuario. Interviene en el flujo de creación del perfil, junto al evento `Datos personales ingresados`.
- **Firebase Cloud Messaging** presente en Seguimiento y Comunicaciones, responsable de enviar notificaciones push al dispositivo del cuidador. En Seguimiento se activa tras las fallas y alertas de los dispositivos, antes de `Estado del dispositivo actualizado`. En Comunicaciones interviene al generar el `Recordatorio generado` y al confirmar una notificación por parte del cuidador.
- **Dispositivo de micrófono y altavoz** presente en Activos/Bienes, encargado de capturar el comando de voz de la persona con discapacidad y de reproducir la confirmación audible. Se asocia al evento `Comando de voz capturado`.
- **Dispositivo con servos** presente en Activos/Bienes, responsable de accionar físicamente las puertas y ventanas del hogar tras la confirmación del comando. Se asocia al evento `Acción confirmada por voz`, que da lugar a `Puerta abierta`, `Puerta cerrada`, `Ventana abierta` y `Ventana cerrada`.

En los contextos de **Asistencia Médica**, **Gestión de operaciones técnicas** y **Operación sin conexión** no se identificaron sistemas externos, ya que sus flujos se resuelven íntegramente dentro del dominio de Alivia.

#### Paso 9: Identificación de agregados(Add Aggregates)

El noveno paso consistió en identificar los agregados del dominio y agrupar en torno a ellos los comandos, eventos, políticas y read models correspondientes. Los agregados se representan con tarjetas de color amarillo de mayor tamaño y constituyen la unidad de consistencia del dominio.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/7b47IhW.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ve el agregado `Usuario`, que agrupa los comandos `Registrar cuenta`, `Iniciar sesión`, `Cerrar sesión` y `Recuperar contraseña`, invocados por los actores `Administrador`, `Cuidador` y `Empleado`. Los eventos asociados incluyen el registro (`Datos de contacto registrados` → `Consentimiento de tratamiento de datos registrado` → `Correo de verificación enviado` → `Correo verificado` → `Persona asistida registrada` → `Cuenta creada`) y la sesión (`Credenciales validadas` → `Segundo factor de autenticación validado` → `Sesión iniciada`, con `Acceso rechazado`, `Código de verificación vencido` y `Sesión cerrada`), además de `Recuperación de contraseña solicitada` → `Contraseña restablecida`. Se incluyen los read models `Vista de registro`, `Vista de inicio de sesión` y `Vista de recuperar contraseña`, el sistema externo `Sendgrid` y el pain point `¿La autenticación de dos pasos es obligatoria?`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/7lAztC3.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ven los agregados `Negocio` y `Administrador`. El agregado `Negocio`, operado por el actor `Administrador`, agrupa el comando `Registrar negocio` (con la vista `Perfil del negocio actualizado`), los eventos `Negocio registrado` e `Información del negocio actualizada`, y el sistema externo `Google Maps`. El agregado `Administrador` agrupa el comando `Registrar administrador`, los eventos `Administrador registrado` e `Información del administrador actualizada`, y el read model `Vista del negocio`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/eSVIFtj.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ven los agregados `Perfil` y `Perfil de hogar`, ambos operados por el actor `Cuidador`. El agregado `Perfil` agrupa el comando `Crear perfil de usuario` (activado por la política `Inicializar perfil`), los eventos `Datos personales ingresados` → `Foto agregada` → `Perfil de usuario creado` → `Perfil actualizado`, el read model `Vista de perfil` y el sistema externo `Cloudinary API`. El agregado `Perfil de hogar` agrupa el comando `Crear perfil de hogar`, los eventos `Datos personales registrados` y `Cuidador principal asignado`, el read model `Vista de perfil del hogar` y el sistema externo `Google Maps`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/CxQREvM.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ven los agregados `Empleado` y `Contrato`, operados por el actor `Admin`. El agregado `Empleado` agrupa el comando `Crear empleado`, los eventos `Empleado despedido`, `Acceso revocado`, `Empleado suspendido`, `Empleado registrado`, `Cuenta creada` e `Información del empleado actualizada`, y se vincula con la política `Crear perfil`. El agregado `Contrato` agrupa los comandos `despedir empleado`, `crear contrato` y `renovar contrato`, los eventos `Contrato renovado`, `contrato creado`, `Contrato culminado` y `contrato suspendido`, y se vincula con la política `Registrar contrato`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/Z6CJFwJ.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ven cuatro agregados. `Familiar Discapacitado`, operado por el actor `familiar`, agrupa los comandos `registrar familiar` y `actualizar información del familiar`, los eventos `Invitación enviada`, `Familiar registrado`, `Labores de cuidado asignadas` e `Información actualizada`, el read model `Lista de familiares` y la política `Se crea una invitación`. `Labor de cuidado` agrupa los comandos `Registrar labor de cuidado` y `Asignar responsable`, con los eventos `Labor de cuidado creada` y `Labor asignada a cuidador`. `Invitación` agrupa el comando `Invitar cuidador`, el read model `Lista de cuidadores`, los eventos `Responsabilidades de cuidador asignadas`, `Cuidador invitado`, `Correo enviado`, `Invitación rechazada`, `Invitación aceptada` y `Cuidador adicional vinculado`, el sistema externo `Sendgrid`, el read model `Gestión de cuidador` y la política `Gestionar al cuidador creado`. `Cuidador` agrupa los comandos `Crear Cuidador`, `Registrar horario`, `Registrar Asignaciones Cumplidas` y `Gestionar cuidador`, con los eventos `Cuidador Creado`, `Turno asignado`, `Horario creado`, `Reviso sus asignaciones`, `Cumplio sus asignaciones`, `Cuidador desvinculado` y `Cuidador principal reemplazado`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/Srpg2f3.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ven los agregados `Suscripción` y `Pago`. `Suscripción`, operado por el actor `Visitante`, agrupa el comando `Elegir suscripción`, los eventos `Planes comparados`, `Subscripción seleccionada` y `Datos bancarios ingresados`, el read model `Planes de suscripción` y la política `Inicializar proceso de suscripciones`. `Pago` agrupa los comandos `Realizar pago`, `Rechazar cobro`, `Confirmar cobro`, `Confirmar contratación` y `Ajustar plan`, los eventos `Preautorización de pago rechazada`, `Cobro rechazado`, `Importe retenido liberado`, `Monto devuelto`, `Importe autorizado temporalmente`, `Verificación de viabilidad`, `Cobro confirmado`, `Cuenta habilitada`, `Suscripción activada`, `Adaptación del plan propuesta` y `Plan adaptado aceptado`, el sistema externo `Stripe`, los read models `Detalle de pago`, `Dashboard de gestión de suscripciones` y `Gestor de suscripciones`, las políticas `Se realizan los procesos de evaluación` y `Coordinar fecha de instalación`, y los pain points `Tras "Preautorización de pago rechazada", ¿existe un evento de reintento o de notificación al usuario, o el flujo termina ahí sin salida?` y `¿Qué pasa si el cliente rechaza la adaptación propuesta?`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/chQFK54.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ven los agregados `Evaluación`, `Instalación` e `Incidencia`. `Evaluación`, operado por el actor `Cuidador`, agrupa el comando `Solicitar y evaluar vivienda`, el read model `Orden de evaluación de vivienda`, el sistema externo `Google Maps`, los eventos `Evaluación técnica solicitada`, `Visita técnica programada`, `Técnico asignado`, `Instalación eléctrica evaluada`, `Compatibilidad de dispositivos determinada`, `Vivienda declarada viable` y `Vivienda declarada parcialmente viable`, las políticas `Ajustar plan de suscripción` y `Se programa fecha de instalación`, y los pain points `¿Cuál es el criterio para dar un veredicto de viabilidad de la vivienda?` y `¿Qué pasa cuando la vivienda se declara no viable?`. `Instalación` agrupa el comando `Instalar dispositivos`, los eventos `Instalación programada`, `Instalación iniciada`, `Dispositivos instalados`, `Dispositivo registrado`, `Dispositivo asignado a la vivienda` e `Instalación completada`, la política `Realizar cobro` y el pain point `¿Qué significa que la contratación no se cancele?`. `Incidencia` agrupa los comandos `Atender incidencia técnica`, `Generar informe técnico` y `Reportar dispositivo`, los eventos `Alerta técnica generada`, `Incidencia de soporte creada`, `Mantenimiento programado`, `Diagnóstico técnico realizado`, `Dispositivo reparado`, `Servicio restablecido`, `Evidencias técnicas registradas`, `Informe técnico generado`, `Evaluación técnica completada`, `Dispositivo objetivo identificado` y `Dispositivo clasificado`, los read models `Formulario de incidente técnico` y `Reportar incidencias`, la política `Se avisa a la administración` y el pain point `¿Para quién es este informe técnico (cliente, startup, técnico)?`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/yJ2G2M3.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ve el agregado `Notificación`, operado por el actor `Cuidador` mediante los comandos `Generar notificación` y `Confirmar notificación`. Agrupa los eventos `Notificación generada`, `Notificación enviada al cuidador principal`, `Prioridad de Notificación asignada`, `Notificación atendida`, `Notificación confirmada por el cuidador`, `Notificación cerrada`, `Notificación repetida` e `Historial de notificaciones actualizado`, el read model `Panel de notificaciones`, el sistema externo `Firebase Cloud Messaging` y los pain points `¿Qué convierte una notificación en una alerta pendiente crítica?` y `¿Qué pasa si el cuidador no responde la notificación a tiempo?`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/UhH12eB.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ve el agregado `Metricas`, invocado por los actores `Administrador`, `Gestor de suscripciones` y `Cuidador` mediante los comandos `obtener metricas globales`, `Calcular Ventas` y `Calcular Rendimiento del Dispositivo`. Agrupa los eventos `metricas obtenidas`, `Venta concluida` y `Telemetría obtenida`, y el read model `Dashboard principal`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/ijleElt.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ven los agregados `Monitoreo` y `Sincronización`. `Monitoreo`, operado por los actores `Técnico` y `Cuidador` mediante los comandos `Monitorear dispositivo` y `Monitorear irregularidades dispositivo`, agrupa los eventos `Falla de puerta registrada`, `Falla de iluminación registrada`, `Falla del micrófono registrada`, `Batería baja detectada`, `Falla de ventana registrada`, `Estado del dispositivo actualizado` y `Estado del dispositivo informado`, el read model `Gestión de estado de dispositivo`, el sistema externo `Firebase Cloud Messaging` y la política `Registrar métricas`. `Sincronización` agrupa el comando `Operar sin conexión`, los eventos `Conexión a Internet perdida`, `Pérdida de comunicación detectada`, `Evento almacenado localmente`, `Conexión restablecida`, `Sincronización iniciada`, `Eventos sincronizados` y `Sincronización completada`, y los pain points `Si se genera una alerta de auxilio, ¿el cuidador podrá visualizar la alerta?` y `¿Qué pasa si se pierde la conexión por mucho tiempo?`.

<div style="display: flex; align-items: center;">
  <img src="https://imgur.com/DYLa60h.png" alt="event storming paso 9 aggregates" width="400px">
</div>

En la imagen se ven los agregados `Dispositivo de voz`, `Dispositivo accionador` y `Dispositivo`. `Dispositivo de voz`, operado por el actor `Persona con discapacidad` mediante los comandos `Emitir comando de voz` y `Accionar dispositivo por voz`, agrupa los eventos `Comando de voz capturado`, `Comando de voz procesado`, `Dispositivo objetivo identificado`, `Acción confirmada por voz`, `Dispositivo desconectado` y `Comando de voz no reconocido`, el sistema externo `Dispositivo de micrófono y altavoz`, la política `Enviar datos capturados de los dispositivos` y el pain point `¿Se reintenta la captura, se notifica al cuidador o el flujo simplemente termina ahí?`. `Dispositivo accionador` agrupa el comando `Ejecutar acciones`, los eventos `Solicitud de auxilio pronunciada`, `Solicitud de auxilio reconocida`, `Ventana cerrada`, `Ventana abierta`, `Puerta abierta`, `Puerta cerrada`, `Luz encendida` y `Luz apagada`, el sistema externo `Dispositivo con servos` y la política `Enviar datos capturados de los dispositivos`. `Dispositivo`, operado por el actor `Cuidador`, agrupa los comandos de gestión del ciclo de vida del dispositivo (con sus respectivos read models `Gestión del dispositivo`), los eventos `Credenciales de autorización por dispositivo ingresado`, `Dispositivo asignado a casa`, `Dispositivo seleccionado`, `dispositivo entrenado con voz del discapacitado`, `Configuración confirmada`, `nuevo dispositivo registrado`, `Dispositivo configurado`, `Dispositivo desactivado`, `Dispositivo desasignado de la casa` y `Telemetría del dispositivo desactivada`, y la política `Visualizar métricas`.

A partir del Design-Level Event Storming, los agregados definidos delimitan la unidad de consistencia de cada flujo del dominio y sirven de base para la identificación de los bounded contexts candidatos de Alivia.

#### Paso 10: Bounded Contexts

A partir de los agregados identificados, el equipo consolidó los bounded contexts candidatos de Alivia, delimitando para cada uno los comandos, eventos, actores y sistemas externos que le corresponden.

![Bounded Contexts IAM](https://i.imgur.com/fdUp4Ol.png)

**IAM** gestiona el registro y la autenticación de los usuarios de la plataforma (Administrador, Cuidador y Empleado). Cubre el registro de cuenta con verificación de correo mediante Sendgrid, el inicio de sesión con segundo factor de autenticación opcional, el cierre de sesión y la recuperación de contraseña.

![Bounded Contexts Gestión del Negocio](https://i.imgur.com/ftTHsjl.png)

**Gestión del Negocio** centraliza el registro y la actualización del perfil del negocio por parte del Administrador, incluyendo la geolocalización mediante Google Maps, así como el registro de administradores adicionales.

![Bounded Contexts Perfiles](https://i.imgur.com/hP0PBFj.png)

**Perfiles** gestiona la creación y actualización del perfil de usuario, con carga de datos personales y foto mediante Cloudinary API, y del perfil de hogar, incluyendo la asignación del cuidador principal. Este último se inicializa automáticamente una vez completado el registro en IAM.

![Bounded Contexts Capital Humano](https://i.imgur.com/AwkpnmZ.png)

**Capital Humano** administra el ciclo de vida del personal interno de Alivia: el alta, la suspensión y el despido de empleados por parte del Administrador, junto con el registro, la renovación y la culminación de sus contratos laborales.

![Bounded Contexts Asistencia Médica](https://imgur.com/1A1iltM.png)

**Asistencia Médica** orquesta la relación entre el familiar, la persona discapacitada y el cuidador: el registro del familiar y la asignación de labores de cuidado, la invitación y vinculación de cuidadores adicionales con envío de correo mediante Sendgrid, y la gestión de horarios, turnos y asignaciones cumplidas por el cuidador.

![Bounded Contexts Pagos y suscripciones](https://i.imgur.com/S8F9C5u.png)

**Pagos y Suscripciones** gestiona la comparación y elección de planes, el proceso de pago a través de Stripe con preautorización, confirmación o rechazo del cobro, la activación de la suscripción y la posterior adaptación del plan, coordinando con Soporte Técnico la fecha de instalación.

![Bounded Contexts Comunicaciones ](https://i.imgur.com/Nhz7Am7.png)

**Comunicaciones** centraliza la generación y el envío de notificaciones al cuidador principal mediante Firebase Cloud Messaging, la asignación de prioridad —incluyendo alertas críticas—, la confirmación o repetición de la notificación y la actualización del historial correspondiente.

![Bounded Contexts Soporte técnico](https://i.imgur.com/ZhvXiOf.png)

**Soporte Técnico** agrupa la evaluación de viabilidad técnica de la vivienda con apoyo de Google Maps, la instalación de los dispositivos y la atención de incidencias técnicas, desde el diagnóstico hasta la reparación del dispositivo y la generación del informe técnico.

![Bounded Contexts Analiticas](https://i.imgur.com/bG0MhYF.png)

**Analíticas** provee al Administrador, al Gestor de Suscripciones y al Cuidador el cálculo y la obtención de métricas globales, de ventas y de rendimiento de los dispositivos, consolidadas en un dashboard principal.

![Bounded Contexts Telemetria ](https://i.imgur.com/PEFSSFy.png)

**Telemetría** monitorea el estado de los dispositivos instalados, registrando fallas de puerta, iluminación, micrófono, batería y ventana, y gestiona la sincronización de los eventos almacenados localmente cuando el dispositivo opera sin conexión, hasta el registro final de métricas.

![Bounded Contexts Bienes](https://i.imgur.com/51loTO7.png)

**Bienes** gestiona los dispositivos físicos del hogar: la captura y el procesamiento de comandos de voz, la ejecución de acciones sobre los dispositivos accionadores (puertas, ventanas, luces y solicitudes de auxilio) y el registro, la configuración y la desactivación de dispositivos.

### 4.2.3. Domain Message Flow Modeling

Los Domain Message Flows modelan las interacciones entre los diferentes bounded contexts, mostrando cómo se comunican entre sí mediante comandos, eventos y consultas. A continuación, se muestran los flujos de mensaje para los escenarios clave del negocio:

- **Abrir alguna parte de la habitación:** En este flujo se muestra la interacción entre el dispositivo embebido de la persona discapacitada y el bounded context **Tracking** al momento en que se solicita abrir una puerta u otra parte de la habitación. La persona discapacitada envía un audio, que es captado por el dispositivo embebido y transmitido a través del edge del dispositivo; este edge transcribe el audio en un comando y lo reenvía al edge del actuador a través del broker. El edge del actuador ejecuta el comando y publica el evento correspondiente hacia el bounded context Tracking, el cual finalmente notifica el resultado a la Mobile Application para mantener el seguimiento del estado del dispositivo.

![ScenarioI](https://imgur.com/W23yWyL.png)

- **Solicitar ayuda:** En este flujo se muestra la interacción entre el dispositivo de la persona discapacitada y los bounded contexts **Tracking** y **Communication** al momento en que se genera una alerta de ayuda. El dispositivo, mediante su capa embebida y el edge correspondiente, envía una alerta que es recibida por el bounded context Tracking; este, a su vez, emite un evento indicando la alerta hacia el bounded context Communication. Communication genera una notificación push a través de Firebase, la cual es enviada al dispositivo móvil y finalmente mostrada al cuidador, cerrando así el ciclo de respuesta ante una solicitud de ayuda.

![ScenarioII](https://imgur.com/StO5Alh.png)

- **Asignar dispositivo y actuadores a una casa:** En este flujo se muestra la interacción entre el dueño del negocio y el bounded context **Activos** al momento en que se registra la asignación de dispositivos y actuadores a una vivienda. El dueño del negocio, a través de la Web Application, envía el comando para agregar dispositivos a una casa; el bounded context Activos registra dicha asignación y notifica al familiar correspondiente, dejando constancia de qué activos quedan vinculados a su hogar.

![ScenarioIII](https://imgur.com/NAlnH18.png)

- **Familiar asigna cuenta para un cuidador:** En este flujo se muestra la interacción entre el cuidador, el Website y los bounded contexts **Nursing**, **IAM** y **Communication** al momento en que se crea una cuenta para un nuevo cuidador. El cuidador, desde el Website, envía el comando para crear la cuenta de otro cuidador hacia el bounded context Nursing; este emite el comando de creación de cuenta hacia IAM, que la registra y devuelve la URL de cambio de contraseña a Nursing. Finalmente, Nursing envía un comando al bounded context Communication para que despache un correo con el enlace correspondiente, completando así el proceso de asignación de la nueva cuenta.

![ScenarioIV](https://imgur.com/YSPjpra.png)

### 4.2.4. Bounded Context Canvases

El propósito de los Bounded Context Canvases es consolidar la información obtenida en el Event Storming y en el Domain Message Flow Modeling, y presentarla de manera resumida y visual para cada bounded context. Cada canvas describe el propósito del contexto, sus agregados, read models, actores, sistemas externos y flujos de eventos, comandos y políticas.

**Asistencia médica - Canvas**

Gestiona la red de cuidado de la persona con discapacidad, permitiendo registrar familiares y labores de cuidado, invitar y vincular cuidadores adicionales, y dar seguimiento a los horarios y asignaciones cumplidas por cada cuidador.

![bc operaciones tecnicas](https://imgur.com/3vBneol.png)

**Soporte Técnicas - Canvas**

Gestiona el ciclo completo de operaciones técnicas de campo: evalúa la viabilidad técnica de la vivienda del usuario, coordina e instala los dispositivos, y atiende incidencias técnicas (alertas, mantenimiento, diagnóstico y reparación) para mantener el servicio operativo.

![bc operaciones tecnicas](https://i.imgur.com/96vZ6da.jpeg)

**Analíticas - Canvas**

Consolida y expone las métricas del sistema (globales, de ventas/suscripciones y de telemetría de dispositivos) a través de un dashboard principal, permitiendo que administradores, gestores de suscripciones y cuidadores consulten los indicadores relevantes según su rol.

![bc analiticas](https://i.imgur.com/G06KoPN.jpeg)

**Bienes - Canvas**

Gestiona el ciclo de vida de los dispositivos del hogar vinculados a Alivia (dispositivos de voz, accionadores como puertas, ventanas y luces), permitiendo que la persona con discapacidad emita comandos de voz para accionar el hogar de forma autónoma, mientras los cuidadores registran, configuran y desactivan los dispositivos.

![bc gestión de bienes](https://i.imgur.com/AAesXb0.jpeg)

**Telemetría - Canvas**

Monitorea en tiempo real el estado y las fallas de los dispositivos del hogar, informa ese estado a cuidadores y técnicos, y garantiza la continuidad del servicio cuando se pierde la conexión a internet mediante el almacenamiento local y la sincronización posterior de eventos.

![bc telemtría](https://i.imgur.com/PfvLkT3.jpeg)

**Comunicaciones - Canvas**

Gestiona la generación, priorización y envío de notificaciones y alertas hacia el cuidador principal, asegurando que los eventos relevantes (incluyendo alertas críticas) se comuniquen a tiempo, se registre su confirmación y se reenvíen o escalen si no son atendidos dentro del plazo esperado.

![bc comunicaciones](https://i.imgur.com/LsOKpxb.jpeg)

**IAM (Gestión de Identidad y Acceso) - Canvas**

Gestiona el ciclo de vida de identidades y el control de acceso de los usuarios de Alivia: registro de cuentas, autenticación con segundo factor, recuperación de contraseña y asignación de roles/accesos, garantizando que solo usuarios verificados y autorizados operen el resto de la plataforma.

![bc iam](https://imgur.com/01pcXqQ.png)

**Perfiles - Canvas**

Gestiona el perfil de la persona asistida y su relación con los cuidadores: creación y actualización de datos personales, foto y preferencias de comunicación, así como la invitación, vinculación y desvinculación de cuidadores principales y adicionales.

![bc perfiles](https://i.imgur.com/VvZ4RsB.jpeg)

**Pagos y Suscripciones - Canvas**

Gestiona la selección de planes de suscripción, el proceso de pago (preautorización, cobro y liberación de fondos vía Stripe), la activación de la cuenta del cuidador, y el ajuste o adaptación de planes cuando las condiciones del usuario cambian.

![bc subscripciones y pagos](https://i.imgur.com/niJAdQ3.jpeg)

**Gestión del negocio - Canvas**

Gestiona la información del negocio y de sus administradores, permitiendo registrar el negocio con su ubicación, actualizar su perfil, y registrar y actualizar a los administradores responsables de su gestión.

![bc gestion del negocio](https://i.imgur.com/jz0uQxA.jpeg)

**Capital Humano - Canvas**

Gestiona el registro de empleados y sus contratos, permitiendo dar de alta a un empleado con la creación de su cuenta, registrar, renovar, suspender o culminar contratos, y dar de baja a un empleado revocando sus accesos.

![bc capital humano](https://i.imgur.com/00CxYBu.jpeg)

### 4.2.5. Context Mapping

Se presenta el resultado del modelado del Context Map para la identificación de relaciones de los Bounded Contexts de la solución y patrones. Asimismo, las decisiones tomadas por el equipo concentran el uso de patrones tales como Conformist, Shared Kernel, Customer-Supplier y Anticorruption Layer para distintos motivos adecuándose al contexto que los utiliza. A continuación, se muestra la imagen del resultado del Context Map.

![Context mapping de los bounded contexts para Alivia](https://i.imgur.com/ThFfpve.png)

El Bounded Context de Comunicaciones actúa como un nodo central de recepción alimentado por múltiples contextos proveedores (Operaciones Técnicas, Cuidados, Gestión de Bienes, Telemetría, Pagos y Suscripciones, e IAM). De esta forma, el uso intensivo de una capa anticorrupción en Comunicaciones es una excelente decisión arquitectónica que previene que las variaciones del lenguaje o modelo de cada uno de sus 6 proveedores contaminen su dominio de mensajería. Por otro lado, el contexto de Analíticas adopta un patrón conformista (CF) hacia Operaciones Técnicas y Gestión de Bienes. Esto es pragmático y habitual en contextos analíticos o de reporting, donde resulta más rentable ingerir los datos tal como provienen de los sistemas operativos principales que construir capas de abstracción complejas.

Asimismo, el contexto de IAM sirve como pilar base upstream para varios dominios. El uso de núcleo compartido (SK) entre IAM, Perfiles y Preferencias, y Cuidados señala una dependencia estrecha en las estructuras de datos básicas del usuario. Se espera que la aplicación repetida de este patrón solo se aplique para lo necesario de modo que se evite un acoplamiento fuerte en los despliegues y evolución del código. Finalmente, Gestión de Bienes actúa como uno de los núcleos operacionales del sistema. Su aislamiento respecto a Telemetría mediante una capa anticorrupción evita que el alto volumen o variabilidad de los datos de sensores y dispositivos IoT afecte las reglas de negocio de los bienes.

## 4.3. Software Architecture

### 4.3.1. Software Architecture System Landscape Diagram

A continuación se presenta el diagrama de la vista general del sistema, que muestra la relacion entre el sistema y los usuarios,visitantes y trabajadores de la plataforma, asi como los dispositivos Iot y servicios externos que interactuan con el sistema.

![System Landscape Diagram](../images/diagrams/img/alivia-landscape.svg)

### 4.3.2. Software Architecture Context Level Diagram

El diagrama de contexto muestra una vista de alto nivel de las relaciones entre los diferentes contextos delimitados y otros sistemas externos. Este diagrama ayuda a comprender cómo los diferentes contextos interactúan entre sí y con el mundo exterior, proporcionando una visión general de la arquitectura del sistema.

![Context Level Diagram](../images/diagrams/img/alivia-context-diagram.svg)

**Resumen del diagrama de contexto**

El diagrama de contexto representa al **Sistema Alivia** como una caja negra, mostrando quiénes interactúan con él y con qué sistemas externos se comunica, sin entrar en el detalle de su arquitectura interna.

**Actores:**

- **Visitante**: usuario anónimo interesado en conocer la plataforma antes de registrarse.
- **Persona con discapacidad**: usuario final con discapacidad motora que interactúa con el sistema principalmente mediante comandos de voz.
- **Familiar o cuidador** :responsable del cuidado de la persona con discapacidad; monitorea el sistema desde la app móvil y web.
- **Técnico de la empresa** :encargado de instalar los dispositivos en el hogar y verificar que cumpla los requisitos técnicos.
- **Administrador del negocio**: gestiona dispositivos, personal y suscripciones desde la plataforma web empresarial.

**Sistemas externos:**

- **Firebase** :notificaciones push (batería baja, fallas de dispositivo).
- **Stripe** :procesamiento de pagos de las suscripciones.
- **Cloudinary** :almacenamiento de fotos y videos.
- **SendGrid** :envío de correos de confirmación y verificación.
- **Google Maps** :ubicación geográfica de la vivienda.
- **Microphone device** :dispositivo IoT que capta comandos de voz de la persona con discapacidad.
- **Hardware de los Actuadores** :hardware físico controlado (puertas, luces, etc.).

### 4.3.3. Software Architecture Container Level Diagram

El diagrama de contenedores muestra los principales contenedores de software dentro de cada contexto delimitado, como aplicaciones, servicios, bases de datos, etc. Este diagrama ayuda a visualizar la estructura interna de cada contexto y cómo los diferentes contenedores interactúan entre sí.

![Container Level Diagram](https://imgur.com/kHYD1dk.jpg)

**Tabla de interacciones — Sistema Alivia**

| Actor / Sistema externo   | Interactúa con             | Tipo de interacción                                                   |
| ------------------------- | -------------------------- | --------------------------------------------------------------------- |
| Visitante                 | Landing Page               | Explora la plataforma sin estar registrado                            |
| Visitante                 | Familiar o cuidador        | Se convierte en este rol al registrarse                               |
| Familiar o cuidador       | Landing Page               | Consulta planes e información                                         |
| Familiar o cuidador       | App móvil                  | Monitorea los dispositivos del hogar                                  |
| Persona con discapacidad  | Microphone device          | Da comandos de voz (no usa web ni móvil directamente)                 |
| Técnico de la empresa     | Web empresarial            | Gestiona visitas de instalación                                       |
| Técnico de la empresa     | App móvil                  | Registra la instalación de dispositivos en campo                      |
| Administrador del negocio | Web empresarial            | Administra dispositivos, personal y suscripciones                     |
| Firebase                  | API (Alivia)               | Recibe notificaciones push (batería baja, fallas)                     |
| Stripe                    | API (Alivia)               | Procesa pagos de suscripciones                                        |
| Cloudinary                | API (Alivia)               | Almacena fotos y videos subidos                                       |
| SendGrid                  | API (Alivia)               | Envía correos de confirmación y verificación                          |
| Google Maps               | API (Alivia)               | Resuelve la ubicación de la vivienda                                  |
| Microphone device         | Embebido del micrófono     | Envía el audio captado directamente (sin pasar por la API)            |
| Hardware de actuadores    | Embebido de los actuadores | Recibe y ejecuta la acción física directamente (sin pasar por la API) |

**Resumen**

Todo empieza con el visitante, que entra a la Landing Page para conocer la plataforma sin estar registrado y luego se convierte en familiar o cuidador, el rol que le da seguimiento diario a la persona con discapacidad desde la web (para ver información) o desde la app móvil (para monitorear dispositivos). La persona con discapacidad no usa web ni móvil: se comunica dando comandos de voz al dispositivo de micrófono. Del lado operativo, el técnico gestiona instalaciones tanto desde la web empresarial como desde el móvil en campo, y el administrador del negocio trabaja únicamente desde la web empresarial para manejar dispositivos, personal y suscripciones.

En cuanto a los servicios externos, todos pasan por la API central, que es el único punto de salida del sistema: Firebase para notificaciones push, Stripe para pagos, Cloudinary para fotos y videos, SendGrid para correos, y Google Maps para ubicación. La única excepción son los dos hardwares embebidos (micrófono y actuadores), que no pasan por la API porque su comunicación es directa con el hardware físico correspondiente, ya que necesitan responder en tiempo real sin depender de la nube.

### 4.3.4. Software Architecture Deployment Diagram

El diagrama de despliegue describe cómo los contenedores de software se distribuyen en la infraestructura física y en la nube. Muestra los entornos de ejecución, los servicios de azure utilizados y las relaciones de red entre los componentes desplegados, permitiendo comprender las decisiones de infraestructura adoptadas para la plataforma Alivia.

![deployment  Diagram](https://imgur.com/QkCDQHq.png)

**Tabla de despliegue — Sistema Alivia**

| Proveedor / Nodo                               | Contenedor(es) desplegados           | Tipo de servicio                          | Detalle                                                            |
| ---------------------------------------------- | ------------------------------------ | ----------------------------------------- | ------------------------------------------------------------------ |
| Cloudflare Pages - Landing                     | Landing Page                         | Static Hosting                            | Sirve el sitio estático (Astro, TypeScript) a los visitantes       |
| Cloudflare Pages - Web Usuarios                | Web Server (usuarios)                | Static Hosting                            | Entrega el bundle de React a familiares/cuidadores                 |
| Cloudflare Pages - Web Empresa                 | Web Server Empresa                   | Static Hosting                            | Entrega el bundle de Angular a administradores/técnicos            |
| Microsoft Azure - Container Apps               | alivia API                           | PaaS - Compute auto-escalable             | Corre el backend en Java + Spring Boot                             |
| Azure SQL Database                             | PostgreSQL                           | Managed Relational Database               | Base de datos del negocio (perfiles, devices, suscripciones)       |
| MongoDB Atlas                                  | MongoDB                              | Managed NoSQL Cloud Service               | Almacena las peticiones enviadas por los devices                   |
| Computadora Local (Fog Layer) - Edge Actuador  | edge Actuador + sqlite edge actuador | Proceso local                             | Ejecuta acciones (Python/Flask) y guarda permisos localmente       |
| Computadora Local (Fog Layer) - Edge Micrófono | edge Micrófono + sqlite edge devices | Proceso local                             | Transcribe audio con IA (Python/Flask) y valida devices permitidos |
| Computadora Local (Fog Layer) - Broker         | message broker                       | Proceso local                             | Conecta ambos edges sin depender de internet                       |
| Microphone IoT Device                          | Embebido del micrófono               | Embedded Hardware                         | Firmware en C++ que captura el audio físico                        |
| Actuator Hardware Device                       | Embebido de los actuadores           | Embedded Hardware                         | Firmware en C++ que controla el hardware físico (puerta, luz)      |
| User Device - Mobile OS                        | App móvil + SQLite móvil             | iOS / Android Runtime                     | App nativa con persistencia local offline                          |
| User Device - Web Browser                      | Web usuarios + Web empresa           | Navegador (Chrome, Firefox, Safari, Edge) | Renderiza los SPA de React y Angular descargados desde Cloudflare  |

**Resumen por proveedor:**

| Proveedor                     | Responsabilidad principal                                                              |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| Cloudflare                    | Hosting estático de landing page y los dos frontends                                   |
| Microsoft Azure               | Cómputo del backend + base de datos relacional                                         |
| MongoDB Atlas                 | Base de datos NoSQL administrada                                                       |
| Infraestructura local (hogar) | Fog Layer: edges, broker y hardware embebido, todo funcionando sin depender de la nube |
| Dispositivo del usuario       | Ejecuta la app móvil y el navegador donde corren los frontends                         |

<div style="page-break-after: always;"></div>
