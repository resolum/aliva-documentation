# Conclusiones

## Conclusiones y Recomendaciones

Alivia parte de una problemática respaldada tanto por información estadística como por evidencia cualitativa. En el Perú, más de 3,2 millones de personas presentan alguna discapacidad permanente y una proporción importante requiere apoyo para realizar actividades cotidianas. Las entrevistas efectuadas confirmaron que las personas con discapacidad motora severa enfrentan dificultades para controlar elementos básicos de su hogar, como luces, puertas y ventanas, mientras que sus familiares o cuidadores experimentan una carga física y emocional constante. Esta doble validación demuestra que la propuesta responde a una necesidad real y relevante.

A partir de estos hallazgos, el equipo definió una propuesta de valor centrada en la autonomía: un ecosistema de asistencia y automatización del hogar que permite ejecutar acciones mediante comandos de voz y que conserva sus funciones esenciales aun cuando no existe conexión a Internet. El procesamiento local, la confirmación audible de las acciones y el almacenamiento temporal de eventos responden directamente a las necesidades de accesibilidad, seguridad y confianza identificadas durante la investigación con los usuarios.

El proceso de Requirements Elicitation & Analysis permitió transformar la problemática en requisitos funcionales y no funcionales concretos. Los requisitos abarcan el control del entorno, la solicitud de auxilio, las alertas para cuidadores, la supervisión remota, la operación sin conexión, la contratación, la instalación y el mantenimiento del servicio. Asimismo, las historias de usuario, los escenarios de aceptación y el Product Backlog mantienen la trazabilidad entre las necesidades de las personas, los objetivos del negocio y las capacidades que debe implementar el sistema.

La aplicación de Attribute-Driven Design permitió identificar como atributos de calidad prioritarios la disponibilidad, el rendimiento, la usabilidad, la confiabilidad, la seguridad y la observabilidad. Estos atributos se tradujeron en decisiones como el procesamiento Edge, el almacenamiento local, la comunicación mediante MQTT, los mecanismos de failover, el control de acceso basado en roles, la trazabilidad de eventos y el uso de umbrales de confianza para evitar la ejecución de comandos ambiguos. De este modo, la arquitectura propuesta se encuentra alineada con la necesidad de ofrecer una respuesta rápida y segura dentro del hogar.

El Strategic Domain-Driven Design y el Design-Level Event Storming permitieron organizar el dominio en responsabilidades diferenciadas, identificar actores, comandos, eventos, políticas, agregados y sistemas externos, así como reconocer situaciones críticas que deben resolverse antes de la implementación. El Domain Message Flow Modeling y los Bounded Context Canvases, junto con el Context Mapping, permitieron además definir con mayor detalle los contratos y las relaciones entre contextos. Los contextos de gestión de identidad, perfiles, pagos y suscripciones, comunicaciones, gestión de bienes, telemetría, soporte técnico, asistencia médica, analíticas, gestión del negocio y capital humano establecen una base adecuada para reducir el acoplamiento y facilitar la evolución independiente de las distintas capacidades de Alivia.

Finalmente, la arquitectura de software implementada integra aplicaciones web y móviles, servicios centrales en la nube y una capa local formada por componentes Edge, un broker de mensajería y dispositivos IoT. Esta distribución permite combinar la administración y supervisión remota con la continuidad local de las funciones esenciales. En el plano de infraestructura, se seleccionó **Microsoft Azure** como proveedor de nube para el despliegue del backend (`alivia-web-services` en _Azure App Service_, con imágenes gestionadas en _Azure Container Registry_) y de la base de datos relacional transaccional (_Azure Database for PostgreSQL - Servidores flexibles_), complementado por _Cloudflare Pages_ para los frontends y _MongoDB Atlas_ para la telemetría IoT, todo ello aprovisionado mediante Infraestructura como Código con _Terraform_ y automatizado con _GitHub Actions_.

La elección de **Microsoft Azure** frente a **Oracle Cloud Infrastructure (OCI)** respondió a criterios técnicos, operativos y económicos concretos:

- **Disponibilidad de créditos académicos y menor fricción de aprovisionamiento:** El acceso a la suscripción _Azure for Students_ permitió levantar servicios gestionados sin exigir validación financiera restrictiva ni enfrentar las limitaciones de capacidad en capas gratuitas (_Always Free_) que suelen presentarse al aprovisionar instancias en regiones con alta demanda dentro de Oracle Cloud.
- **Ecosistema PaaS gestionado para el stack del proyecto:** Azure ofrece servicios nativos y listos para producción —como _Azure App Service_, _Azure Container Registry_ y _Azure Database for PostgreSQL_— que simplifican la operación de una API en Spring Boot y su base relacional frente a la mayor carga de configuración de infraestructura base o redes que implicaría Oracle Cloud.
- **Control presupuestario y dimensionamiento en niveles básicos:** A través de planes _Free/Basic (B1)_ y herramientas como _Azure Cost Management_, el equipo pudo acotar el gasto mensual, establecer alertas de consumo y preservar la viabilidad económica del proyecto.

No obstante, la viabilidad definitiva del ecosistema completo dependerá de validar el comportamiento integrado del sistema con hardware físico real y con usuarios pertenecientes a los segmentos objetivo, especialmente en condiciones de ruido, pérdida de conectividad, fallos de dispositivos y situaciones de emergencia.

#### Recomendaciones para las siguientes etapas:

- **Depurar la trazabilidad de requisitos y el Product Backlog:** Revisar la numeración de historias técnicas y requisitos entre capítulos para eliminar desfases de identificadores y posibles duplicidades, manteniendo una matriz de trazabilidad actualizada entre objetivos de negocio, requisitos, historias de usuario, escenarios de calidad y componentes desplegados.

- **Ejecutar pruebas de resiliencia y conmutación offline:** Someter el ecosistema a escenarios de pérdida de Internet, desconexión de Wi-Fi, conmutación hacia Bluetooth Low Energy (BLE), indisponibilidad del broker, agotamiento de batería, falla de sensores, bloqueo de actuadores y reinicio del nodo Edge, garantizando que la sincronización posterior hacia el backend en Azure y MongoDB Atlas sea idempotente.

- **Evaluar la experiencia de uso con personas con discapacidad y cuidadores:** Verificar en sesiones de campo la claridad de las confirmaciones auditivas, la facilidad de configuración y la legibilidad de las alertas push y vistas web, asegurando que muestren prioritariamente a la persona asistida, el tipo de necesidad, la severidad, la hora y la acción esperada.

- **Definir y validar el protocolo crítico de solicitudes de auxilio:** Este debe contemplar reconocimiento prioritario, confirmación local inmediata, reintentos, escalamiento hacia cuidadores alternativos y un comportamiento seguro cuando no exista conectividad externa o el cuidador principal no responda.

- **Auditar continuamente la seguridad y privacidad conforme a la Ley N.º 29733:** Mantener el cifrado en tránsito y en reposo, el almacenamiento seguro de contraseñas, el control de acceso por roles (RBAC), la trazabilidad de operaciones y una política clara de conservación y eliminación de registros, evitando almacenar grabaciones de audio sin consentimiento explícito.

- **Ejecutar un piloto controlado en viviendas reales antes del lanzamiento comercial:** Medir en condiciones cotidianas la reducción de intervenciones del cuidador, el porcentaje de actividades realizadas autónomamente, el tiempo de respuesta, la disponibilidad sin conexión y la percepción de seguridad y autonomía de ambos segmentos.

- **Establecer procedimientos operativos de instalación y soporte:** Documentar guías de instalación, calibración acústica, mantenimiento preventivo, diagnóstico remoto mediante telemetría y reemplazo de equipos, asegurando que los actuadores permanezcan siempre en un estado seguro ante fallas eléctricas o mecánicas.

- **Sostener la participación continua de usuarios y cuidadores:** Incorporar la retroalimentación de las entrevistas de validación y las pruebas heurísticas en cada ciclo evolutivo, comprobando que las decisiones técnicas y de infraestructura se traduzcan efectivamente en mayor autonomía y menor carga de cuidado.

## Video About-the-Team

<div style="page-break-after: always;"></div>
