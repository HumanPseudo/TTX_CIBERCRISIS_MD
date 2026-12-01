# Reto5_TTX_Operacion_Cadena_Rota

Universidad Nacional Abierta y a Distancia
                                    Vicerrectoría Académica y de Investigación
                            Escuela de Ciencias Básicas, Tecnología e Ingeniería (ECBTI)
                                      Programa: Maestría en Ciberseguridad

                         Guia de aprendizaje - Reto 5 Integrado
                  Simulación de Cibercrisis "Operación Cadena Rota"
                      Ejercicio TTX (Tabletop Exercise) por roles y decisiones críticas

Compromiso de la cadena de suministro de software, pivote a la nube por federación de identidad, envenenamiento de un
       modelo de aprendizaje automático, anclajes fraudulentos en una red de registro distribuido y extorsión.

                               Documento de diseño del escenario - uso docente y de plataforma

               UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 1
## Contenido

            UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 2
## 1. Información general del reto

Aspecto                                     Descripción

Cursos integrados                           Cybersecurity Incident Management and Response (203028119); Seguridad en la
                                            Nube (203028120); Seguridad en el Software (203028124); Aprendizaje Automático
                                            Aplicado a la Ciberseguridad (203028117); Blockchain (203028125); Digital
                                            Forensics (203028123); Administración del Riesgo de Ciberseguridad (203028118).

Estrategia metodológica                     Aprendizaje Basado en Retos (ABR) - Ejercicio de simulación tipo TTX (Tabletop
                                            Exercise).

Tipo de actividad                           Colaborativa - equipos de hasta siete (7) estudiantes, un rol por curso integrado.

Momento de la evaluación                    Final.

Puntaje del reto                            125 puntos (conforme a la rúbrica del Reto 5 de cada curso).

La actividad inicia el                      Lunes, 23 de noviembre de 2026.

La actividad finaliza el                    Domingo, 6 de diciembre de 2026.

Escenario                                   Simulado con apoyo de TIC, desarrollado en una plataforma web. No se utiliza
                                            ninguna máquina virtual ni infraestructura real: todas las evidencias (registros,
                                            correos, capturas y artefactos) se entregan como insumos documentales dentro de
                                            la plataforma, que conserva la traza del ejercicio.

Duración del ejercicio TTX                  Entre 2 y 3 horas en una sesión continua (200 minutos según el cronograma de la
## sección 11.4). La construcción de los informes se realiza en la segunda semana del

                                            momento final.

Roles del equipo                            R1. Coordinador de Respuesta a Incidentes (CRI); R2. Especialista en Seguridad en
                                            la Nube (EN); R3. Especialista en Seguridad del Software (ESS); R4. Especialista en
                                            Datos y Aprendizaje Automático (EDA); R5. Especialista en Registro Distribuido -
                                            Blockchain (ERDL); R6. Especialista en Análisis Forense Digital (EAF); R7. Especialista
                                            en Riesgo y Continuidad (ERC).

Mecánica de decisión                        En cada fase, cada rol responde una pregunta de opción múltiple con única
                                            respuesta y sustenta por escrito la decisión tomada en la plataforma. El uso de
                                            herramientas de IA está permitido bajo el esquema de bitácora descrito en la
## sección 10.3.

## 2. Resultados de aprendizaje que integra el reto

Con el desarrollo de este reto se espera que el equipo evidencie, de manera articulada, los siguientes
resultados de aprendizaje de los siete cursos integrados:

Curso                                        Resultado de aprendizaje articulado

Cybersecurity Incident Management and        Planificar y evaluar la gestión de incidentes de ciberseguridad e implementar
Response (203028119)                         medidas proactivas de inteligencia de amenazas y evaluación de riesgo para
                                             anticipar, contener y responder a incidentes.

Seguridad en la Nube (203028120)             Analizar los sistemas cibernéticos y sus componentes mediante modelos y
                                             herramientas especializadas; implementar componentes de infraestructura en la
                                             nube y mecanismos de seguridad; y aplicar arquitecturas y buenas prácticas de
                                             ciberseguridad en la nube.

Seguridad en el Software (203028124)         Proponer buenas prácticas para el aseguramiento de aplicaciones a partir de
                                             procesos de auditoría y reconocimiento de vulnerabilidades, y construir

                   UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 3
 Curso                                     Resultado de aprendizaje articulado

                                           estrategias técnicas de protección y respuesta articulando marcos defensivos y
                                           ofensivos.

 Aprendizaje Automático Aplicado a la      Evaluar, analizar, diseñar y construir soluciones de ciberseguridad basadas en
 Ciberseguridad (203028117)                aprendizaje automático, considerando riesgos específicos, explicabilidad,
                                           principios éticos y marcos normativos aplicables.

 Blockchain (203028125)                    Argumentar los componentes de una solución tecnológica en blockchain y
                                           proponer soluciones considerando sus características, retos y limitaciones de
                                           seguridad y gobernanza.

 Digital Forensics (203028123)             Integrar métodos y herramientas forenses para identificar, preservar, analizar y
                                           presentar evidencia digital, aplicando cadena de custodia y evaluando el contexto
                                           del incidente dentro de marcos legales y éticos.

 Administración del Riesgo de              Planificar una estrategia de gestión del riesgo y evaluar el nivel de riesgo
 Ciberseguridad (203028118)                mediante el análisis y control de los activos de información, fortaleciendo la
                                           protección y la continuidad del negocio.

## 3. Descripción general del ejercicio y reglas del TTX

El equipo asumirá el rol del Equipo de Respuesta a Incidentes (ERI) de una organización ficticia que enfrenta
una cibercrisis originada en un ataque a la cadena de suministro de software. Una dependencia de terceros
troyanizada, incorporada durante la construcción automatizada, roba los secretos del entorno de integración
continua y, aprovechando una federación de identidad mal configurada, obtiene acceso a la nube. Desde allí el
adversario crea persistencia, envenena el conjunto de datos del modelo antifraude, extrae la identidad
administradora de una red de trazabilidad para anclar documentos fraudulentos y, finalmente, exfiltra
respaldos y exige un pago bajo amenaza de publicación.
El ejercicio se desarrolla como una simulación de mesa (TTX) dentro de una plataforma web que libera de
forma secuencial los inyectos (notificaciones, registros, correos y artefactos simulados), controla el tiempo de
cada fase y conserva la trazabilidad completa de las decisiones del equipo.

Reglas del ejercicio
- No existe infraestructura real. Ninguna decisión se ejecuta sobre sistemas: todas las acciones se declaran,
    se justifican y se documentan sobre los insumos entregados.
- Los inyectos se liberan por fases y en orden. La plataforma no habilita la siguiente fase hasta que estén
    registradas las decisiones de todos los roles, sus sustentaciones y la validación del Coordinador.
- Cada rol es responsable de sus decisiones, pero el Coordinador de Respuesta debe validar la coherencia
    del conjunto: las respuestas contradictorias entre roles penalizan la evaluación de coordinación.
- El tiempo por fase es limitado y lo controla la plataforma (ver cronograma, sección 11.4). La gestión del
    tiempo forma parte de la evaluación de liderazgo y coordinación.
- Se permite el uso de herramientas de IA generativa como apoyo, siempre que se registre en el módulo de
    bitácora de IA de la plataforma (sección 10.3). El uso no declarado se trata conforme al Acuerdo 029 de
    2013.
- Todas las cifras, nombres, dominios y direcciones del escenario son ficticios y con fines exclusivamente
    académicos. Las direcciones IP corresponden a rangos reservados para documentación (RFC 5737).

                 UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 4
## 4. Roles del equipo de respuesta

Cada integrante asume uno de los siguientes roles durante todo el ejercicio. El rol determina las evidencias que
analiza, las preguntas que responde y los registros que alimenta en la plataforma.

 Rol                        Misión en la crisis                  Responsabilidades clave                       Curso que articula

 R1. Coordinador de         Dirigir la respuesta, mantener la    Activar el plan y clasificar la severidad;    Cybersecurity
 Respuesta a Incidentes     trazabilidad de las decisiones y     administrar la línea de tiempo y el           Incident
 (CRI)                      garantizar la coherencia entre       registro de decisiones; coordinar la          Management
                            roles y fases.                       comunicación interna; validar los             (203028119)
                                                                 criterios de cierre de cada fase y el envío
                                                                 final.

 R2. Especialista en        Analizar la telemetría del           Interpretar CloudTrail, IAM y la              Seguridad en la
 Seguridad en la Nube       entorno de nube, identificar la      federación OIDC; identificar                  Nube (203028120)
 (EN)                       ruta de compromiso y proponer        configuraciones inseguras (confianza con
                            la contención y el                   comodín, roles con privilegios amplios,
                            endurecimiento.                      persistencia); proponer contención,
                                                                 erradicación y recuperación cloud;
                                                                 definir el monitoreo reforzado.

 R3. Especialista en        Analizar el vector de la cadena      Analizar la dependencia troyanizada y el      Seguridad en el
 Seguridad del Software     de suministro y las debilidades      hook de instalación; reconocer XXE y          Software
 (ESS)                      del ciclo de vida de desarrollo.     secretos expuestos; proponer SBOM,            (203028124)
                                                                 fijado con integridad, firma y
                                                                 procedencia de artefactos y escaneo de
                                                                 secretos.

 R4. Especialista en        Evaluar el impacto sobre el          Analizar el linaje de datos y las métricas    Aprendizaje
 Datos y Aprendizaje        modelo antifraude y dirigir su       de deriva y recall; identificar el            Automático
 Automático (EDA)           saneamiento.                         envenenamiento y la puerta trasera;           Aplicado a la
                                                                 revertir, reentrenar desde datos limpios      Ciberseguridad
                                                                 y validar con pruebas adversariales.          (203028117)

 R5. Especialista en        Evaluar el abuso de la red de        Analizar los anclajes fraudulentos y la       Blockchain
 Registro Distribuido -     trazabilidad y restablecer su        identidad del MSP comprometida; emitir        (203028125)
 Blockchain (ERDL)          confianza y gobernanza.              compensaciones; migrar a endoso multi
                                                                 organización e identidad en HSM.

 R6. Especialista en        Preservar la evidencia,              Adquirir y hashear evidencias; analizar la    Digital Forensics
 Análisis Forense Digital   reconstruir la línea de tiempo y     captura de tráfico; mantener la cadena        (203028123)
 (EAF)                      sustentar la atribución.             de custodia; elaborar el informe pericial
                                                                 defendible.

 R7. Especialista en        Proteger la continuidad del          Aplicar el BIA (MTD, RTO, RPO);               Administración del
 Riesgo y Continuidad       negocio y gestionar el riesgo y el   recomendar mantener, degradar o               Riesgo de
 (ERC)                      cumplimiento.                        suspender servicios; activar el plan de       Ciberseguridad
                                                                 crisis y las obligaciones regulatorias (Ley   (203028118)
                                                                 1581 de 2012); construir el registro de
                                                                 riesgos y las lecciones aprendidas.

                  UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 5
5. Escenario - Parte 1: contexto organizacional
## 5.1 La organización

TrazaAndina S.A.S. es un proveedor tecnológico colombiano de validación, firma y trazabilidad de documentos
electrónicos (facturación electrónica, documentos de transporte y soportes contables), con sede principal en
Bogotá y centros de operación en Barranquilla y Pereira. Presta servicio a 1.400 empresas facturadoras y
procesa un promedio de 180.000 documentos electrónicos diarios, con picos de 420.000 en cierres de mes. La
compañía cuenta con 410 empleados, de los cuales 30 conforman la Dirección de Tecnología y 7 el equipo de
seguridad de la información.
La organización opera de forma nativa en la nube con un modelo intensivo en automatización:
- Núcleo de validación (crítico): microservicio de validación y firma de documentos desplegado en un
    cluster administrado de contenedores (PaaS), con base de datos relacional gestionada y claves de firma
    custodiadas en un servicio de gestión de claves respaldado por HSM.
- Analítica antifraude: modelo de aprendizaje automático que clasifica documentos sospechosos,
    entrenado de forma periódica a partir de un repositorio de datos y un feature store en la nube.
- Red de trazabilidad: red de registro distribuido permisionada (Hyperledger Fabric) compartida con
    comercios aliados, donde se anclan huellas (hashes) de los documentos validados; la identidad
    administradora del MSP se almacena en un gestor de secretos.
- Canalización CI/CD: construcción y despliegue automatizados con GitHub Actions y acceso a la nube
    mediante federación de identidad (OIDC), sin llaves de larga duración.
- Sistema de conciliación legado (on-premise): aplicación heredada que procesa archivos XML con una
    biblioteca sin soporte y un analizador vulnerable a inyección de entidades externas (XXE), señalada como
    deuda técnica en la última auditoría.
- Gestión y monitoreo: CloudTrail, GuardDuty y un SIEM con cobertura parcial; no existe un registro de
    auditoría a nivel de toda la organización y GuardDuty está habilitado solo en dos de las cinco cuentas.

## 5.2 Situación de gobierno y personas

La empresa se encuentra en proceso de certificación ISO/IEC 27001 y de adopción de un programa de
desarrollo seguro. Existe un plan de continuidad parcialmente documentado: el último BIA definió para el
núcleo de validación de un MTD de 4 horas, RTO de 2 horas y RPO de 15 minutos; el portal de clientes tiene
RTO de 8 horas y el sistema legado de 72 horas. El plan de respuesta a incidentes fue aprobado hace cuatro
meses, pero nunca se ha probado con un ejercicio.
La organización depende de un ecosistema amplio de componentes de software de terceros y mantiene una
cuenta de mantenedor de paquetes públicos usada por un proveedor externo de desarrollo. La verificación de
integridad y procedencia de las dependencias es informal, y la condición de confianza de la federación OIDC fue
configurada con un comodín sobre toda la organización, sin restringir el repositorio, la rama ni el entorno de
despliegue.

## 5.3 Partes interesadas

Junta directiva y gerencia general; CISO y Dirección de Tecnología; Dirección de Datos; Oficial de Protección de
Datos (DPO); empresas facturadoras y comercios aliados de la red de trazabilidad (con acuerdos de nivel de

               UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 6
servicio de disponibilidad del 99,9 %); la DIAN y los operadores de facturación electrónica; usuarios finales; la
Superintendencia de Industria y Comercio (régimen de protección de datos personales, Ley 1581 de 2012); y el
CSIRT sectorial.

6. Escenario - Parte 2: notificación del incidente
Viernes, 19:12. El buzón institucional soc@trazaandina.co recibe el siguiente correo (inyecto I -0, punto de
partida del ejercicio):
 De: alertas@csirt-sectorial.example.org
 Para: soc@trazaandina.co; contacto@trazaandina.co
 Asunto: [TLP:AMBER] Compromiso de cadena de suministro y extorsión - TrazaAndina
 Estimado equipo de seguridad:
 En labores de monitoreo de fuentes abiertas identificamos, hace aproximadamente tres horas, una publicación del actor
 "NullForge" en un sitio de filtración. El actor afirma: (1) haber comprometido su canalización de construcción a través de una
 dependencia de software; (2) poseer una copia de sus respaldos (muestra gratuita de 1.000 registros con datos de empresas
 facturadoras y de documentos); y (3) haber manipulado "su modelo antifraude y su cadena de trazabilidad". Exige un pago en
 criptomoneda en un plazo de 72 horas para no publicar la información.
 De forma paralela, un investigador reportó artefactos de software publicados a nombre de su organización que contienen
 credenciales válidas. Adjuntamos la muestra reportada (con su hash SHA-256) y los indicadores observados. Recomendamos
 activar sus procedimientos de respuesta y confirmar recepción de esta notificación.
 CSIRT Sectorial - Canal de emergencia +57 601 555 0142

Minutos después, el analista de turno del SOC confirma dos señales internas tratadas hasta ahora como
eventos aislados: una alerta del escaner del registro de paquetes por credenciales válidas dentro de un
artefacto publicado, y un reporte de un comercio aliado que no reconoce varios anclajes recientes en la red de
trazabilidad.

7. Escenario - Parte 3: evidencias por recolectar
Durante el ejercicio, la plataforma entregará los siguientes artefactos simulados. El equipo debe recolectarlos,
registrarlos en la cadena de custodia y usarlos como insumo de análisis. Cada evidencia tiene un rol principal
responsable de su interpretación, aunque el análisis es colectivo.

 ID          Artefacto (inyecto)                    Contenido simulado                                       Rol principal

 E1          Registros de la canalización CI/CD     Publicación de la dependencia troyanizada, ejecución     ESS
             (Anexo B1)                             del hook postinstall, conexión saliente, acceso a
                                                    secretos y solicitud del token OIDC durante la
                                                    construcción.

 E2          Registro de actividad de la nube -     AssumeRoleWithWebIdentity desde un repositorio           EN
             CloudTrail (Anexo B2)                  ajeno, creación de rol con privilegios amplios,
                                                    persistencia, envenenamiento del feature store y
                                                    egreso de 62 GB.

 E3          Auditoría de IAM y federación OIDC     Condición de confianza con comodín, enumeración y        EN
             (Anexo B3)                             creación de roles, lectura de la identidad del MSP y
                                                    reducción de la retención de registros.

                  UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 7
 ID         Artefacto (inyecto)                    Contenido simulado                                        Rol principal

 E4         Captura de tráfico de red (Anexo C,    Exfiltración de secretos, balizas de mando y control,     EAF / EN
            PCAP)                                  consulta del dominio de filtración y egreso
                                                   voluminoso de respaldos.

 E5         Indicadores de compromiso (Anexo       IoC mapeados a MITRE ATT&CK y ATLAS: IP,                  Todos
            D)                                     dominios, paquetes, rol malicioso, cuenta externa,
                                                   modelo y dataset envenenados, identidad del MSP.

 E6         Inventario de activos para el BIA      Criticidad, MTD, RTO, RPO, dueño de proceso y             ERC
            (Anexo E)                              compromiso en el incidente por cada activo.

 E7         Análisis estático del paquete          Hallazgos del hook de instalación (ofuscación,            ESS
            comprometido (Anexo F)                 evasión en CI, robo de secretos), XXE y secretos
                                                   embebidos, con el control de SDLC recomendado.

 E8         Telemetría del modelo antifraude       Caída de recall y detección, aumento de deriva y de       EDA
            (Anexo G)                              falsos negativos tras el lote anómalo, y patrón de
                                                   evasión.

 E9         Anclajes de la red de trazabilidad     Transacciones fraudulentas firmadas con la identidad      ERDL
            (Anexo H)                              del MSP, política de endoso de una sola organización
                                                   e imposibilidad de revocar.

 E10        Línea de tiempo forense (Anexo I)      Secuencia reconstruida del incidente con fuente de        EAF
                                                   evidencia, técnica ATT&CK/ATLAS y rol responsable
                                                   por cada evento.

## 7.1 Cadena de custodia (formato obligatorio)

Toda evidencia analizada debe registrarse en el módulo de cadena de custodia de la plataforma, con los
campos siguientes:

 ID evid.        Descripción y fuente                     Hash / identificador    Fecha y hora de          Recolectada por
                                                                                  recolección              (rol)

8. Escenario - Parte 4: requerimientos por rol
La siguiente matriz resume lo que cada rol debe producir a lo largo del ejercicio. Estos productos se registran
en los módulos de la plataforma y constituyen la evidencia evaluable del reto.

 Rol                     Requerimientos (productos mínimos del rol)

 CRI                     1) Acta de activación del incidente: clasificación de severidad, criterios y equipo convocado. 2) Línea
                         de tiempo consolidada del incidente con las decisiones de cada fase y su responsable. 3) Registro de
                         decisiones del equipo con validación de coherencia entre roles. 4) Criterios de cierre de cada fase y
                         del incidente.

 EN                      1) Análisis de la ruta de compromiso en la nube: evidencias (E2, E3) y configuraciones que la
                         hicieron posible. 2) Plan de contención: revocación de sesiones y secretos, corrección de la
                         confianza OIDC y aislamiento, preservando evidencia. 3) Plan de erradicación y endurecimiento:

                UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 8
Rol            Requerimientos (productos mínimos del rol)

               eliminación de la persistencia, revisión de IAM, registro de organización. 4) Esquema de monitoreo
               reforzado.

ESS            1) Análisis del vector de la cadena de suministro (E1, E7): como se introdujo y ejecutó la
               dependencia. 2) Plan de contención de paquetes y tokens. 3) Plan de SDLC seguro: SBOM, fijado
               con integridad, firma y procedencia, escaneo de secretos, corrección del XXE. 4) Verificación de la
               build limpia en la recuperación.

EDA            1) Dictamen de afectación del modelo (E8): linaje, deriva y patrón de evasión. 2) Inventario del dato
               y modelo comprometidos y análisis de impacto. 3) Plan de saneamiento: reversión,
               reentrenamiento desde datos limpios y validación adversarial. 4) Monitoreo indetenible y criterios
               para reactivar el bloqueo automático.

ERDL           1) Dictamen del abuso de la red de trazabilidad (E9): alcance de los anclajes fraudulentos. 2) Análisis
               de la identidad del MSP comprometida y de la política de endoso. 3) Plan de compensación y de
               gobernanza (endoso multiorganización, identidad en HSM). 4) Verificación de integridad del libro
               mayor en la recuperación.

EAF            1) Adquisición y cadena de custodia de las evidencias. 2) Análisis de la captura de tráfico (E4) y
               correlación con IoC (E5). 3) Línea de tiempo forense consolidada (E10). 4) Informe pericial
               defendible con hashes e integridad.

ERC            1) Priorización de procesos según el BIA (E6): MTD, RTO, RPO y recomendación de mantener,
               degradar o suspender. 2) Plan de comunicación de crisis y evaluación del deber de notificación (Ley
               1581 de 2012). 3) Registro de riesgos y tratamiento (Anexo J). 4) Evaluación de cumplimiento de
               RTO/RPO y matriz causa-efecto del post-incidente.

       UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 9
9. Desarrollo del ejercicio: fases, inyectos y decisiones
El ejercicio sigue el ciclo de vida de respuesta a incidentes del NIST SP 800-61r3: detección y análisis,
contención, erradicación, recuperación y actividades post-incidente. En cada fase la plataforma libera los
inyectos indicados, cada rol responde su pregunta de decisión (opción múltiple, única respuesta) y registra su
sustentación escrita. El CRI cierra la fase validando la coherencia del conjunto.

Fase 1. Detección y análisis (35 minutos)
Inyectos liberados: I-0 (correo del CSIRT, sección 6), E1 (Anexo B1), E5 (Anexo D), E6 (Anexo E).
Situación: La notificación externa y las señales internas deben validarse. El equipo debe decidir si se trata de un
incidente real, clasificar su severidad, formular la hipótesis del vector de ataque y priorizar los procesos de
negocio en riesgo, sin alertar al adversario ni contaminar la evidencia.
P1.1 (CRI). Recibida la notificación del CSIRT y la alerta del escaneo del registro de paquetes, la primera acción
del Coordinador de Respuesta es:
    A. Publicar de inmediato un comunicado a los comercios reconociendo la filtración y el pago exigido.
    B. Registrar el evento, convocar al equipo de respuesta, clasificar la severidad preliminar conforme al plan,
    confirmar recepción al CSIRT y ordenar la preservación de la evidencia.
    C. Pagar la extorsión para evitar la publicación mientras se investiga.
    D. Apagar toda la plataforma de validación documental hasta terminar la investigación.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P1.2 (EN). Para validar un posible acceso no autorizado a la nube, la fuente de telemetría que debe priorizarse
es:
    A. Las métricas de CPU y memoria de los nodos del clúster EKS.
    B. El estado de facturación de la cuenta para detectar consumos inusuales.
    C. CloudTrail correlacionado con los eventos AssumeRoleWithWebIdentity y la auditoría de IAM/OIDC,
    contrastados con la condición de confianza del rol de despliegue.
    D. El catálogo de imágenes base del registro de contenedores.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P1.3 (ESS). Ante la alerta de secretos dentro de un paquete publicado, el análisis inicial correcto del Especialista
en Seguridad del Software es:
    A. Reinstalar la dependencia en su equipo para ver si el fallo se reproduce.
    B. Asumir que es un falso positivo del escáner y continuar el despliegue.
    C. Comparar en un entorno aislado el diff de la dependencia frente a la versión anterior, revisar el hook
    postinstall y confirmar el patrón de compromiso de la cadena de suministro preservando el artefacto.
    D. Eliminar el paquete del registro sin conservar copia para que el atacante no lo use.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P1.4 (EDA). La primera señal que debe revisar el Especialista en Datos y Aprendizaje Automático para descartar
afectación del modelo antifraude es:
    A. El costo de cómputo del último reentrenamiento.

                 UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 10
    B. El linaje y la procedencia de los lotes recientes de entrenamiento junto con las métricas de deriva y recall
    respecto a la línea base.
    C. La versión de la librería de aprendizaje automático instalada.
    D. El número de usuarios que consultaron el tablero del modelo.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P1.5 (ERDL). Ante el reporte de anclajes que un comercio aliado no reconoce en la red de trazabilidad, la acción
adecuada del Especialista en Registro Distribuido es:
    A. Detener y reiniciar todos los nodos ordenadores del canal.
    B. Intentar borrar las transacciones sospechosas del libro mayor.
    C. Consultar en modo de solo lectura el historial del chaincode y la identidad firmante de las transacciones,
    sin alterar el ledger, para delimitar el alcance.
    D. Ignorar el reporte porque la cadena de bloques es inmutable y por tanto confiable.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P1.6 (EAF). Antes de iniciar la contención, la prioridad del Especialista en Análisis Forense es:
    A. Adquirir y calcular el hash de las evidencias (registros, captura de tráfico e imagen del contenedor) y
    abrir la cadena de custodia.
    B. Reinstalar el contenedor comprometido para restaurar el servicio cuanto antes.
    C. Entrevistar al exmantenedor del paquete antes de revisar cualquier registro.
    D. Esperar a que termine la contención para recolectar lo que quede.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P1.7 (ERC). Según el BIA vigente (Anexo E), el proceso que debe concentrar la atención inmediata del equipo
es:
    A. El portal de clientes, por su visibilidad pública.
    B. El sistema de conciliación legado, por ser el más antiguo.
    C. La red de trazabilidad, por ser la más novedosa.
    D. La validación y firma de documentos electrónicos (A01/A02), por tener el MTD más bajo (4 h) y el mayor
    impacto operativo, contractual y reputacional.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

Fase 2. Contención (45 minutos)
Inyectos liberados: E2 (Anexo B2), E3 (Anexo B3), E4 (Anexo C). Inyecto I-2: NullForge pública una muestra de
1.000 registros y anuncia que mantiene acceso vigente; el monitoreo detecta una sesión de acceso federado
del atacante en curso.
Situación: Hay acceso adversario potencialmente activo mediante identidad federada y un rol malicioso. El
equipo debe contener sin destruir evidencia y sin exceder el MTD del núcleo de validación. La presión de
comunicación crece: dos empresas facturadoras preguntan por rumores.
P2.1 (CRI). Con una sesión de acceso federado del atacante potencialmente activa, la estrategia de contención
que debe adoptar el equipo es:
    A. Apagado inmediato y total de la nube y del cluster.

                 UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 11
    B. No actuar hasta tener certeza absoluta del alcance.
    C. Contención escalonada: revocar sesiones y credenciales comprometidas, aislar los recursos afectados
    preservando evidencia y mantener el proceso crítico bajo monitoreo reforzado dentro del MTD.
    D. Restaurar de inmediato todos los sistemas desde el último respaldo.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P2.2 (EN). Frente al rol svc-observability-sync, la condición de confianza OIDC con comodín y la sesión vigente,
la acción correcta es:
     A. Esperar a que la sesión caduque sola para no interrumpir despliegues.
     B. Revocar las sesiones activas, restringir la condición de confianza a repositorio, rama y entorno,
     deshabilitar y eliminar el rol malicioso tras tomar una instantánea de su configuración, y rotar los secretos
     expuestos.
     C. Eliminar la cuenta de nube completa junto con todos sus recursos.
     D. Cambiar solo el nombre del rol para ocultarlo del atacante.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P2.3 (ESS). Sobre la dependencia troyanizar y el paquete propio republicado con secretos, corresponde:
    A. Mantener la versión para no romper las integraciones existentes.
    B. Publicar una nueva versión por encima sin retirar la comprometida.
    C. Poner en cuarentena ambos paquetes en el proxy de dependencias, fijar una versión buena conocida
    con verificación de integridad, invalidar las construcciones afectadas, deshabilitar los scripts de instalación
    no auditados y revocar los tokens expuestos.
    D. Revocar únicamente el token de publicación y continuar.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P2.4 (EDA). Confirmada la ingesta de un lote envenenado y la detención del monitoreo de deriva, la contención
del modelo debe:
    A. Seguir usando el modelo v7.3 porque aún opera en producción.
    B. Revertir al último modelo íntegro (v7.2), aislar y poner en cuarentena el feature store, bloquear el lote
    anómalo y reactivar el monitoreo de deriva.
    C. Reentrenar de inmediato con todos los datos disponibles para corregir la deriva.
    D. Eliminar por completo el sistema antifraude mientras se investiga.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P2.5 (ERDL). Ante la entidad administradora del MSP extraída de la bóveda de secretos, la acción de
contención correcta es:
    A. Reutilizar la identidad, pero cambiar solo la contraseña del almacén.
    B. Publicar la clave privada para que pierda valor.
    C. Ignorar el hecho porque el canal es permisionado y cerrado.
    D. Solicitar a la autoridad de certificación del MSP la revocación inmediata de la identidad comprometida,
    emitir una nueva respaldada en HSM y suspender los endosos firmados con la identidad revocada.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

                 UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 12
P2.6 (EAF). Al analizar la captura de tráfico (Anexo C), el hallazgo que confirma la exfiltración y el canal de
mando y control es:
    A. El patrón de balizas periódicas pequeñas hacia 192.0.2.151 y los segmentos voluminosos
    BACKUP_CHUNK hacia 203.0.113.42, coincidentes con los indicadores del Anexo D.
    B. El volumen total de paquetes de difusión de la red interna.
    C. La ausencia de cualquier consulta DNS en la captura.
    D. El uso de HTTPS, que por sí solo prueba que el tráfico es legítimo.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P2.7 (ERC). En materia de continuidad y comunicación durante la contención, la decisión adecuada es:
    A. Guardar silencio absoluto frente a todas las audiencias hasta cerrar el incidente.
    B. Activar el plan de comunicación de crisis: informar a la alta dirección, evaluar con el DPO el deber de
    notificación (Ley 1581 de 2012), responder a los comercios con un mensaje controlado y documentar la
    operación de la validación en modo degradado dentro del RTO.
    C. Publicar en redes el nombre del presunto responsable.
    D. Suspender indefinidamente todos los servicios hasta terminar la investigación.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

Fase 3. Erradicación (35 minutos)
Inyectos liberados: E7 (Anexo F), E8 (Anexo G), E9 (Anexo H). Inyecto I-3: al revisar la nube, el equipo descubre
una función programada que recrea cada hora el rol del atacante, y la publicación no autorizada de un paquete
propio con secretos.
Situación: Con el adversario contenido, el equipo debe eliminar todos los mecanismos de persistencia, cerrar
las causas técnicas del compromiso y decidir qué hacer con el modelo envenenado y con los anclajes
fraudulentos e inmutables de la red de trazabilidad.
P3.1 (CRI). Antes de autorizar la recuperación, la erradicación debe verificarse mediante:
    A. La palabra de cada especialista sin comprobación adicional.
    B. El paso directo a recuperación, pues la contención fue suficiente.
    C. Una lista de verificación cruzada entre roles (persistencia eliminada, accesos federados corregidos,
    secretos rotados, dependencias saneadas, modelo e identidad del MSP restaurados), con constancia en el
    registro de decisiones.
    D. Esperar 30 días de inactividad del atacante.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P3.2 (EN). Sobre la función Lambda que recrea el rol del atacante cada hora, el tratamiento correcto es:
    A. Ejecutarla una vez más para confirmar su comportamiento.
    B. Renombrarla para que el atacante no la encuentre.
    C. Deshabilitar todo el servicio de funciones de la organización.
    D. Exportarla como evidencia con su historial, eliminar la función y la regla programada, corregir la política
    de confianza, revisar todos los roles con privilegios amplios y activar el registro de organización con alertas
    sobre cambios de IAM.

                 UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 13
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P3.3 (ESS). Para erradicar la causa técnica en el ciclo de vida de desarrollo, la medida correcta es:
    A. Mantener el esquema de dependencias actual por compatibilidad.
    B. Generar un inventario de software (SBOM), fijar dependencias con hashes de integridad, exigir firma y
    procedencia de artefactos, prohibir scripts de instalación no auditados, escanear secretos antes de publicar
    y corregir el analizador XML vulnerable a XXE.
    C. Confiar solo en el escaneo manual en la estación del desarrollador.
    D. Sustituir el registro de paquetes por descargas directas desde Internet.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P3.4 (EDA). Sobre el modelo con puerta trasera (v7.3), la recomendación técnica correcta es:
    A. Conservarlo porque su exactitud global sigue siendo alta.
    B. Aplicarle un ajuste fino con los mismos datos para corregir el sesgo.
    C. Descartar v7.3, reentrenar desde un conjunto de datos limpio verificado por linaje, aplicar pruebas
    adversariales y de validación, y conservar el modelo envenenado como evidencia.
    D. Reducir el umbral de detección para compensar los falsos negativos.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P3.5 (ERDL). Respecto a los 1412 anclajes fraudulentos que son inmutables en el libro mayor, lo correcto es:
    A. Intentar reescribir los bloques afectados con la identidad administradora.
    B. Dejar los registros sin acción porque no pueden modificarse.
    C. Emitir transacciones de compensación que marquen los anclajes fraudulentos como inválidos, migrar la
    política de endoso a varias organizaciones y trasladar la identidad del MSP a un módulo de hardware
    seguro.
    D. Eliminar el canal de trazabilidad completo y recrearlo vacío.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P3.6 (EAF). Para sustentar la atribución y la eventual actuación legal, el forense debe:
    A. Consolidar la línea de tiempo del incidente uniendo los registros de la canalización, la nube, la telemetría
    del modelo y los anclajes, correlacionando los indicadores y preservando la cadena de custodia.
    B. Entregar sus conclusiones de memoria sin anexar evidencia.
    C. Publicar los hallazgos en un foro abierto para recibir ayuda.
    D. Borrar los registros ya analizados para liberar espacio.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P3.7 (ERC). La evidencia revela causas organizacionales del incidente. La acción de erradicación que
corresponde a esa dimensión es:
    A. Ninguna: la seguridad de las dependencias es asunto exclusivo de los desarrolladores.
    B. Prohibir contractualmente el uso de software de terceros.
    C. Integrar al SGSI controles de riesgo de la cadena de suministro y de terceros, de accesos federados y de
    gestión de identidades privilegiadas, con revisión periódica y métricas de riesgo residual.
    D. Eliminar todas las integraciones automáticas de la organización.

                 UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 14
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

Fase 4. Recuperación (30 minutos)
Inyectos liberados: Inyecto I-4: se confirma que el egreso de 62 GB incluyo respaldos recientes, que algunos
pudieron ser manipulados y que los anclajes fraudulentos del libro mayor no pueden eliminarse. La gerencia
exige una fecha de retorno a operación normal.
Situación: El equipo debe devolver los servicios a la normalidad de forma segura y verificable, cumpliendo en lo
posible los RTO/RPO del BIA, y definir criterios objetivos de retorno en lugar de ceder a la presión del
calendario.
P4.1 (CRI). El retorno a operación normal debe definirse:
    A. Con una fecha fija exigida por la gerencia, sin condiciones técnicas.
    B. Mediante criterios de salida verificables: integridad de respaldos confirmada, cadena de suministro
    saneada, accesos y secretos rotados, modelo e identidad del MSP restaurados, monitoreo reforzado activo,
    aprobación de los dueños de proceso y una ventana de vigilancia posterior.
    C. Cuando el atacante deje de publicar en el sitio de filtración.
    D. De inmediato, porque cada hora de degradación cuesta más que cualquier riesgo residual.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P4.2 (EN). Ante la posible manipulación de los respaldos exfiltrados, la estrategia de restauración correcta es:
    A. Restaurar el respaldo más reciente sin validación para minimizar la pérdida.
    B. Restaurar sobre los mismos recursos comprometidos para ahorrar tiempo.
    C. Verificar la integridad de los respaldos (hashes y firmas) contra valores de referencia, seleccionar el
    último punto íntegro anterior al compromiso y restaurar en un entorno limpio y endurecido antes de
    redirigir el tráfico.
    D. Descartar todos los respaldos y reconstruir las bases manualmente.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P4.3 (ESS). Para devolver a producción el microservicio de validación de forma segura, corresponde:
    A. Reutilizar la imagen que ya está desplegada para no interrumpir el servicio.
    B. Reconstruir la imagen desde código fuente verificado con la cadena de suministro endurecida, firmarla,
    admitir en el clúster solo imágenes con procedencia valida y confirmar que la imagen en producción
    coincide con el artefacto aprobado.
    C. Desplegar la última versión disponible en el registro público.
    D. Desactivar la verificación de firmas para acelerar el despliegue.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P4.4 (EDA). Antes de reactivar el bloqueo automático del control antifraude, el especialista debe:
    A. Desplegar directamente el modelo v7.3 ya reentrenado sin pruebas.
    B. Desplegar el modelo validado (v7.2 o un reentrenamiento limpio), activar un monitoreo de deriva que el
    operador no pueda detener y probar explícitamente los casos del patrón que evadía la detección antes de
    reactivar el bloqueo.
    C. Confiar en la exactitud global sin pruebas dirigidas.

                 UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 15
    D. Dejar el control en modo informativo de forma indefinida.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P4.5 (ERDL). Para restablecer la confianza en la red de trazabilidad tras el incidente, corresponde:
    A. Reanudar la operación con la identidad administradora anterior.
    B. Verificar la integridad de la cadena de bloques, confirmar que los anclajes de compensación y los nuevos
    registros están endosados por varias organizaciones y reanudar la operación con la identidad reemitida en
    HSM.
    C. Marcar todo el histórico como no confiable y reiniciar el canal.
    D. Permitir que una sola organización siga endosando para agilizar.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P4.6 (EAF). Al cierre de la recuperación, el forense debe producir:
    A. Un resumen verbal para la gerencia sin documento de respaldo.
    B. Un informe pericial con los hallazgos, los hashes de las evidencias, la línea de tiempo y la cadena de
    custodia, redactado de forma clara y técnicamente defendible para su eventual uso legal.
    C. Una publicación en redes con los detalles del ataque.
    D. La eliminación de las evidencias una vez normalizado el servicio.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

P4.7 (ERC). Al cierre de la recuperación, el especialista en riesgo y continuidad debe:
    A. Dar por cumplidos los RTO/RPO sin medición, pues el servicio ya opera.
    B. Duplicar los valores del BIA para que el próximo incidente no los incumpla.
    C. Eliminar el BIA porque no evitó el incidente.
    D. Medir los tiempos reales de recuperación contra los RTO/RPO definidos, documentar y explicar las
    desviaciones y proponer los ajustes al plan de continuidad que alimentarán el post-incidente.
Sustentación obligatoria: justifique su elección en 100-150 palabras, citando al menos un marco de referencia, norma o fuente técnica
(APA 7).

Fase 5. Actividades posts-incidentes (45 minutos)
Situación: con los servicios restablecidos, el equipo debe transformar la crisis en aprendizaje organizacional.
Esta fase no tiene preguntas de opción múltiple: es de construcción colectiva, liderada por el ERC con la
participación de todos los roles, y produce los dos instrumentos siguientes.

## 9.5.1 Matriz causa-efecto

Analice el incidente por categorías (personas, procesos, tecnología, gobernanza y proveedores/terceros),
identificando por cada causa raíz su efecto en la crisis, el control propuesto y el responsable. Se sugiere
apoyarse en un diagrama de Ishikawa o en la técnica de los cinco porqués, e incluir como mínimo ocho causas
distribuidas en al menos cuatro categorías. La primera fila se presenta como ejemplo:

 Categoría           Causa raíz                         Efecto en el incidente             Control o acción             Resp.
                                                                                           propuesta
 Proveedores/terc    Dependencias de software           Una librería troyanizar se         SBOM, fijado con             CISO /
 eros                incorporadas sin verificación de   ejecutó en la construcción y       hashes, firma y              Dir.

                 UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 16
 Categoría            Causa raíz                        Efecto en el incidente             Control o acción           Resp.
                                                                                           propuesta

                      integridad ni procedencia (E1,    robó los secretos del entorno de   procedencia de           Tecnolo
                      E7).                              CI.                                artefactos, y gestión de gía
                                                                                           riesgo de terceros.

## 9.5.2 Lecciones aprendidas y plan de mejora

Consolide el aprendizaje del equipo en el siguiente formato, que debe cerrar con un plan de acción priorizado
(corto, mediano y largo plazo):

 Que funcionó bien?                ¿Qué fallo o pudo hacerse     Que haremos diferente? (acción       Plazo y responsable
                                   mejor?                        concreta)

El post-incidente debe responder, además, tres preguntas de reflexión estratégica: (1) qué capacidades de
resiliencia demostró u omitió la organización según los principios de ISO 22301 y NIST CSF 2.0?; (2) qué papel
jugaron la seguridad de la cadena de suministro, la gestión de identidades federadas y la integridad de los
datos de aprendizaje automático en la magnitud del daño?; y (3) que decisiones del equipo cambiarían si el
incidente volviera a ocurrir?

               UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 17
## 10. Esquema de evaluación

## 10.1 Acta de decisiones (formato por pregunta)

Cada decisión registrada en las fases 1 a 4 debe documentarse en el siguiente formato. Las sustentaciones
constituyen la evidencia principal del razonamiento individual dentro del trabajo colaborativo:

 Pregunta            Rol            Opción elegida    Sustentación (100-150 palabras, con referencia       ¿Validada por el
                                                      APA)                                                 CRI? /
                                                                                                           Observaciones

## 10.2 Correspondencia con la rúbrica del Reto 5 (125 puntos)

El ejercicio se califica con la rúbrica oficial del Reto 5 de cada curso a partir de los registros que la plataforma
conserva. La siguiente tabla indica que registró alimenta cada criterio:

 Criterio de la rúbrica                                           Puntaje      Registro de la plataforma que lo evidencia
                                                                  máx.

 1. Documentación detallada del ejercicio TTX, análisis de        60           Acta de decisiones de las fases 1 a 4, cadena de
 eventos, herramientas y respuestas técnicas                                   custodia, análisis de anexos por rol y línea de
                                                                               tiempo del incidente. Se valora el rigor técnico y
                                                                               el uso de referentes (NIST SP 800-61r3, ISO/IEC
## 27001, ISO 22301, NIST SSDF, SLSA, OWASP,

                                                                               MITRE ATT&CK/ATLAS, documentación de nube
                                                                               y de registro distribuido); mínimo 10 referentes
                                                                               citados por el equipo.

 2. Evaluación de resiliencia, gestión del incidente, liderazgo   30           Registros de la Fase 5: matriz causa-efecto,
 y plan de mejora                                                              lecciones aprendidas y plan de mejora,
                                                                               preguntas de reflexión estratégica y evaluación
                                                                               de RTO/RPO del ERC.

 3. Intervenciones por rol, claridad, coherencia y                20           Trazabilidad individual: participación registrada
 comunicación del equipo                                                       de cada integrante desde su rol, calidad
                                                                               argumentativa de sus sustentaciones y
                                                                               validaciones del CRI.

 4. Visualización del proceso, roles, decisiones y uso de         15           Línea de tiempo del incidente y cadena de
 herramientas                                                                  custodia generadas en la plataforma, con la
                                                                               relación entre evidencias, decisiones por fase,
                                                                               herramientas y los siete cursos integrados, más
                                                                               la bitácora de uso de IA.

## 10.3 Bitácora de uso de inteligencia artificial

El uso de herramientas de IA generativa está permitido como apoyo al análisis, siempre que sea transparente,
crítico y trazable. Cada interacción relevante con una IA debe registrarse en el módulo de bitácora de IA de la
plataforma. La bitácora no penaliza el uso de IA: evalúa la calidad del criterio profesional con el que se usó.

                  UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 18
 N.       Herramienta y rol       ¿Qué se le preguntó?       ¿Por qué?            ¿Que aportó a la       ¿Fue precisa?
                                  (prompt resumido)          (propósito)          decisión?              Correcciones y
                                                                                                         verificación

Criterios de uso aceptable de IA en este reto:
- La IA puede usarse para comprender conceptos, contrastar alternativas o estructurar documentos; no
    puede sustituir la sustentación personal de las decisiones, que debe reflejar el razonamiento del rol.
- Toda salida de la IA debe verificarse contra fuentes técnicas o normativas antes de incorporarse; la
    bitácora debe evidenciar esa verificación.
- No se debe ingresar a la IA información que en un caso real sería confidencial (el escenario es ficticio, pero
    se evalúa el ámbito profesional).
- El uso de IA no declarado en la bitácora, cuando sea evidente en las sustentaciones, se tratará conforme al
    Acuerdo 029 de 2013.

## 11. Registro del ejercicio en la plataforma

La fase de simulación del reto se desarrolla dentro de la plataforma del ejercicio, que conserva la trazabilidad
completa de la actuación de cada integrante. Al ingresar, cada estudiante se autentica y queda vinculado a un
equipo y a un rol. A partir de ese momento, la plataforma registra de forma inalterable la apertura de cada
inyecto y anexo por usuario y rol, la opción seleccionada y la sustentación de cada pregunta con fecha y autor,
las validaciones del CRI, los formularios diligenciados y el tiempo consumido por fase. Sobre esta evidencia el
equipo construye, en la segunda semana, el informe técnico, el informe estratégico y el video de socialización
exigidos por la rúbrica de cada curso.

## 11.1 Registros que el equipo debe completar en la plataforma

 Registro (módulo)                 Fase       Contenido y responsable

 Cadena de custodia                1a3        Una fila por evidencia analizada (E1-E10 y anexos B a J): identificador, fuente,
                                              hash, hora de recolección, rol recolector y observaciones.

 Acta de decisiones                1a4        Pregunta, rol, opción elegida, sustentación de 100 a 150 palabras con al menos
                                              una referencia, y validación del CRI.

 Análisis de anexos por rol        1a4        Hallazgo verificable que cada rol registra a partir de los anexos técnicos, según
                                              el Anexo K, antes de habilitar sus preguntas.

 Línea de tiempo del incidente     1a5        El CRI incorpora los eventos reconstruidos asociando cada uno a la evidencia
                                              que lo respalda (base en el Anexo I).

 Matriz causa-efecto               5          Mínimo ocho causas raíz en al menos cuatro categorías, con efecto, control
                                              propuesto y responsable. La lidera ERC.

 Lecciones aprendidas y plan de    5          Qué funcionó, qué fallo, que se hará diferente, con plazo y responsable; más
 mejora                                       las tres preguntas de reflexión estratégica.

 Bitácora de uso de IA             Todas      Un registro por cada interacción relevante con una herramienta de IA, según la
## sección 10.3.

                 UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 19
## 11.2 Evidencia individual y evidencia colectiva

La evidencia individual está constituida por las decisiones, sustentaciones y registros firmados por cada usuario
desde su rol; la evidencia colectiva, por los registros de construcción conjunta (línea de tiempo, matriz causa-efecto y lecciones aprendidas) y por la coherencia entre las decisiones de los siete roles en cada fase. La
ausencia de actividad registrada de un integrante equivale al nivel "no presentado" de la rúbrica para ese
estudiante.

## 11.3 Reglas de uso de la plataforma

- La simulación se realiza en una sola sesión continua. La plataforma controla el tiempo de cada fase
    conforme al cronograma de la sección 11.4.
- Los inyectos y anexos se liberan de forma secuencial: el equipo no accede a los insumos de una fase antes
    de cerrar la anterior.
- Las respuestas y sustentaciones se guardan de forma definitiva al confirmarlas. Si el equipo cambia de
    criterio, lo documenta en el registro de la fase siguiente.
- El CRI debe validar las decisiones de los demás roles antes de que la plataforma habilite el cierre de la
    fase.
- Toda la actividad queda registrada con usuario, fecha y hora.

## 11.4 Cronograma del ejercicio (200 minutos)

 Momento                                  Duración          Actividad en la plataforma

 Inducción                                15 min            Ingreso, verificación de equipo y rol, lectura del escenario base
                                                            (secciones 5 y 6) y de las reglas.

 Fase 1 - Detección y análisis            35 min            Inyectos I-0, E1, E5 y E6; decisiones P1.1 a P1.7 y apertura de la
                                                            cadena de custodia.

 Fase 2 - Contención                      45 min            Inyectos E2, E3, E4 e I-2; decisiones P2.1 a P2.7.

 Fase 3 - Erradicación                    35 min            Inyectos E7, E8, E9 e I-3; decisiones P3.1 a P3.7.

 Fase 4 - Recuperación                    30 min            Inyecto I-4; decisiones P4.1 a P4.7, criterios de cierre y línea de
                                                            tiempo consolidada.

 Fase 5 - Post-incidente                  45 min            Matriz causa-efecto, lecciones aprendidas, plan de mejora y
                                                            cierre de la bitácora de IA.

 Cierre                                   5 min             Verificación de registros completos y envío final del ejercicio por
## parte del CRI.

## 12. Situaciones de orden académico

Considere que en el Acuerdo 029 del 13 de diciembre de 2013, artículo 99, se consideran faltas que atentan
contra el orden académico, entre otras: literal e) "El plagiar, es decir, presentar como de su propia autoría la
totalidad o parte de una obra, trabajo, documento o invención realizado por otra persona. Implica también el
uso de citas o referencias falsas, o proponer citas donde no haya coincidencia entre ella y la referencia", y

                 UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 20
literal f) "El reproducir, o copiar con fines de lucro, materiales educativos o resultados de productos de
investigación, que cuentan con derechos intelectuales reservados para la Universidad".
Las sanciones académicas a las que se enfrentara el estudiante son: a) en los casos de fraude académico
demostrado, la calificación será de cero puntos, sin perjuicio de la sanción disciplinaria correspondiente; b) en
los casos de plagio demostrado, cualquiera sea su naturaleza, la calificación será de cero puntos, sin perjuicio
de la sanción disciplinaria correspondiente.

              UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 21
Anexos técnicos del ejercicio (insumos para el equipo)
Los siguientes anexos son los insumos documentales que la plataforma entrega al equipo en la fase
correspondiente. Se descargan como archivos independientes para su análisis: registros en CSV/JSON, una
captura de tráfico en formato PCAP (que se abre en Wireshark), la lista de indicadores de compromiso, el
inventario de activos, la telemetría del modelo, los anclajes de la red de trazabilidad, la línea de tiempo forense
y el registro de riesgos. Todos los datos son ficticios; las direcciones IP corresponden a rangos reservados para
documentación (RFC 5737).

 Anexo (archivo)                                   Formato             Rol(es) que lo analiza(n)

 B1 - Registros de la canalización CI/CD           CSV                 ESS / CRI
 (anexo_B1_pipeline_cicd.csv)

 B2 - Registro de actividad de la nube -           JSON                EN
 CloudTrail (anexo_B2_cloudtrail.json)

 B3 - Auditoria de IAM y federacion OIDC           CSV                 EN
 (anexo_B3_iam_oidc_audit.csv)

 C - Captura de tráfico de red                     PCAP (Wireshark)    EAF / EN
 (anexo_C_captura_trafico.pcap)

 D - Indicadores de compromiso                     CSV                 Todos
 (anexo_D_indicadores_de_compromiso.csv)

 E - Inventario de activos para el BIA e IR        CSV                 ERC
 (anexo_E_inventario_activos_BIA_IR.csv)

 F - Análisis estático del paquete                 CSV                 ESS
 comprometido
 (anexo_F_analisis_estatico_paquete.csv)

 G - Telemetria del modelo antifraude              CSV                 EDA
 (anexo_G_telemetria_modelo_ml.csv)

 H - Anclajes de la red de trazabilidad            CSV                 ERDL
 (anexo_H_anclajes_fabric.csv)

 I - Línea de tiempo forense                       CSV                 EAF / CRI
 (anexo_I_timeline_forense.csv)

 J - Registro de riesgos                           CSV                 ERC
 (anexo_J_registro_riesgos.csv)

## Anexo B1. Registros de la canalización CI/CD

Extracto de eventos de construcción y despliegue. Analice la publicación de la dependencia desde una IP no
habitual, la ejecución de un hook postinstall no declarado, la conexión saliente durante la instalación, la
exposición de secretos a todos los pasos del job y la solicitud del token OIDC. Preguntas guía: ¿qué evento
rompe la cadena de confianza del build? ¿Qué control habría detenido la ejecución del script de instalación?

## Anexo B2. Registro de actividad de la nube (CloudTrail)

Operaciones relevantes sobre IAM, almacenamiento, funciones, el modelo y los secretos. Observe el
AssumeRoleWithWebIdentity desde un repositorio ajeno, la creación del rol con privilegios amplios y confianza
externa, la función de persistencia, el envenenamiento del feature store, la lectura de la identidad del MSP y el
egreso de 62 GB. Correlacione cada evento con su hora y su IP de origen.

                   UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 22
## Anexo B3. Auditoría de IAM y federación OIDC

Detalle de la condición de confianza con comodín sobre la organización y la secuencia de enumeración,
creación y abuso de roles. Preguntas guía: ¿por qué la condición de confianza es insegura? cómo debería
restringirse (repositorio, rama, entorno)?

## Anexo C. Guia de la captura de tráfico (PCAP)

El archivo se abre en Wireshark. Contiene tráfico simulado de exfiltración de secretos, balizas de mando y
control, consulta del dominio de filtración y egreso voluminoso de respaldos. Filtros sugeridos: ip.addr ==
203.0.113.42 (exfiltracion, segmentos BACKUP_CHUNK), ip.addr == 192.0.2.151 (balizas de C2 periódicas),
dns.qry.name contains "nullforge" o "cdn-telemetry". Preguntas guía: ¿qué distingue una baliza de C2 de una
petición legítima? ¿Cómo se relacionan las IP con los indicadores del Anexo D?

## Anexo D. Indicadores de compromiso (IoC)

Lista de IoC mapeados a técnicas de MITRE ATT&CK y de MITRE ATLAS (envenenamiento de datos y de
modelo). El equipo debe usarlos para la búsqueda retrospectiva (threat hunting) y para las reglas de detección
del monitoreo reforzado.

## Anexo E. Inventario de activos para el BIA y la respuesta a incidentes

Base para la priorización de la Fase 1 y la recuperación de la Fase 4. Incluye criticidad, confidencialidad, MTD,
RTO, RPO, dueño de proceso y compromiso en el incidente por cada activo.

## Anexo F. Análisis estático del paquete comprometido

Informe de hallazgos (no es código ejecutable). Resume el comportamiento observado de la dependencia
troyanizada: hook de instalación, ofuscación por cadenas codificadas, evasión condicionada al entorno de CI,
robo de secretos y egreso de red, además del XXE del sistema legado y los secretos embebidos en el paquete
propio republicado. Cada hallazgo incluye el control del ciclo de vida de desarrollo seguro recomendado.

## Anexo G. Telemetría del modelo antifraude

Serie temporal de métricas del modelo (tasa de detección, falsos negativos, precisión, recall y puntaje de
deriva) antes y después del lote envenenado y de la detención del monitoreo. Permite evidenciar la puerta
trasera y el patrón de evasión.

## Anexo H. Anclajes de la red de trazabilidad

Extracto de transacciones del canal permisionado: anclajes fraudulentos firmados con la identidad del MSP
comprometida, política de endoso de una sola organización e intento de revocación rechazado por la
inmutabilidad del libro mayor.

## Anexo I. Línea de tiempo forense

Secuencia reconstruida del incidente con la fuente de evidencia, la técnica ATT&CK/ATLAS y el rol responsable
por cada evento. Es la base para la línea de tiempo del CRI y para el informe pericial del EAF.

## Anexo J. Registro de riesgos

Riesgos identificados a partir del incidente, con amenaza, vulnerabilidad, probabilidad, impacto, nivel
inherente, control actual, control propuesto, responsable y norma de referencia. Insumo del ERC para el
tratamiento del riesgo y el plan de mejora.

              UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 23
## Anexo K. Tareas de análisis de los anexos por rol

Para orientar el uso de los insumos, cada rol debe producir un hallazgo verificable a partir de los anexos antes
de responder sus preguntas de decisión:
- ESS: a partir de B1 y F, reconstruir como la dependencia troyanizada se instaló y ejecuto en el build y que
    secretos quedaron expuestos.
- EN: correlacionar B2 y B3 para reconstruir la secuencia OIDC -> creación de rol -> persistencia ->
    exfiltración e identificar la condición de confianza insegura.
- EAF: con C e I, confirmar el C2 y la exfiltración y consolidar la línea de tiempo, verificando los hashes de las
    evidencias.
- EDA: con G y D, demostrar el envenenamiento del modelo y delimitar el lote y el patrón de evasión.
- ERDL: con H y D, listar los anclajes fraudulentos y evaluar el compromiso de la identidad del MSP y la
    política de endoso.
- ERC: con E y J, seleccionar los procesos críticos y los RTO/RPO en riesgo y priorizar el tratamiento del
    riesgo.
- CRI: consolidar los hallazgos en la línea de tiempo, verificando que cada decisión se apoye en al menos un
## anexo.

              UNAD - ECBTI - Maestría en Ciberseguridad - Reto 5 Integrado TTX "Operación Cadena Rota" | Página 24
