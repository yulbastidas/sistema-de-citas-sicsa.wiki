# HISTORIAS DE USUARIO – SISTEMA SICSA

---

## HU01 – Registro de cuenta

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU01 |
| Nombre | Registro de cuenta |
| Como | Paciente |
| Quiero | Registrarme para acceder a la plataforma |
| Para | Solicitar citas |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Valida campos obligatorios (documento, nombre, contacto). |
| CA02 | No permite documento duplicado. |
| CA03 | Confirma registro y permite iniciar sesión. |

---

## HU02 – Inicio de sesión

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU02 |
| Nombre | Inicio de sesión |
| Como | Usuario |
| Quiero | Iniciar sesión |
| Para | Acceder a funciones según mi rol |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Credenciales válidas permiten acceso. |
| CA02 | Credenciales inválidas muestran mensaje claro. |
| CA03 | Se asignan permisos por rol (RBAC) tras autenticación. |

---

## HU03 – Gestión de perfiles

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU03 |
| Nombre | Gestión de perfiles |
| Como | Administrador |
| Quiero | Editar perfiles y datos de usuarios |
| Para | Mantener información actualizada |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Solo roles autorizados editan perfiles. |
| CA02 | Se valida integridad de datos. |
| CA03 | Registra auditoría (quién/cuándo/qué cambió). |

---

## HU04 – Gestión de roles y permisos

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU04 |
| Nombre | Gestión de roles y permisos |
| Como | Administrador |
| Quiero | Asignar roles (Paciente/Médico/Administrativo) |
| Para | Controlar accesos a funciones |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Cada rol ve solo sus módulos/acciones. |
| CA02 | Los cambios quedan controlados. |

---

## HU05 – Consultar disponibilidad

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU05 |
| Nombre | Consultar disponibilidad |
| Como | Paciente |
| Quiero | Consultar disponibilidad por especialidad y fecha |
| Para | Elegir un horario disponible |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Muestra solo cupos libres en tiempo real. |
| CA02 | Permite filtrar por especialidad/fecha. |
| CA03 | Si no hay cupos, informa y sugiere próximas opciones. |

---

## HU06 – Solicitar / Reservar cita

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU06 |
| Nombre | Reservar cita |
| Como | Paciente |
| Quiero | Reservar una cita |
| Para | Asegurar mi atención sin ir presencialmente |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Generar cita y comprobante. |
| CA02 | Evita doble reserva del mismo cupo. |
| CA03 | Crea la cita con estado definido (Programada o Pendiente). |

---

## HU07 – Modificar / Reprogramar cita

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU07 |
| Nombre | Reprogramar cita |
| Como | Paciente |
| Quiero | Reprogramar mi cita |
| Para | Ajustarla si no puedo asistir |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Solo permite reprogramar dentro del plazo permitido. |
| CA02 | Libera el cupo anterior al confirmar el nuevo. |
| CA03 | Registra cambio de cita. |

---

## HU08 – Cancelar cita

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU08 |
| Nombre | Cancelar cita |
| Como | Paciente |
| Quiero | Cancelar mi cita |
| Para | Liberar el turno y evitar desperdiciar cupos |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Cambia estado a Cancelada y libera cupo. |
| CA02 | Notifica cancelación al paciente. |

---

## HU09 – Gestión de citas en ventanilla

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU09 |
| Nombre | Gestión de citas en ventanilla |
| Como | Personal Administrativo |
| Quiero | Programar/reprogramar/cancelar citas |
| Para | Atender pacientes sin acceso digital |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Busca paciente por documento y valida existencia. |
| CA02 | Evita conflictos de agenda (cupo ocupado). |
| CA03 | Genera comprobante y registra auditoría. |

---

## HU10 – Configurar disponibilidad

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU10 |
| Nombre | Configurar disponibilidad |
| Como | Médico |
| Quiero | Configurar mis horarios de atención |
| Para | Definir cupos disponibles |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Permite definir días y rangos horarios. |
| CA02 | Impide solapamientos. |
| CA03 | Refleja cambios en disponibilidad inmediatamente. |

---

## HU11 – Bloquear franjas no disponibles

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU11 |
| Nombre | Bloquear franjas no disponibles |
| Como | Médico |
| Quiero | Bloquear franjas |
| Para | Evitar citas en horarios no disponibles |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | No muestra esos cupos a pacientes. |
| CA02 | Registra bloqueo con fecha/hora. |

---

## HU12 – Ver agenda diaria

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU12 |
| Nombre | Ver agenda diaria |
| Como | Médico |
| Quiero | Ver mi agenda del día |
| Para | Organizar la atención |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Muestra paciente, hora y estado. |
| CA02 | Permite filtrar por fecha. |
| CA03 | Solo muestra agenda del médico autenticado. |

---

## HU13 – Visualizar ocupación de agenda

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU13 |
| Nombre | Visualizar ocupación de agenda |
| Como | Personal Administrativo |
| Quiero | Ver ocupación por médico/especialidad |
| Para | Gestionar demanda y capacidad |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Permite filtros por especialidad. |
| CA02 | Identifica franjas saturadas. |

---

## HU14 – Enviar confirmación al crear cita

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU14 |
| Nombre | Enviar confirmación |
| Como | Sistema SICSA |
| Quiero | Enviar confirmación de cita |
| Para | Informar al paciente |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Envía por Gmail según configuración. |
| CA02 | Registra estado enviado/fallido. |
| CA03 | Reintenta si falla según regla. |

---

## HU15 – Enviar recordatorios

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU15 |
| Nombre | Enviar recordatorios |
| Como | Sistema SICSA |
| Quiero | Enviar recordatorios antes de la cita |
| Para | Reducir inasistencia |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | El tiempo de envío es configurable (ej. 24h). |
| CA02 | Registra evidencia del envío. |
| CA03 | Si no hay contacto válido, registra error. |

---

## HU16 – Liberar turnos no confirmados

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU16 |
| Nombre | Liberar turnos |
| Como | Sistema SICSA |
| Quiero | Liberar turnos no confirmados |
| Para | Reutilizar cupos |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Evalúa al vencer plazo configurable. |
| CA02 | Cambia estado a Liberada por no confirmación. |
| CA03 | Cupo vuelve a disponibilidad. |

---

## HU17 – Alertar cancelación

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU17 |
| Nombre | Alertar cancelación |
| Como | Sistema SICSA |
| Quiero | Notificar cancelaciones y reprogramaciones |
| Para | Mantener informados a paciente y personal |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Notifica al paciente el cambio realizado. |
| CA02 | Notifica la cancelación si hay lista de espera. |

---

## HU18 – Registrar solicitudes en lista de espera

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU18 |
| Nombre | Lista de espera |
| Como | Sistema SICSA |
| Quiero | Registrar solicitudes en lista de espera |
| Para | Gestionar demanda cuando no hay cupos |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Guarda solicitud con especialidad y fecha. |
| CA02 | Evita duplicados por paciente en la misma especialidad. |
| CA03 | Permite estado “En espera”. |

---

## HU19 – Calcular prioridad (IA)

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU19 |
| Nombre | Calcular prioridad |
| Como | Sistema SICSA |
| Quiero | Calcular un puntaje de prioridad |
| Para | Clasificar urgencia y ordenar la lista |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Calcula prioridad con variables definidas por el proyecto. |
| CA02 | Guarda puntaje y fecha de cálculo. |
| CA03 | Permite recalcular cuando cambian datos. |

---

## HU20 – Ver ranking de lista de espera

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU20 |
| Nombre | Ranking lista de espera |
| Como | Personal Administrativo |
| Quiero | Ver la lista de espera ordenada por prioridad |
| Para | Tomar decisiones de asignación |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Ordena por prioridad y fecha de solicitud. |
| CA02 | Muestra criterios/puntaje de forma entendible. |

---

## HU21 – Reasignar cupos liberados automáticamente

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU21 |
| Nombre | Reasignar cupos |
| Como | Sistema SICSA |
| Quiero | Reasignar cupos liberados |
| Para | Reducir tiempos de espera |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Selecciona paciente elegible con mayor prioridad. |
| CA02 | Genera nueva cita y actualiza estados. |
| CA03 | Notifica al paciente reasignado. |

---

## HU22 – Control de elegibilidad

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU22 |
| Nombre | Control de elegibilidad |
| Como | Sistema SICSA |
| Quiero | Validar elegibilidad antes de reasignar |
| Para | Evitar asignaciones erróneas |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Excluye pacientes sin datos completos o con bloqueos. |
| CA02 | Excluye conflictos de horario. |
| CA03 | Registra motivo si no se puede reasignar. |

---

## HU23 – Utilización de agendas

| Campo | Descripción |
|---|---|
| Historia de Usuario | HU23 |
| Nombre | Utilización de agendas |
| Como | Doctor |
| Quiero | Ver utilización de agendas médicas |
| Para | Optimizar cupos y horarios |

### Criterios de aceptación

| ID | Criterio |
|---|---|
| CA01 | Exporta/descarga reporte. |
