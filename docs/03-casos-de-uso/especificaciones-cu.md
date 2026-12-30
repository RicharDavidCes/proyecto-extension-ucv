# Especificaciones de Casos de Uso del Sistema

**Proyecto:** Sistema de Gestión de la Coordinación de Extensión – Facultad de Ciencias (UCV)  
**Metodología:** RUP (Fase de Inicio / Elaboración)

---

## Módulo 0: Seguridad / Acceso

### CU00_01_Iniciar_sesion – Iniciar sesión
* **Actor(es):** Interesado / Cliente, Coordinador / Administrador de Extensión, Personal Operativo, Ponente / Participante.
* **Precondiciones:** El usuario posee una cuenta registrada en el sistema con un rol asignado.
* **Flujo Básico:**
  1. El usuario accede a la pantalla de inicio de sesión.
  2. El sistema solicita las credenciales (correo/usuario y contraseña).
  3. El usuario ingresa sus datos y selecciona *Ingresar*.
  4. El sistema valida las credenciales y verifica el rol del usuario.
  5. El sistema concede acceso y redirige al panel correspondiente según el rol.
* **Flujos Alternativos / Excepciones:**
  * **4a. Credenciales inválidas:** El sistema muestra un mensaje de error e impide el acceso sin revelar si falló el usuario o la contraseña.
  * **4b. Campos vacíos:** El sistema solicita completar ambos campos antes de validar.
* **Postcondiciones:** El usuario inicia sesión de forma autenticada con los permisos de su rol.

---

## Módulo 1: Gestión de Espacios y Catálogo

### CU01_01_Registrar – Registrar espacio físico
* **Actor(es):** Coordinador / Administrador de Extensión.
* **Precondiciones:** El usuario ha iniciado sesión con rol de Coordinador / Administrador de Extensión.
* **Flujo Básico:**
  1. El Coordinador selecciona la opción para registrar un nuevo espacio físico.
  2. El sistema muestra el formulario de registro.
  3. El Coordinador ingresa los datos del espacio: nombre/identificador, tipo (auditorio, laboratorio, sala, aula), capacidad máxima de aforo, condiciones de adecuación (climatización, iluminación, accesibilidad) y equipamiento/mobiliario inicial.
  4. El sistema valida que los campos obligatorios estén completos y que no exista otro espacio con el mismo identificador.
  5. El Coordinador confirma el registro.
  6. El sistema guarda el nuevo espacio y lo habilita en el catálogo público.
* **Flujos Alternativos / Excepciones:**
  * **4a. Datos incompletos o inválidos:** El sistema resalta los campos con error e indica qué debe corregirse sin guardar el registro.
  * **4b. Espacio duplicado:** El sistema notifica que ya existe un espacio con ese identificador y solicita ingresar uno distinto.
* **Postcondiciones:** El espacio físico queda registrado en el sistema y disponible para configuración de tarifas y consulta en el catálogo.

---

### CU01_02_Actualizar – Actualizar equipamiento y mobiliario
* **Actor(es):** Coordinador / Administrador de Extensión, Personal Operativo.
* **Precondiciones:** El usuario ha iniciado sesión con el rol correspondiente y existen espacios físicos registrados.
* **Flujo Básico:**
  1. El usuario accede al módulo de espacios y selecciona un espacio físico existente.
  2. El sistema muestra la ficha actual del espacio junto con su lista de mobiliario, materiales y equipos tecnológicos (proyectores, estaciones de trabajo, sistemas de audio, conectividad).
  3. El usuario agrega, modifica o actualiza el estado del equipamiento o mobiliario.
  4. El sistema valida los cambios ingresados.
  5. El usuario confirma la actualización.
  6. El sistema guarda los nuevos datos y actualiza la ficha del espacio en el catálogo.
* **Flujos Alternativos / Excepciones:**
  * **4a. Datos inválidos o campo vacío:** El sistema notifica el error y solicita corregir la información antes de guardar.
* **Postcondiciones:** La dotación de equipamiento y mobiliario del espacio queda actualizada en el sistema.

---

### CU01_03_Gestionar_tarifas – Gestionar tarifas de alquiler
* **Actor(es):** Coordinador / Administrador de Extensión.
* **Precondiciones:** El usuario ha iniciado sesión como Coordinador y existen espacios físicos registrados.
* **Flujo Básico:**
  1. El Coordinador accede al módulo de tarifas y selecciona un espacio o categoría de espacio.
  2. El sistema muestra las tarifas vigentes asociadas.
  3. El Coordinador ingresa o modifica el monto por bloque horario/día y la fecha de vigencia.
  4. El sistema valida que el monto sea un valor numérico positivo.
  5. El Coordinador guarda los cambios.
  6. El sistema actualiza la tarifa vigente para futuras cotizaciones.
* **Flujos Alternativos / Excepciones:**
  * **4a. Monto inválido:** El sistema muestra un mensaje de error indicando que la tarifa debe ser mayor que cero.
* **Postcondiciones:** Las nuevas tarifas quedan activas y serán utilizadas automáticamente al generar cotizaciones.

---

### CU01_04_Consultar – Consultar catálogo público de espacios
* **Actor(es):** Interesado / Cliente.
* **Precondiciones:** Existen espacios físicos registrados y habilitados en el sistema.
* **Flujo Básico:**
  1. El Cliente accede al catálogo público de espacios.
  2. El sistema muestra el listado de espacios disponibles con su capacidad, tipo y características principales.
  3. El Cliente puede aplicar filtros (por capacidad, tipo de espacio o equipamiento) o seleccionar un espacio específico.
  4. El sistema despliega el detalle completo del espacio seleccionado (condiciones de adecuación, mobiliario y equipos).
* **Flujos Alternativos / Excepciones:**
  * **3a. Sin resultados:** El sistema informa que no hay espacios que coincidan con los filtros seleccionados.
* **Postcondiciones:** El Cliente visualiza la información detallada del catálogo de espacios sin modificar datos en el sistema.

---

## Módulo 2: Alquileres y Finanzas

### CU02_01_Consultar_calendario – Consultar calendario de disponibilidad
* **Actor(es):** Interesado / Cliente, Personal Operativo.
* **Precondiciones:** Existen espacios registrados en el sistema.
* **Flujo Básico:**
  1. El usuario accede a la vista del calendario de disponibilidad.
  2. El usuario selecciona un espacio físico y un rango de fechas.
  3. El sistema muestra los bloques horarios ocupados, reservados temporalmente y disponibles.
* **Flujos Alternativos / Excepciones:**
  * **2a. Rango de fechas inválido:** El sistema notifica el error y solicita un rango válido.
* **Postcondiciones:** El usuario visualiza la disponibilidad actualizada del espacio seleccionado.

---

### CU02_02_Verificar – Verificar disponibilidad
* **Actor(es):** Interesado / Cliente, Coordinador / Administrador de Extensión (indirectos; incluido por **CU02_03_Solicitar**, **CU03_04_Asignar_logistica** y **CU04_03_Asignar_horario**).
* **Precondiciones:** Se ha seleccionado un espacio físico, una fecha y un bloque horario específico.
* **Flujo Básico:**
  1. El sistema consulta las reservas temporales, alquileres aprobados y eventos académicos programados para ese espacio y fecha.
  2. El sistema comprueba que no exista solapamiento con el bloque horario solicitado.
  3. El sistema devuelve el resultado de disponibilidad al caso de uso principal.
* **Flujos Alternativos / Excepciones:**
  * **2a. Solapamiento detectado:** El sistema informa que el bloque ya está ocupado y bloquea la continuación del proceso.
* **Postcondiciones:** Se confirma si el espacio está libre u ocupado para el bloque horario indicado.

---

### CU02_03_Solicitar – Solicitar alquiler de espacio
* **Actor(es):** Interesado / Cliente.
* **Precondiciones:** El usuario ha iniciado sesión en el sistema, tiene su perfil/ficha registrada (ver **CU02_10_Gestionar_ficha**) y existen espacios habilitados en el catálogo.
* **Flujo Básico:**
  1. El Cliente selecciona un espacio del catálogo y elige la fecha y el bloque horario deseado.
  2. El sistema ejecuta **CU02_02_Verificar (Verificar disponibilidad)** para comprobar que no exista solapamiento con otros alquileres o eventos académicos.
  3. El sistema ejecuta **CU02_04_Cotizar (Generar cotización)** calculando el monto según las tarifas vigentes y los servicios asociados.
  4. El sistema muestra el resumen de la solicitud y el monto cotizado al Cliente.
  5. El Cliente confirma la solicitud.
  6. El sistema registra la solicitud en estado *Pendiente* y bloquea temporalmente el espacio.
* **Flujos Alternativos / Excepciones:**
  * **2a. Espacio ocupado (solapamiento):** El sistema notifica el choque de horario y sugiere otros bloques horarios o espacios disponibles.
  * **3a. Tarifa no configurada:** El sistema informa que el espacio no posee tarifa vigente y no permite continuar hasta que el Coordinador la asigne.
* **Postcondiciones:** Queda registrada la solicitud temporal en estado *Pendiente* y el bloque horario queda reservado a la espera de aprobación formal.

---

### CU02_04_Cotizar – Generar cotización
* **Actor(es):** Interesado / Cliente (indirecto; incluido por **CU02_03_Solicitar**).
* **Precondiciones:** El espacio físico seleccionado tiene tarifas vigentes configuradas.
* **Flujo Básico:**
  1. El sistema obtiene la tarifa vigente del espacio físico seleccionado.
  2. El sistema multiplica la tarifa por la cantidad de bloques horarios/días solicitados y suma los servicios adicionales si aplica.
  3. El sistema genera y devuelve el desglose del monto total cotizado.
* **Flujos Alternativos / Excepciones:**
  * **1a. Tarifa no encontrada:** El sistema notifica que no existe una tarifa vigente para ese espacio.
* **Postcondiciones:** Se obtiene el monto estimado de la solicitud de alquiler.

---

### CU02_05_Evaluar_solicitud – Evaluar solicitud de alquiler
* **Actor(es):** Coordinador / Administrador de Extensión.
* **Precondiciones:** El usuario ha iniciado sesión como Coordinador y existen solicitudes de alquiler en estado *Pendiente*.
* **Flujo Básico:**
  1. El Coordinador accede al listado de solicitudes pendientes y selecciona una para revisar.
  2. El sistema muestra los datos del Interesado/Cliente, el espacio solicitado, el bloque horario y la cotización generada.
  3. El Coordinador verifica la información y selecciona la opción *Aprobar*.
  4. El sistema actualiza el estado de la solicitud a *Aprobada* y notifica al Cliente para proceder con el pago.
* **Flujos Alternativos / Excepciones:**
  * **3a. Solicitud rechazada:** El Coordinador selecciona *Rechazar* e ingresa el motivo del rechazo. El sistema cambia el estado a *Rechazada*, libera el bloque horario reservado temporalmente y notifica al Cliente.
* **Postcondiciones:** La solicitud cambia de estado a *Aprobada* (confirmando la reserva) o *Rechazada* (liberando la disponibilidad del espacio).

---

### CU02_06_Registrar_pago – Registrar pago
* **Actor(es):** Coordinador / Administrador de Extensión.
* **Precondiciones:** El usuario ha iniciado sesión como Coordinador y existe una solicitud de alquiler aprobada con saldo pendiente o abonado.
* **Flujo Básico:**
  1. El Coordinador busca la solicitud de alquiler correspondiente y selecciona *Registrar pago*.
  2. El sistema muestra el monto total cotizado, el saldo pendiente y el historial de abonos.
  3. El Coordinador ingresa el monto pagado, la fecha, el método de pago y el número de referencia.
  4. El sistema valida que el monto ingresado sea positivo y no exceda el saldo pendiente.
  5. El Coordinador confirma el registro del pago.
  6. El sistema registra la transacción y actualiza el estado financiero a *Liquidado* (si se completó el total).
  7. *(Opcional)* Si el Coordinador desea entregar el recibo al momento, el sistema extiende a **CU02_07_Emitir (Emitir comprobante de pago)**.
* **Flujos Alternativos / Excepciones:**
  * **4a. Monto excede el saldo o es inválido:** El sistema rechaza el registro e informa el error.
  * **6a. Pago parcial:** Si el monto pagado es menor al saldo pendiente, el sistema actualiza el estado a *Abonado* y recalcula el saldo restante.
* **Postcondiciones:** El pago queda conciliado en el registro financiero y el estado del alquiler se actualiza a *Abonado* o *Liquidado*.

---

### CU02_07_Emitir – Emitir comprobante de pago
* **Actor(es):** Coordinador / Administrador de Extensión (extiende a **CU02_06_Registrar_pago**).
* **Precondiciones:** Se ha registrado un pago (abono o liquidación) asociado a una solicitud de alquiler.
* **Flujo Básico:**
  1. El Coordinador selecciona la opción de emitir comprobante o recibo de pago.
  2. El sistema recopila los datos de la transacción (cliente, espacio, monto pagado, referencia, fecha y estado del pago).
  3. El sistema genera el comprobante administrativo listo para visualización, impresión o exportación.
* **Flujos Alternativos / Excepciones:**
  * **2a. Error al generar documento:** El sistema informa que no pudo generarse el comprobante e invita a reintentar.
* **Postcondiciones:** El comprobante queda emitido y asociado al historial financiero de la solicitud.

---

### CU02_08_Consultar_Estado – Consultar estado de solicitud y pago
* **Actor(es):** Interesado / Cliente.
* **Precondiciones:** El usuario ha iniciado sesión como Interesado / Cliente y tiene al menos una solicitud registrada.
* **Flujo Básico:**
  1. El Cliente accede a la sección de sus solicitudes.
  2. El sistema muestra la lista de solicitudes con su estado actual (*Pendiente*, *Aprobada*, *Rechazada*) y estado de pago (*Pendiente*, *Abonado*, *Liquidado*).
  3. El Cliente selecciona una solicitud para ver el detalle de la cotización y los pagos registrados.
* **Flujos Alternativos / Excepciones:**
  * **1a. Sin solicitudes registradas:** El sistema muestra un mensaje indicando que aún no existen solicitudes asociadas a su cuenta.
* **Postcondiciones:** El Cliente consulta la información actualizada de sus solicitudes y pagos.

---

### CU02_09_Supervisar – Supervisar ejecución del evento
* **Actor(es):** Personal Operativo.
* **Precondiciones:** El usuario ha iniciado sesión como Personal Operativo y existe un alquiler o evento programado para la fecha.
* **Flujo Básico:**
  1. El Personal Operativo consulta la agenda del día y selecciona el evento o alquiler en curso.
  2. El sistema muestra la ficha del espacio, el equipamiento asignado y el horario.
  3. El Personal Operativo registra el estado de verificación del equipamiento, la asistencia/inicio y cualquier incidencia ocurrida durante la ejecución.
  4. El sistema guarda el registro de seguimiento.
* **Flujos Alternativos / Excepciones:**
  * **3a. Falla en equipamiento o incidencia:** El sistema permite adjuntar una observación detallada y notifica al Coordinador de Extensión.
* **Postcondiciones:** Queda guardado el historial de ejecución e incidencias del evento contratado.

---

### CU02_10_Gestionar_ficha – Gestionar ficha de interesado
* **Actor(es):** Coordinador / Administrador de Extensión, Interesado / Cliente.
* **Precondiciones:** El usuario ha iniciado sesión en el sistema.
* **Flujo Básico:**
  1. El usuario accede a la sección de registro o perfilamiento de interesados.
  2. El sistema muestra el formulario con los datos del interesado (tipo: persona natural, empresa privada u organismo público; identificación, contacto e historial).
  3. El usuario registra o actualiza la información del perfil.
  4. El sistema valida que los campos obligatorios estén completos y sin duplicados.
  5. El sistema guarda los cambios en la ficha histórica del interesado.
* **Flujos Alternativos / Excepciones:**
  * **4a. Datos incompletos o duplicados:** El sistema indica el error y solicita corregir antes de guardar.
* **Postcondiciones:** La ficha histórica del interesado queda registrada o actualizada en el sistema, haya concretado o no un alquiler previo.

---

### CU02_11_Reportes – Generar reportes financieros y administrativos
* **Actor(es):** Coordinador / Administrador de Extensión.
* **Precondiciones:** El usuario ha iniciado sesión como Coordinador y existen registros de solicitudes y/o pagos en el sistema.
* **Flujo Básico:**
  1. El Coordinador accede al módulo de reportes financieros y administrativos.
  2. El sistema muestra los filtros disponibles (rango de fechas, estado de pago, tipo de espacio o cliente).
  3. El Coordinador selecciona los criterios deseados y solicita generar el reporte.
  4. El sistema recopila y consolida los ingresos percibidos, saldos pendientes y abonos registrados.
  5. El sistema muestra el reporte en pantalla con opción de exportación para auditoría financiera.
* **Flujos Alternativos / Excepciones:**
  * **4a. Sin registros en el período:** El sistema informa que no existen movimientos que coincidan con los filtros seleccionados.
* **Postcondiciones:** Se genera el reporte administrativo/financiero para facilitar la auditoría de los recursos captados.

---

## Módulo 3: Eventos Académicos

### CU03_01_Crear – Crear evento académico
* **Actor(es):** Coordinador / Administrador de Extensión.
* **Precondiciones:** El usuario ha iniciado sesión con rol de Coordinador / Administrador de Extensión.
* **Flujo Básico:**
  1. El Coordinador selecciona la opción para crear un nuevo evento académico (congreso, jornada científica, simposio).
  2. El sistema despliega el formulario de creación.
  3. El Coordinador ingresa nombre del evento, tipo, descripción, fechas de inicio y fin, y modalidad.
  4. El sistema valida que las fechas sean coherentes (la fecha de fin no puede ser anterior a la de inicio).
  5. El Coordinador guarda el evento.
  6. El sistema registra el evento en el sistema.
* **Flujos Alternativos / Excepciones:**
  * **4a. Fechas inválidas:** El sistema notifica el error en el rango de fechas y solicita corregirlo.
* **Postcondiciones:** El evento académico queda creado y listo para la asignación de comités, cronograma y logística.

---

### CU03_02_Asignar_comites – Asignar comités organizadores
* **Actor(es):** Coordinador / Administrador de Extensión.
* **Precondiciones:** El usuario ha iniciado sesión como Coordinador y existe un evento académico creado.
* **Flujo Básico:**
  1. El Coordinador selecciona un evento académico y accede a la pestaña de comités organizadores.
  2. El sistema muestra los comités actuales (si existen).
  3. El Coordinador crea o selecciona un comité (ej. Académico, Logístico) y agrega los datos de sus integrantes y roles.
  4. El sistema valida que no haya campos obligatorios vacíos.
  5. El Coordinador guarda la asignación.
* **Flujos Alternativos / Excepciones:**
  * **4a. Integrante duplicado o datos incompletos:** El sistema notifica el error y solicita corregir antes de guardar.
* **Postcondiciones:** Los comités organizadores quedan vinculados al evento académico.

---

### CU03_03_Definir – Definir cronograma del evento
* **Actor(es):** Coordinador / Administrador de Extensión.
* **Precondiciones:** El usuario ha iniciado sesión como Coordinador y existe un evento académico creado.
* **Flujo Básico:**
  1. El Coordinador selecciona un evento académico y abre la sección de cronograma.
  2. El sistema muestra el calendario comprendido entre las fechas de inicio y fin del evento.
  3. El Coordinador define los bloques horarios generales para cada día del evento (ponencias, carteles, charlas magistrales, talleres).
  4. El sistema valida que los bloques horarios estén dentro de las fechas del evento y no tengan solapamientos internos.
  5. El Coordinador guarda el cronograma.
* **Flujos Alternativos / Excepciones:**
  * **4a. Bloque fuera de rango o solapado:** El sistema alerta sobre el conflicto y solicita ajustar las horas.
* **Postcondiciones:** El cronograma general y los bloques horarios del evento quedan guardados y disponibles para asignar salones y ponencias.

---

### CU03_04_Asignar_logistica – Asignar logística de evento
* **Actor(es):** Coordinador / Administrador de Extensión.
* **Precondiciones:** El usuario ha iniciado sesión como Coordinador, existe un evento con cronograma definido y hay espacios y recursos registrados.
* **Flujo Básico:**
  1. El Coordinador selecciona un evento y accede a la sección de logística.
  2. El sistema muestra los salones paralelos disponibles y el listado de recursos de apoyo.
  3. El Coordinador asigna los salones paralelos y los recursos necesarios para el desarrollo del evento.
  4. El sistema ejecuta **CU02_02_Verificar (Verificar disponibilidad)** para comprobar que los salones no estén ocupados por otras actividades en las mismas fechas/horas.
  5. El Coordinador confirma la asignación logística.
* **Flujos Alternativos / Excepciones:**
  * **4a. Salón ocupado:** El sistema informa el choque de horario y sugiere seleccionar otro espacio disponible.
* **Postcondiciones:** Los espacios y recursos de apoyo quedan reservados y vinculados a la logística del evento académico.

---

## Módulo 4: Trabajos y Presentadores

### CU04_01_Postular – Postular trabajo académico
* **Actor(es):** Ponente / Participante.
* **Precondiciones:** El usuario ha iniciado sesión como Ponente / Participante y existe un evento académico con convocatoria abierta.
* **Flujo Básico:**
  1. El Ponente selecciona el evento académico en el que desea participar.
  2. El sistema muestra el formulario de postulación de trabajos.
  3. El Ponente ingresa el título, tipo de trabajo (resumen, artículo, cartel/póster), resumen/descripción y los datos de los autores/presentadores.
  4. El sistema valida que todos los campos obligatorios estén completos.
  5. El Ponente envía la postulación.
  6. El sistema registra el trabajo en estado *Postulado* y genera una confirmación.
* **Flujos Alternativos / Excepciones:**
  * **4a. Datos incompletos:** El sistema indica los campos faltantes y no permite enviar la postulación hasta completarlos.
* **Postcondiciones:** El trabajo académico queda registrado en el sistema en espera de evaluación (ver **CU04_02_evaluar_trabajo**).

---

### CU04_02_evaluar_trabajo – Evaluar trabajo académico
* **Actor(es):** Coordinador / Administrador de Extensión *(Nota de trazabilidad: la evaluación académica la realiza el Comité Organizador y el Coordinador registra el dictamen en el sistema)*.
* **Precondiciones:** El usuario ha iniciado sesión como Coordinador y existen trabajos académicos en estado *Postulado*.
* **Flujo Básico:**
  1. El Coordinador accede al listado de trabajos postulados y selecciona uno.
  2. El sistema muestra la información del trabajo (título, tipo, resumen y autores).
  3. El Coordinador revisa la postulación y selecciona *Aprobar* (o *Rechazar*).
  4. El sistema actualiza el estado del trabajo a *Aprobado* y notifica al Ponente.
* **Flujos Alternativos / Excepciones:**
  * **3a. Trabajo rechazado:** El Coordinador selecciona *Rechazar* y opcionalmente ingresa observaciones. El sistema actualiza el estado a *Rechazado* y notifica al Ponente.
* **Postcondiciones:** El trabajo académico cambia de estado a *Aprobado* (listo para asignación de horario) o *Rechazado*.

---

### CU04_03_Asignar_horario – Asignar espacio y horario a ponencia
* **Actor(es):** Coordinador / Administrador de Extensión.
* **Precondiciones:** El usuario ha iniciado sesión como Coordinador y existen trabajos académicos en estado *Aprobado*, además de un evento con cronograma y espacios configurados.
* **Flujo Básico:**
  1. El Coordinador selecciona un trabajo académico aprobado.
  2. El sistema muestra los espacios y bloques horarios disponibles dentro del evento.
  3. El Coordinador selecciona el espacio y bloque horario para la presentación.
  4. El sistema ejecuta **CU02_02_Verificar (Verificar disponibilidad)** para comprobar que no exista solapamiento en ese espacio ni con el mismo ponente.
  5. El Coordinador confirma la asignación.
  6. El sistema vincula el trabajo al espacio y bloque horario dentro de la agenda del evento.
* **Flujos Alternativos / Excepciones:**
  * **4a. Choque de horario o espacio ocupado:** El sistema bloquea la asignación y solicita elegir otro salón o bloque horario disponible.
* **Postcondiciones:** La ponencia queda programada en la agenda del evento y puede ser consultada por el Ponente mediante **CU04_04_Consultar_horario**.

---

### CU04_04_Consultar_horario – Consultar horario y salón asignado
* **Actor(es):** Ponente / Participante.
* **Precondiciones:** El usuario ha iniciado sesión como Ponente / Participante y tiene un trabajo académico aprobado con horario asignado.
* **Flujo Básico:**
  1. El Ponente accede a la sección de sus trabajos postulados/aprobados.
  2. El sistema muestra el estado del trabajo junto con la fecha, bloque horario y salón físico asignado dentro del evento.
* **Flujos Alternativos / Excepciones:**
  * **2a. Horario aún no asignado:** Si el trabajo está aprobado pero no programado, el sistema indica que la asignación está *Pendiente*.
* **Postcondiciones:** El Ponente conoce el lugar y la hora exacta de su presentación.