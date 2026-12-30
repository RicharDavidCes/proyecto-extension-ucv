# Especificaciones de Casos de Uso de Negocio (CUN)

**Proyecto:** Sistema de Gestión para la Coordinación de Extensión  
**Institución:** Universidad Central de Venezuela (UCV) — Facultad de Ciencias — Escuela de Computación  
**Asignatura:** Ingeniería del Software (Semestre 2-2026)  
**Metodología:** RUP — Disciplina de Modelado de Negocio  
**Diagrama asociado:** [`cun-general.puml`](./cun-general.puml)

---

## 1. Roles del Modelo de Negocio

### 1.1 Actores de Negocio (Externos a la Coordinación)

Son los roles u organizaciones externas al límite de la Coordinación de Extensión que inician los procesos de negocio o reciben valor observable de ellos. Son los únicos actores representados en el diagrama `cun-general.puml`.

| Actor de Negocio | Descripción |
|---|---|
| **Interesado / Cliente** | Persona natural, empresa privada u organismo público que consulta la oferta de instalaciones, solicita cotizaciones, contrata el alquiler de espacios físicos (para cursos cortos, actos de grado, conferencias, ferias académicas o reuniones corporativas) y realiza los pagos correspondientes. |
| **Entidad Académica / Co-organizador** | Escuelas, institutos, departamentos, autoridades de la Facultad u organizaciones aliadas que habilitan/proveen instalaciones físicas a la Coordinación o promueven y co-organizan eventos académicos (congresos, jornadas científicas, simposios). |
| **Ponente / Participante** | Autor, ponente, tallerista o charlista que postula trabajos académicos (resúmenes, artículos, carteles/pósteres) para ser evaluados, aprobados y programados en la agenda de un evento académico. |
| **Administración / Auditoría de Facultad** | Dependencia administrativa o ente contralor externo a la Coordinación encargado de supervisar, recibir reportes y auditar los ingresos financieros percibidos por concepto de arrendamiento de espacios y servicios asociados. |

### 1.2 Trabajadores de Negocio (Internos de la Coordinación)

Son los roles internos que ejecutan las actividades dentro de la Coordinación de Extensión para dar cumplimiento a cada Caso de Uso de Negocio. Según RUP, no se muestran como actores en el diagrama de CUN, sino en las especificaciones de flujo y en el Modelo de Análisis de Negocio.

| Trabajador de Negocio | Responsabilidad dentro de los procesos |
|---|---|
| **Coordinador / Administrador de Extensión** | Administra el catálogo de espacios y tarifas vigentes, gestiona el perfilamiento histórico de interesados, emite cotizaciones, aprueba solicitudes de alquiler, concilia ingresos, emite comprobantes y coordina la agenda general de eventos. |
| **Personal Operativo** | Verifica las condiciones de adecuación y dotación de equipos de los espacios, brinda soporte logístico durante la ejecución de los alquileres contratados y apoya en la preparación de salones y recursos para eventos académicos. |
| **Comité Organizador** | Apoya la definición logística de los eventos académicos y evalúa/aprueba los trabajos académicos postulados por los ponentes. |

---

## 2. Especificación de Casos de Uso de Negocio

---

### CUN-01: Mantener Oferta de Espacios y Equipamiento

- **Vertiente operativa:** Alquiler de Espacios Físicos
- **Actor de Negocio:** Entidad Académica / Co-organizador
- **Trabajadores de Negocio:** Coordinador / Administrador de Extensión, Personal Operativo
- **Propósito:** Registrar, caracterizar y mantener actualizado el catálogo público y comercial de los espacios físicos disponibles en la Facultad (laboratorios de computación, salas de reuniones, auditorios, aulas especializadas), detallando su aforo, condiciones de adecuación, mobiliario, equipamiento tecnológico y tarifas vigentes.

#### Precondiciones
- Existe un espacio físico perteneciente a la Facultad susceptible de ser incorporado, actualizado o retirado de la oferta de la Coordinación de Extensión.

#### Flujo de Trabajo Básico
1. La **Entidad Académica / Co-organizador** notifica a la Coordinación la disponibilidad de un nuevo espacio físico, un cambio en sus condiciones o una modificación en su dotación o normativa de uso.
2. El **Personal Operativo** inspecciona el espacio para relevar su capacidad máxima de aforo, condiciones de adecuación (climatización, iluminación, accesibilidad) y el inventario de materiales, mobiliario y equipos tecnológicos (proyectores, estaciones de trabajo, sistemas de audio, conectividad).
3. El **Coordinador de Extensión** registra o actualiza la ficha del espacio con los datos relevados y establece o actualiza la tarifa vigente aplicable según la categoría del espacio y servicios asociados.
4. El **Coordinador de Extensión** publica la información actualizada en el catálogo comercial de oferta de la Coordinación.

#### Flujos Alternos
- **FA-1 (Espacio no apto o en mantenimiento):** Si el Personal Operativo detecta fallas de adecuación o equipamiento que impiden el uso del espacio, el Coordinador marca el espacio como no disponible temporalmente y lo oculta del catálogo comercial hasta que sea habilitado nuevamente.
- **FA-2 (Actualización periódica de tarifas):** El Coordinador actualiza las tarifas vigentes sin cambios físicos en el espacio, manteniendo las cotizaciones ya aprobadas bajo la tarifa pactada previamente.

#### Postcondiciones
- **Éxito:** El catálogo de oferta refleja con precisión los espacios, equipamiento, condiciones y tarifas vigentes disponibles para alquiler y eventos.
- **Alterna:** El espacio permanece inhabilitado temporalmente para nuevas reservas hasta resolver las observaciones operativas.

#### Reglas de Negocio
- **RN-01:** Todo espacio ofertado debe especificar obligatoriamente su capacidad máxima de aforo, condiciones de adecuación y dotación tecnológica/mobiliaria.
- **RN-02:** El retiro o inhabilitación de un espacio no debe afectar registros históricos de alquileres o eventos ya realizados.

#### Entidades de Negocio Involucradas
`Espacio Físico`, `Equipamiento / Mobiliario`, `Tarifa`, `Catálogo de Oferta`.

---

### CUN-02: Alquilar Espacio Físico

- **Vertiente operativa:** Alquiler de Espacios Físicos
- **Actor de Negocio:** Interesado / Cliente
- **Trabajadores de Negocio:** Coordinador / Administrador de Extensión, Personal Operativo
- **Propósito:** Gestionar el ciclo de vida completo de una solicitud de arrendamiento de instalaciones físicas de la Facultad, desde la consulta del catálogo y perfilamiento del interesado hasta la cotización, reserva, aprobación formal, pago y seguimiento de la ejecución del evento contratado.

#### Precondiciones
- Existe un catálogo de espacios ofertables con tarifas vigentes (`CUN-01`).

#### Flujo de Trabajo Básico
1. El **Interesado / Cliente** consulta el catálogo público de oferta de espacios y solicita información o disponibilidad para una fecha, horario y tipo de actividad (curso corto, acto de grado, conferencia, feria académica o reunión corporativa).
2. El **Coordinador de Extensión** registra o actualiza la ficha de perfilamiento histórico del interesado (persona natural, empresa privada u organismo público).
3. El **Coordinador de Extensión** verifica la disponibilidad del espacio solicitado en el calendario institucional para garantizar que no existan solapamientos con otros alquileres ni con eventos académicos.
4. Confirmada la disponibilidad, el **Coordinador de Extensión** elabora y entrega una cotización según las tarifas vigentes y los servicios/equipos requeridos, generando una **reserva temporal** sobre el espacio y horario al confirmarse la solicitud.
5. El **Coordinador de Extensión** evalúa la solicitud y realiza la **aprobación formal**, confirmando la reserva del espacio y registrando el estado financiero inicial como *Pendiente*.
6. El **Interesado / Cliente** realiza el abono o pago total acordado; el **Coordinador de Extensión** registra y verifica el pago (actualizando el estado a *Abonado* o *Liquidado*) y emite el comprobante correspondiente.
7. En la fecha programada, el **Personal Operativo** verifica la adecuación y dotación del espacio, entrega las instalaciones al cliente y realiza el seguimiento logístico durante la ejecución y cierre de la actividad contratada.

#### Flujos Alternos
- **FA-1 (Espacio no disponible / solapamiento):** En el paso 3, si el espacio ya está reservado o asignado a un evento académico en ese bloque horario, el Coordinador propone espacios o fechas alternativas. Si el interesado no acepta, la solicitud se cierra sin concretar alquiler, conservando igualmente su ficha en el registro histórico.
- **FA-2 (Solicitud rechazada o desistimiento):** Si el Interesado desiste de la cotización o el Coordinador rechaza la solicitud en el paso 5, se cancela la reserva temporal y se libera el espacio en el calendario; la ficha del interesado y el historial de la solicitud se conservan.
- **FA-3 (Liquidación de saldo pendiente):** Si el pago inicial correspondió a un abono (*Abonado*), el Interesado liquida el saldo restante antes de la ejecución de la actividad; el Coordinador actualiza el estado del pago a *Liquidado* y emite el comprobante final.

#### Postcondiciones
- **Éxito:** El evento contratado se ejecuta en el espacio reservado sin solapamientos, el pago queda registrado y el historial del cliente queda actualizado.
- **Alterna:** El espacio queda liberado en el calendario y se conserva la ficha histórica del interesado aunque no haya concretado el alquiler.

#### Reglas de Negocio
- **RN-03 (Integridad de disponibilidad):** No puede aprobarse ni reservarse un espacio físico en una fecha y bloque horario que se solape con otra reserva vigente o con un evento académico planificado.
- **RN-04 (Registro histórico):** Todo interesado que consulte o solicite alquiler debe quedar registrado en la ficha histórica, independientemente de si concreta o no el arrendamiento.
- **RN-05 (Ciclo de estados de pago):** Todo arrendamiento aprobado debe rastrear su estado financiero como *Pendiente*, *Abonado* o *Liquidado*.

#### Entidades de Negocio Involucradas
`Interesado / Cliente`, `Solicitud de Alquiler`, `Cotización`, `Reserva`, `Pago`, `Comprobante`, `Calendario de Disponibilidad`.

---

### CUN-03: Conciliar y Auditar Ingresos Financieros

- **Vertiente operativa:** Alquiler de Espacios Físicos
- **Actor de Negocio:** Administración / Auditoría de Facultad
- **Trabajadores de Negocio:** Coordinador / Administrador de Extensión
- **Propósito:** Conciliar los ingresos percibidos por concepto de arrendamiento de espacios y servicios asociados, monitorear los estados de cuenta y generar los reportes administrativos necesarios para la rendición de cuentas y auditoría financiera de la Coordinación de Extensión.

#### Precondiciones
- Existen operaciones de arrendamiento registradas con movimientos o estados de pago asociados (`CUN-02`).

#### Flujo de Trabajo Básico
1. La **Administración / Auditoría de Facultad** solicita la rendición de cuentas periódica o inicia una auditoría financiera de los recursos captados por la Coordinación de Extensión.
2. El **Coordinador de Extensión** recopila y verifica los registros de ingresos percibidos por alquileres y servicios asociados del período solicitado.
3. El **Coordinador de Extensión** concilia los pagos registrados (verificando sus estados: *Pendiente*, *Abonado* y *Liquidado*) contra los comprobantes emitidos y los soportes bancarios/administrativos correspondientes.
4. El **Coordinador de Extensión** consolida y emite los reportes administrativos y financieros de ingresos captados, cuentas por cobrar y conciliación del período.
5. La **Administración / Auditoría de Facultad** revisa los reportes y comprobantes de respaldo, validando la conformidad de los recursos financieros gestionados.

#### Flujos Alternos
- **FA-1 (Discrepancia en conciliación):** Si se detecta una diferencia entre un comprobante emitido, el estado de pago registrado y el soporte financiero, el Coordinador documenta la observación, verifica el soporte con la operación correspondiente y realiza el ajuste administrativo auditado antes de cerrar el reporte.
- **FA-2 (Cuentas pendientes de cobro):** Si existen alquileres con saldo en estado *Pendiente* o *Abonado* al cierre del período, el Coordinador los refleja explícitamente en el reporte como cuentas por cobrar para su seguimiento.

#### Postcondiciones
- **Éxito:** Los ingresos del período quedan conciliados, documentados y entregados a la Administración / Auditoría de Facultad con trazabilidad completa.
- **Alterna:** Las discrepancias o saldos pendientes quedan registrados con observaciones para su regularización.

#### Reglas de Negocio
- **RN-06 (Trazabilidad financiera):** Todo ingreso reportado debe estar respaldado por un comprobante emitido y vinculado a una solicitud de alquiler aprobada.
- **RN-07 (Monitoreo de estados):** El reporte financiero debe discriminar claramente los montos en estado *Pendiente*, *Abonado* y *Liquidado*.

#### Entidades de Negocio Involucradas
`Pago`, `Comprobante`, `Reporte Administrativo / Financiero`, `Conciliación`, `Solicitud de Alquiler`.

---

### CUN-04: Organizar Evento Académico

- **Vertiente operativa:** Organización y Apoyo de Eventos Académicos
- **Actor de Negocio:** Entidad Académica / Co-organizador
- **Trabajadores de Negocio:** Coordinador / Administrador de Extensión, Personal Operativo, Comité Organizador
- **Propósito:** Planificar y coordinar integralmente la logística de eventos académicos propios o co-organizados por la Facultad (congresos, jornadas científicas, simposios), incluyendo la conformación de comités, el cronograma general, la asignación de salones paralelos, los bloques horarios y los recursos de apoyo.

#### Precondiciones
- Existe una iniciativa institucional o acuerdo de co-organización para realizar un evento académico en la Facultad.
- Existe información actualizada de los espacios físicos y su equipamiento (`CUN-01`).

#### Flujo de Trabajo Básico
1. La **Entidad Académica / Co-organizador** presenta a la Coordinación la propuesta y requerimientos del evento académico (tipo de evento, fechas tentativas, modalidades de actividades como ponencias, carteles, charlas magistrales o talleres, y requerimientos logísticos).
2. El **Coordinador de Extensión** verifica la disponibilidad en el calendario institucional para las fechas solicitadas, asegurando que no haya solapamiento con alquileres comerciales ni con otros eventos académicos.
3. El **Coordinador de Extensión** y el **Comité Organizador** definen la estructura del evento: cronograma general, bloques horarios, conformación de comités organizadores/evaluadores y asignación de salones paralelos según aforo y equipamiento.
4. El **Coordinador de Extensión** bloquea formalmente los espacios físicos y bloques horarios en el calendario institucional.
5. El **Coordinador de Extensión** asigna formalmente los recursos de apoyo necesarios (equipos audiovisuales, conectividad, señalización y soporte técnico en sala) para cada salón paralelo, en coordinación con el **Personal Operativo**, quien se encarga de su preparación y supervisión durante la ejecución del evento.
6. La **Entidad Académica / Co-organizador** recibe y valida el plan logístico y cronograma base del evento, habilitando la fase de recepción de trabajos y participantes (`CUN-05`).

#### Flujos Alternos
- **FA-1 (Conflicto de disponibilidad de salones):** Si alguno de los salones requeridos presenta solapamiento en el calendario, el Coordinador redistribuye los bloques horarios o propone salones alternativos con equipamiento equivalente junto con el Comité Organizador.
- **FA-2 (Ajuste del cronograma o recursos):** Ante cambios en el número de actividades aprobadas o imprevistos operativos, el Coordinador y el Personal Operativo reasignan salones paralelos o bloques horarios, validando nuevamente la ausencia de solapamientos y notificando a la Entidad Co-organizadora.

#### Postcondiciones
- **Éxito:** El evento académico cuenta con comités definidos, salones paralelos reservados sin solapamientos, cronograma general con bloques horarios y recursos de apoyo asignados.
- **Alterna:** La planificación queda en revisión hasta acordar fechas o espacios disponibles.

#### Reglas de Negocio
- **RN-08 (Integridad de reservas en eventos):** La asignación de salones paralelos y bloques horarios de un evento académico comparte el mismo calendario de disponibilidad que los alquileres comerciales para impedir solapamientos.
- **RN-09 (Adecuación de recursos):** Cada salón asignado debe contar con capacidad de aforo y equipamiento compatible con el tipo de actividad programada (ponencia, taller, charla magistral o exposición de carteles).

#### Entidades de Negocio Involucradas
`Evento Académico`, `Cronograma`, `Bloque Horario`, `Comité Organizador`, `Espacio Físico`, `Recurso de Apoyo`, `Calendario de Disponibilidad`.

---

### CUN-05: Postular y Programar Trabajo Académico

- **Vertiente operativa:** Organización y Apoyo de Eventos Académicos
- **Actor de Negocio:** Ponente / Participante
- **Trabajadores de Negocio:** Comité Organizador, Coordinador / Administrador de Extensión
- **Propósito:** Recibir, inscribir, evaluar y controlar las participaciones académicas (resúmenes, artículos, carteles/pósteres, talleres o charlas magistrales) junto con los datos de sus autores y presentadores, vinculando cada actividad aprobada a un espacio físico y bloque horario dentro de la agenda oficial del evento.

#### Precondiciones
- El evento académico ha sido organizado y cuenta con cronograma base, bloques horarios y salones disponibles (`CUN-04`).
- Se encuentra abierto el período de recepción e inscripción de trabajos académicos.

#### Flujo de Trabajo Básico
1. El **Ponente / Participante** postula su trabajo académico (resumen, artículo, cartel/póster o propuesta de taller/charla) y suministra sus datos de identificación, rol (autor, ponente, tallerista o charlista) y datos de coautores si aplica.
2. El **Coordinador de Extensión** registra la inscripción del trabajo y de los presentadores asociados al evento académico correspondiente.
3. El **Comité Organizador** evalúa el trabajo académico postulado según los criterios científicos y temáticos del evento y emite su dictamen de aprobación.
4. Una vez aprobado el trabajo, el **Coordinador de Extensión** asigna la actividad aprobada a un espacio físico y bloque horario libre dentro de la agenda del evento, garantizando que no existan solapamientos de sala ni de presentador.
5. El **Coordinador de Extensión** notifica la aprobación y publica la programación asignada (espacio, fecha y bloque horario) para consulta del **Ponente / Participante**.

#### Flujos Alternos
- **FA-1 (Trabajo rechazado):** En el paso 3, si el Comité Organizador no aprueba el trabajo postulado, se registra el dictamen de rechazo y se notifica al Ponente / Participante; la actividad no se programa en la agenda del evento.
- **FA-2 (Trabajo aprobado con observaciones):** Si el Comité solicita correcciones antes de la aceptación definitiva, se notifica al Ponente para que remita la versión corregida dentro del plazo establecido y se reanuda la evaluación en el paso 3.
- **FA-3 (Reprogramación de bloque horario):** Si un ponente notifica un conflicto justificado de horario o el salón requiere cambio, el Coordinador reasigna la actividad a otro bloque horario/salón disponible sin solapamientos y actualiza la agenda del evento.

#### Postcondiciones
- **Éxito:** El trabajo académico y sus presentadores quedan inscritos, aprobados y vinculados a un espacio físico y bloque horario específico dentro de la agenda oficial del evento.
- **Alterna:** El trabajo queda registrado con estado rechazado o pendiente de corrección, sin ocupar espacio en la agenda.

#### Reglas de Negocio
- **RN-10 (Exclusividad de programación):** Solo los trabajos académicos formalmente aprobados por el Comité Organizador pueden ser vinculados a un espacio y bloque horario dentro de la agenda del evento.
- **RN-11 (Cero solapamientos en agenda):** No se pueden programar dos actividades simultáneas en el mismo espacio físico y bloque horario, ni programar al mismo ponente en dos bloques horarios simultáneos.

#### Entidades de Negocio Involucradas
`Trabajo Académico`, `Autor / Presentador`, `Evaluación / Dictamen`, `Agenda del Evento`, `Bloque Horario`, `Espacio Físico`.

---

## 3. Decisiones de Diseño y Justificación Técnica (RUP)

Con el fin de garantizar el rigor metodológico exigido en la **Entrega 1 (RUP)** y facilitar la trazabilidad hacia el Modelo de Dominio y los Casos de Uso del Sistema, se documentan las siguientes decisiones de diseño aplicadas en `01-modelo-negocio`:

1. **Separación estricta entre Actores de Negocio y Trabajadores de Negocio (Regla RUP):**
   En el Modelo de Casos de Uso de Negocio (`cun-general.puml`), únicamente se modelan **Actores de Negocio externos** al límite de la Coordinación de Extensión. Los roles internos mencionados en el enunciado (*Coordinador/Administrador de Extensión*, *Personal Operativo* y *Comités Organizadores*) son **Trabajadores de Negocio** que operan dentro de la organización; por ello, no se incluyen como actores en el diagrama de CUN, sino que se documentan en las especificaciones de flujo de trabajo (y corresponderán luego al Modelo de Análisis de Negocio y como actores de software en `03-casos-de-uso`).

2. **Trazabilidad de los Actores de Negocio frente al enunciado:**
   - **Textuales:** `Interesado / Cliente` y `Ponente / Participante` se tomaron directamente de la definición de roles del enunciado (págs. 1 y 2).
   - **Inferidos del contexto institucional:** `Entidad Académica / Co-organizador` se derivó de la referencia explícita a *"eventos propios o co-organizados por la Facultad"* y la administración de las instalaciones de la Facultad (pág. 1); `Administración / Auditoría de Facultad` se derivó del requerimiento explícito de *"emitir comprobantes o reportes administrativos y facilitar la auditoría financiera de los recursos captados por la Coordinación de Extensión"* (pág. 2). Esto evita el error metodológico de asignar procesos externos a empleados internos.

3. **Nomenclatura orientada a procesos de negocio y alcance correcto de cada actor:**
   Se evitó el uso genérico de verbos tipo CRUD (*"Gestionar..."*) en los nombres de los CUN y se aseguró que ningún actor externo aparezca vinculado a tareas administrativas internas que no le corresponden. En particular, `Interesado / Cliente` se vincula exclusivamente con `CUN-02: Alquilar Espacio Físico` (donde consulta el catálogo y realiza sus pagos como parte del proceso), y **no** con `CUN-01` (mantenimiento del catálogo) ni con `CUN-03` (conciliación y auditoría financiera).

4. **Evitar descomposición funcional (`CUN` de punta a punta):**
   Cada uno de los 5 CUN corresponde 1 a 1 con los 5 procesos clave definidos en el enunciado y entrega un valor observable de negocio. Requisitos transversales como *"garantizar la integridad de los datos de disponibilidad para evitar solapamientos"* no se modelaron como un CUN separado (lo cual sería descomposición funcional en RUP), sino como **reglas de negocio transversales** (`RN-03`, `RN-08`, `RN-11`) y actividades internas dentro de `CUN-02`, `CUN-04` y `CUN-05`.

5. **Uso de notación oficial RUP para Modelado de Negocio en PlantUML:**
   Se empleó la notación nativa `actor/` y `usecase/` (símbolos con barra diagonal) para diferenciar inequívocamente el **Modelo de Negocio** de los **Casos de Uso del Sistema** (`docs/03-casos-de-uso/casos-uso-sistema.puml`), manteniendo asociaciones limpias sin sobrecargar el diagrama con texto o relaciones `<<include>>`/`<<extend>>` artificiales entre procesos independientes.

6. **Ubicación de `CUN-01` dentro del paquete *Alquiler de Espacios Físicos* y su reutilización en eventos académicos:**
   Aunque la información de espacios y equipamiento mantenida en `CUN-01` también sirve de insumo para `CUN-04` (*Organizar Evento Académico*) al asignar salones paralelos y recursos de apoyo, `CUN-01` se ubicó dentro de la vertiente **Alquiler de Espacios Físicos** porque el enunciado establece explícitamente que su propósito principal es conformar *"el catálogo público o comercial que la Coordinación ofrecerá a los solicitantes"* (pág. 1). De esta manera se respetan fielmente las dos grandes vertientes operativas definidas en el enunciado sin crear un tercer paquete artificial, documentando explícitamente la reutilización compartida de los espacios mediante las precondiciones de `CUN-04` y las entidades de negocio comunes (`Espacio Físico`, `Calendario de Disponibilidad`).
