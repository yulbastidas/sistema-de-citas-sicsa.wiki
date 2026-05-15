# REQUISITOS FUNCIONALES Y NO FUNCIONALES – SISTEMA SICSA

# 4.2.1 Requisitos Funcionales

---

## 4.2.1.1 Gestión de usuarios

| Código | Requisito Funcional |
|---|---|
| RF-01 | El sistema debe permitir el registro de pacientes con datos básicos como tipo y número de documento, nombres, apellidos, fecha de nacimiento, dirección, teléfono y correo electrónico. |
| RF-02 | El sistema debe permitir el inicio de sesión de pacientes, médicos y personal administrativo mediante credenciales seguras. |
| RF-03 | El sistema debe permitir la asignación de roles de usuario (paciente, médico y personal administrativo). |

---

## 4.2.1.2 Gestión de pacientes

| Código | Requisito Funcional |
|---|---|
| RF-04 | El sistema debe permitir registrar y actualizar la información de los pacientes. |
| RF-05 | El sistema debe permitir consultar el historial de citas médicas de cada paciente. |

---

## 4.2.1.3 Gestión de médicos y especialidades

| Código | Requisito Funcional |
|---|---|
| RF-06 | El sistema debe permitir registrar las especialidades médicas ofrecidas por el hospital. |
| RF-07 | El sistema debe permitir registrar médicos y asociarlos a una o varias especialidades. |
| RF-08 | El sistema debe permitir definir y gestionar los horarios de atención de cada médico. |

---

## 4.2.1.4 Gestión de citas médicas

| Código | Requisito Funcional |
|---|---|
| RF-09 | El sistema debe permitir a los pacientes solicitar citas médicas seleccionando especialidad, fecha y horario disponible. |
| RF-10 | El sistema debe mostrar en tiempo real la disponibilidad de los médicos. |
| RF-11 | El sistema debe permitir confirmar citas médicas. |
| RF-12 | El sistema debe permitir cancelar citas médicas. |
| RF-13 | El sistema debe permitir reprogramar citas médicas. |

---

## 4.2.1.5 Estados y control de citas

| Código | Requisito Funcional |
|---|---|
| RF-14 | El sistema debe manejar los siguientes estados de la cita: Solicitada, Programada, Confirmada, Reprogramada, Atendida, No asistida y Cancelada. |
| RF-15 | El sistema debe liberar automáticamente las citas que no sean confirmadas dentro de un tiempo establecido. |
| RF-16 | El sistema debe reasignar los cupos liberados a pacientes en lista de espera. |

---

## 4.2.1.6 Notificaciones y recordatorios

| Código | Requisito Funcional |
|---|---|
| RF-17 | El sistema debe enviar recordatorios automáticos de citas a los pacientes. |
| RF-18 | El sistema debe notificar a los pacientes sobre la confirmación, cancelación o reprogramación de una cita. |

---

## 4.2.1.7 Priorización de citas

| Código | Requisito Funcional |
|---|---|
| RF-19 | El sistema debe calcular la prioridad de asignación de citas considerando criterios como urgencia clínica, continuidad del tratamiento y disponibilidad médica. |

---

## 4.2.1.8 Seguimiento e indicadores

| Código | Requisito Funcional |
|---|---|
| RF-20 | El sistema debe generar indicadores básicos relacionados con tiempos de espera, inasistencias y ocupación de agendas médicas. |

---

# 4.2.2 Requisitos No Funcionales

| Código | Categoría | Requisito No Funcional |
|---|---|---|
| RNF-01 | Seguridad | El sistema debe garantizar la confidencialidad y protección de la información personal de los pacientes conforme a la normativa vigente. |
| RNF-02 | Autenticación y autorización | El sistema debe implementar mecanismos de autenticación y control de acceso basados en roles. |
| RNF-03 | Rendimiento | El sistema debe responder a las solicitudes de los usuarios en un tiempo máximo de tres segundos. |
| RNF-04 | Usabilidad | El sistema debe contar con una interfaz intuitiva, clara y fácil de usar para pacientes y personal del hospital. |
| RNF-05 | Disponibilidad | El sistema debe estar disponible en versión web y móvil. |
| RNF-06 | Escalabilidad | El sistema debe permitir la incorporación futura de nuevos servicios médicos sin afectar su funcionamiento. |
