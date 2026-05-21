# PW3C-001 — Validación bajo estándares W3C

## Objetivo
Validar que la estructura HTML del sistema SICSA cumpla con los estándares básicos definidos por el W3C, garantizando compatibilidad y correcta interpretación en navegadores web.

---

## Precondiciones
- Frontend del sistema SICSA desplegado y en ejecución.
- Conexión a internet.
- Acceso a la herramienta oficial W3C Validator.

---

## Herramienta utilizada
- W3C Nu Html Checker  
- https://validator.w3.org/

---

##  Evidencia 

<img width="1902" height="948" alt="image" src="https://github.com/user-attachments/assets/ead3f06c-34c9-4e83-bcc4-f52cdd64639b" />

# PA-002 — Prueba de accesibilidad

## Objetivo
Validar que la interfaz web del sistema SICSA cumpla criterios básicos de accesibilidad para garantizar una correcta interacción de los usuarios con la aplicación.

## Precondiciones
- Frontend del sistema SICSA desplegado y en ejecución.
- Navegador Google Chrome instalado.
- Herramienta Lighthouse disponible en DevTools.

## Herramienta utilizada
- Google Lighthouse.
- Chrome DevTools.

## Datos de prueba

URL evaluada:

http://74.161.42.39:3001/login?role=patient

## Evidencia

![Prueba de accesibilidad](https://github.com/user-attachments/assets/5d957bfe-1332-4f6c-9e8b-1b8a49f38222)


# PDISP-001 — Prueba de disponibilidad del sistema

## Objetivo
Validar la disponibilidad de los servicios principales del sistema SICSA, verificando el funcionamiento del frontend, backend y contenedores Docker desplegados en el servidor.

---

## Precondiciones

- Máquina virtual activa.
- Contenedores Docker desplegados.
- Backend y frontend configurados correctamente.
- Conexión a internet disponible.

---

## Herramienta utilizada

- Docker
- Curl
- Terminal Linux Ubuntu
- Navegador Google Chrome

---

## Datos de prueba

### Frontend

```txt
http://74.161.42.39:3001/login?role=patient
```

### Backend

```txt
http://74.161.42.39:3000/appointments/all
```

---

## Pasos de ejecución

1. Ingresar a la máquina virtual del proyecto SICSA.
2. Ejecutar el comando:

```bash
docker ps
```

3. Verificar que los contenedores Docker estén activos.
4. Consultar el frontend desde navegador web.
5. Consultar el backend mediante `curl`.
6. Verificar las respuestas obtenidas.

---

## Resultado esperado

- Los contenedores Docker deben encontrarse activos.
- El frontend debe cargar correctamente.
- El backend debe responder solicitudes HTTP.
- El sistema debe permanecer disponible durante la validación.

---

## Resultado obtenido

Los contenedores Docker se encontraron activos correctamente.  
El frontend cargó sin inconvenientes desde el navegador web.  
El backend respondió correctamente a la solicitud realizada sobre la ruta protegida `/appointments/all`, retornando el código `401 Unauthorized`, evidenciando que el servicio está disponible y que la seguridad JWT se encuentra activa.

---

## Estado

**APROBADA**

---

## Evidencia

### Contenedores Docker activos

![](https://github.com/user-attachments/assets/f292f4be-b3ea-4e72-9f41-bec10453c8a6)

---

### Disponibilidad del frontend

![](https://github.com/user-attachments/assets/068674bb-5b8f-4124-8858-ad81a4070275)

---

### Disponibilidad del backend

![](https://github.com/user-attachments/assets/d06cfb0e-ff71-4d20-bfc8-b76bed3efb71)





# PLAT-001 — Prueba de latencia y tiempos de respuesta

## Objetivo
Validar los tiempos de respuesta del frontend y backend del sistema SICSA, verificando que los servicios respondan en tiempos adecuados durante la ejecución de solicitudes HTTP.

---

## Precondiciones

- Máquina virtual activa.
- Backend y frontend desplegados.
- Servicios Docker en ejecución.
- Acceso a terminal Linux.

---

## Herramienta utilizada

- Curl
- Terminal Linux Ubuntu
- Docker

---

## Datos de prueba

### Frontend

```txt
http://74.161.42.39:3001/login?role=patient
```

### Backend

```txt
http://74.161.42.39:3000/appointments/all
```

---

## Pasos de ejecución

1. Ingresar a la máquina virtual del sistema SICSA.
2. Ejecutar comando curl para medir tiempo de respuesta del frontend.
3. Ejecutar comando curl para medir tiempo de respuesta del backend.
4. Registrar los tiempos obtenidos.
5. Verificar estabilidad de respuesta de los servicios.

---

## Resultado esperado

- El frontend debe responder correctamente en tiempos bajos.
- El backend debe responder correctamente a solicitudes HTTP.
- El sistema debe mantener estabilidad durante las consultas.

---

## Resultado obtenido

El frontend respondió correctamente con un tiempo total aproximado de `0.004285 segundos`.  
El backend respondió correctamente con un tiempo total aproximado de `0.011769 segundos`, evidenciando baja latencia y correcta disponibilidad de los servicios.

---

## Estado

**APROBADA**

---

## Evidencia

![](https://github.com/user-attachments/assets/8913c35a-0321-4e51-86b1-28dbd06ad3dc)



# PCON-001 — Validación de conectividad mediante traceroute

## Objetivo
Validar la conectividad de red entre el servidor donde se encuentra desplegado el sistema SICSA y la dirección IP pública configurada para el acceso al sistema.

---

## Precondiciones

- Máquina virtual activa.
- Conexión a internet disponible.
- Herramienta `traceroute` instalada en Linux Ubuntu.
- Servicios del sistema SICSA desplegados.

---

## Herramienta utilizada

- Traceroute
- Terminal Linux Ubuntu

---

## Datos de prueba

### Dirección IP evaluada

```txt
74.161.42.39
```

---

## Pasos de ejecución

1. Acceder a la máquina virtual del proyecto SICSA.
2. Instalar la herramienta traceroute mediante:

```bash
sudo apt install traceroute -y
```

3. Ejecutar el comando:

```bash
traceroute 74.161.42.39
```

4. Verificar la conectividad y respuesta de red.
5. Analizar los saltos generados durante la traza.

---

## Resultado esperado

- El sistema debe ejecutar correctamente el comando `traceroute`.
- Debe existir conectividad hacia la IP pública del sistema SICSA.
- La red debe responder a la solicitud de trazabilidad.

---

## Resultado obtenido

La herramienta `traceroute` fue ejecutada correctamente desde la máquina virtual Linux Ubuntu.  
Se realizó la validación de conectividad hacia la dirección IP pública del sistema SICSA, evidenciando respuesta de red y disponibilidad de comunicación entre nodos.

---

## Estado

**APROBADA**

---

## Evidencia

![](https://github.com/user-attachments/assets/81dc0115-1543-4d4c-937a-5fa3e973620d)


# PR-005 — Prueba de rendimiento y carga

## Objetivo

Validar el rendimiento y estabilidad del sistema SICSA bajo múltiples solicitudes concurrentes utilizando Apache JMeter, verificando tiempos de respuesta y comportamiento general de la aplicación.

---

## Precondiciones

- Frontend del sistema SICSA desplegado y en ejecución.
- Backend del sistema SICSA activo.
- Base de datos MySQL operativa.
- Apache JMeter instalado.
- Conexión estable a internet.

---

## Herramienta utilizada

- Apache JMeter.
- Summary Report.
- Aggregate Report.
- Graph Results.

---

## Configuración de la prueba

### Thread Group

- Usuarios concurrentes: 20
- Ramp-Up Period: 10 segundos.
- Loop Count: 5.

---

## Endpoints evaluados

- GET — Inicio SICSA.
- GET — Login SICSA.
- POST — Login API.
- POST — Crear Cita.

---

## Pasos de ejecución

1. Abrir Apache JMeter.
2. Crear un Test Plan.
3. Configurar un Thread Group.
4. Agregar solicitudes HTTP GET y POST.
5. Configurar los listeners:
   - Summary Report.
   - Aggregate Report.
   - View Results Tree.
   - Graph Results.
6. Ejecutar la prueba de carga.
7. Analizar métricas de respuesta y estabilidad.

---

## Resultado esperado

- El sistema debe responder correctamente bajo múltiples solicitudes concurrentes.
- No deben presentarse errores críticos.
- Los tiempos de respuesta deben mantenerse estables.
- El porcentaje de error debe permanecer en 0%.
- Las solicitudes HTTP deben completarse satisfactoriamente.

---

## Resultado obtenido

La prueba de rendimiento fue ejecutada exitosamente mediante Apache JMeter. El sistema SICSA respondió correctamente a múltiples solicitudes concurrentes, manteniendo estabilidad operativa y sin presentar fallos críticos durante la ejecución de las pruebas.

---

## Estado

**APROBADA**

---

## Evidencia

![Prueba de rendimiento SICSA](https://github.com/user-attachments/assets/f832edb7-5fce-4255-a240-6f1d69bcf276)



# PR-006 — Prueba de carga

## Objetivo

Validar el comportamiento y estabilidad del sistema SICSA bajo condiciones de alta concurrencia mediante múltiples solicitudes simultáneas realizadas con Apache JMeter.

---

## Precondiciones

- Frontend del sistema SICSA desplegado y en ejecución.
- Backend del sistema SICSA activo.
- Base de datos MySQL operativa.
- Apache JMeter instalado.
- Conexión estable a internet.

---

## Herramienta utilizada

- Apache JMeter.
- Summary Report.
- Aggregate Report.
- Graph Results.

---

## Configuración de la prueba

### Thread Group

- Usuarios concurrentes: 50.
- Ramp-Up Period: 20 segundos.
- Loop Count: 10.

---

## Endpoints evaluados

- GET — Inicio SICSA.
- GET — Login SICSA.
- POST — Login API.
- POST — Crear Cita.

---

## Pasos de ejecución

1. Abrir Apache JMeter.
2. Crear un Test Plan.
3. Configurar un Thread Group con múltiples usuarios concurrentes.
4. Agregar solicitudes HTTP GET y POST.
5. Configurar los listeners:
   - Summary Report.
   - Aggregate Report.
   - Graph Results.
6. Ejecutar la prueba de carga.
7. Analizar métricas de rendimiento y estabilidad.

---

## Resultado esperado

- El sistema debe soportar múltiples solicitudes concurrentes.
- El servicio debe mantenerse disponible durante toda la prueba.
- Las solicitudes HTTP deben procesarse correctamente.
- Los tiempos de respuesta deben mantenerse estables.

---

## Resultado obtenido

La prueba de carga fue ejecutada exitosamente mediante Apache JMeter. El sistema SICSA respondió a múltiples solicitudes concurrentes manteniendo estabilidad operativa y disponibilidad del servicio durante la ejecución de la prueba.

---

## Estado

**APROBADA**

---

## Evidencia

### Summary Report

![Summary Report](https://github.com/user-attachments/assets/06c8f753-4375-4b4e-b248-5356844a2c98)

---

### Aggregate Report

![Aggregate Report](https://github.com/user-attachments/assets/0fc778de-db30-4639-aafa-c8f6a9903bed)

---

### Graph Results

![Graph Results](https://github.com/user-attachments/assets/0b888572-a955-4186-b4eb-20447264055f)


# PR-007 — Pruebas funcionales

## Objetivo

Validar el correcto funcionamiento de las funcionalidades principales del sistema SICSA mediante la ejecución de casos de prueba funcionales asociados a las historias de usuario definidas durante el desarrollo del proyecto.

---

## Metodología aplicada

Las pruebas funcionales fueron documentadas y gestionadas dentro del GitHub Project del sistema SICSA, utilizando historias de usuario y casos de prueba alineados con los lineamientos de la norma ISO/IEC/IEEE 29119.

Cada historia de usuario cuenta con:

- Objetivo.
- Precondiciones.
- Datos de prueba.
- Pasos de ejecución.
- Resultado esperado.
- Resultado obtenido.
- Estado de la prueba.
- Evidencia de ejecución.

---

## Historias de usuario evaluadas

Las pruebas funcionales ejecutadas se encuentran registradas en el GitHub Project del sistema SICSA mediante historias de usuario y casos de prueba funcionales.

Entre las funcionalidades evaluadas se encuentran:

- Inicio de sesión de pacientes.
- Inicio de sesión de administradores.
- Gestión médica por parte del doctor.
- Creación de citas médicas.
- Cancelación de citas.
- Gestión de lista de espera.
- Visualización de agendas médicas.
- Descarga de reportes.
- Automatización de notificaciones.

---

## Plataforma colaborativa utilizada

- GitHub Projects.
- GitHub Issues.
- GitHub Wiki.

Repositorio:

```text
https://github.com/yulbastidas/sistema-de-citas-sicsa
```

---

## Resultado obtenido

Las funcionalidades principales del sistema SICSA fueron ejecutadas exitosamente mediante casos de prueba funcionales asociados a las historias de usuario registradas en el GitHub Project del proyecto.

---

## Estado

**APROBADA**


# PUSA-001 — Prueba de usabilidad

## Objetivo

Validar la facilidad de uso, navegación e interacción del sistema SICSA para los diferentes tipos de usuarios definidos dentro de la plataforma.

---

## Precondiciones

- Frontend del sistema SICSA desplegado y en ejecución.
- Backend activo.
- Usuarios registrados en el sistema.
- Conexión estable a internet.

---

## Herramienta utilizada

- Navegador Google Chrome.
- Sistema SICSA.

---

## Roles evaluados

- Paciente.
- Administrador.
- Doctor.

---

## Actividades evaluadas

- Inicio de sesión.
- Navegación entre módulos.
- Creación de citas médicas.
- Visualización de agenda médica.
- Gestión de citas.
- Descarga de reportes.
- Consulta de información médica.

---

## Pasos de ejecución

1. Ingresar al sistema SICSA.
2. Iniciar sesión con diferentes roles.
3. Navegar entre módulos del sistema.
4. Ejecutar funcionalidades principales.
5. Validar facilidad de interacción y comprensión de la interfaz.

---

## Resultado esperado

- Los usuarios deben navegar fácilmente por la aplicación.
- Las funcionalidades deben ser comprensibles e intuitivas.
- La interfaz debe responder correctamente a las acciones del usuario.
- El sistema debe facilitar la gestión de citas médicas.

---

## Resultado obtenido

La prueba de usabilidad fue ejecutada correctamente sobre los diferentes módulos del sistema SICSA. Los usuarios pudieron interactuar con la plataforma de manera adecuada, comprendiendo las funcionalidades y navegando correctamente entre las diferentes opciones del sistema.

---

## Estado

**APROBADA**

---

## Evidencia

![](https://github.com/user-attachments/assets/201aceb2-437d-476b-bdcb-b67da1934b63)

---

![](https://github.com/user-attachments/assets/d8cb4565-6424-4227-8f27-ceabc3291c3e)

---

![](https://github.com/user-attachments/assets/bc4db72a-469a-4e28-aea0-f4f913023197)

---

![](https://github.com/user-attachments/assets/0ac3c4c0-b68a-48c5-92d1-8717e7bc4239)

---

![](https://github.com/user-attachments/assets/578a025d-4738-4f67-a25c-0545b8d615b3)





# PCOMP-001 — Prueba de compatibilidad entre navegadores y dispositivos

## Objetivo

Validar la compatibilidad y correcta visualización del sistema SICSA en diferentes navegadores web y dispositivos móviles, garantizando una experiencia de usuario adecuada y funcionamiento estable de la plataforma.

---

## Precondiciones

- Frontend del sistema SICSA desplegado y en ejecución.
- Backend del sistema SICSA activo.
- Conexión estable a internet.
- Navegadores web instalados.
- Herramientas responsive disponibles en DevTools.

---

## Herramienta utilizada

- Google Chrome.
- Microsoft Edge.
- Chrome DevTools Responsive Mode.

---

## Navegadores y dispositivos evaluados

- Google Chrome.
- Microsoft Edge.
- Samsung Galaxy S8+.
- iPhone 14 Pro Max.

---

## Actividades evaluadas

- Inicio de sesión.
- Navegación entre módulos.
- Visualización del dashboard.
- Responsive design.
- Visualización de componentes.
- Adaptación de formularios y botones.

---

## Pasos de ejecución

1. Abrir el sistema SICSA en diferentes navegadores.
2. Iniciar sesión con usuarios válidos.
3. Navegar entre módulos del sistema.
4. Ejecutar pruebas responsive mediante DevTools.
5. Verificar correcta adaptación visual en dispositivos móviles.
6. Validar funcionamiento general de la interfaz.

---

## Resultado esperado

- El sistema debe visualizarse correctamente en diferentes navegadores.
- La interfaz debe adaptarse correctamente a dispositivos móviles.
- Los componentes visuales deben mantenerse organizados.
- Las funcionalidades deben ejecutarse sin errores visuales o de navegación.

---

## Resultado obtenido

La prueba de compatibilidad fue ejecutada exitosamente sobre diferentes navegadores y dispositivos móviles. El sistema SICSA presentó una correcta adaptación responsive y funcionamiento estable en Google Chrome, Microsoft Edge, Samsung Galaxy S8+ e iPhone 14 Pro Max.

---

## Estado

**APROBADA**

---

## Evidencia

### Microsoft Edge

![](https://github.com/user-attachments/assets/cef5ab50-758a-4f44-baaa-cbea2dc82a4d)

---

### Google Chrome

![](https://github.com/user-attachments/assets/8a4f6bb7-ee05-435d-9773-4a3c2296b30c)

---

### Samsung Galaxy S8+

![](https://github.com/user-attachments/assets/93947071-2353-4a90-9e34-b8d8bcaef218)

---

### iPhone 14 Pro Max

![](https://github.com/user-attachments/assets/3332afad-5415-4d91-95ca-61b6cffc77c5)



# PSB-001 — Pruebas de seguridad básicas

## Objetivo

Validar los mecanismos básicos de seguridad implementados en el sistema SICSA, garantizando la protección de rutas, control de acceso por roles, validación de entradas y manejo seguro de errores del backend.

---

## Precondiciones

- Backend y frontend desplegados correctamente.
- Contenedores Docker activos.
- Sistema SICSA en ejecución.
- Navegador web disponible.
- API protegida mediante JWT.
- Roles configurados en el sistema.

---

## Herramientas utilizadas

- Google Chrome.
- Terminal Linux Ubuntu.
- Backend NestJS.
- JWT Authentication.
- TypeORM.
- Validaciones frontend HTML5.

---

## Datos de prueba

### URL Frontend

```text
http://74.161.42.39:3001
```

### URL Backend

```text
http://74.161.42.39:3000
```

---

# Prueba 1 — Protección JWT en rutas privadas

## Descripción

Se intentó acceder directamente a un endpoint protegido del backend sin enviar token JWT de autenticación.

## Endpoint evaluado

```text
http://74.161.42.39:3000/appointments/all
```

## Resultado esperado

El sistema debe bloquear el acceso y responder con código HTTP 401 Unauthorized.

## Resultado obtenido

La API respondió correctamente con el mensaje:

```json
{"message":"Unauthorized","statusCode":401}
```

confirmando que las rutas protegidas requieren autenticación válida mediante JWT.

## Estado

# APROBADA

## Evidencia

![JWT Unauthorized](https://github.com/user-attachments/assets/939b2042-61a1-4de7-acb6-1ad52b9daec9)

---

# Prueba 2 — Control de acceso por roles (RBAC)

## Descripción

Se intentó iniciar sesión utilizando un rol diferente al asignado al usuario autenticado dentro del sistema.

## Resultado esperado

El sistema debe impedir el acceso y mostrar un mensaje indicando incompatibilidad entre el rol seleccionado y el usuario autenticado.

## Resultado obtenido

El sistema detectó correctamente la inconsistencia del rol y bloqueó el acceso mostrando el mensaje:

```text
El rol seleccionado no coincide con el usuario
```

## Estado

# APROBADA

## Evidencia

![RBAC](https://github.com/user-attachments/assets/1dcade72-2f18-4600-bc2f-70e926de0866)

---

# Prueba 3 — Protección contra SQL Injection

## Descripción

Se realizaron intentos de inyección SQL en el formulario de autenticación utilizando caracteres especiales y consultas manipuladas.

## Prueba realizada

```sql
' OR 1=1 --
```

y

```sql
admin'--
```

## Resultado esperado

El sistema debe rechazar entradas maliciosas y evitar la ejecución de consultas SQL manipuladas.

## Resultado obtenido

El frontend validó correctamente el formato del correo electrónico y bloqueó el procesamiento de datos inválidos, evitando posibles ataques de SQL Injection.

## Estado

# APROBADA

## Evidencia 1

![SQL Injection 1](https://github.com/user-attachments/assets/97a82c26-34c7-4ee4-a3a1-bc7158aa24d3)

## Evidencia 2

![SQL Injection 2](https://github.com/user-attachments/assets/54813058-aed3-46c9-9f6e-ddb1a76f48fc)

---

# Prueba 4 — Manejo seguro de rutas inexistentes

## Descripción

Se intentó acceder manualmente a una ruta inexistente dentro del backend del sistema.

## Ruta evaluada

```text
http://74.161.42.39:3000/test
```

## Resultado esperado

El backend debe responder con error controlado HTTP 404 Not Found sin exponer información sensible del servidor.

## Resultado obtenido

El sistema respondió correctamente con:

```json
{"message":"Cannot GET /test","error":"Not Found","statusCode":404}
```

demostrando un manejo seguro de rutas inexistentes.

## Estado

# APROBADA

## Evidencia

![404 Not Found](https://github.com/user-attachments/assets/f5cf69e8-0f52-479d-a3a5-86960b833d0e)

---

# Conclusión

Las pruebas de seguridad básicas realizadas sobre SICSA permitieron validar correctamente:

- Protección de endpoints mediante JWT.
- Implementación de control de acceso basado en roles (RBAC).
- Validaciones contra intentos de SQL Injection.
- Manejo seguro de errores y rutas inexistentes.
- Restricción de acceso no autorizado al backend.

Los resultados obtenidos evidencian que el sistema implementa mecanismos básicos de seguridad adecuados para proteger la integridad y el acceso a la información.


# Prueba adicional — Validación de contraste y accesibilidad WCAG

## Descripción

Se realizó una validación visual de accesibilidad utilizando la extensión WCAG Contrast Checker en Google Chrome para verificar el contraste entre colores de fondo y texto dentro del sistema SICSA.

## Herramienta utilizada

- WCAG Contrast Checker.
- Google Chrome DevTools.

## Resultado esperado

El sistema debe cumplir con los niveles de contraste establecidos por las pautas WCAG para garantizar una correcta legibilidad y accesibilidad visual.

## Resultado obtenido

La herramienta validó correctamente el contraste de colores utilizado en la interfaz del sistema, obteniendo:

- Relación de contraste: 21:1
- Cumplimiento nivel AA.
- Cumplimiento nivel AAA.

Lo anterior garantiza adecuada visualización y accesibilidad para los usuarios.

## Estado

# APROBADA

## Evidencia

![Validación WCAG](https://github.com/user-attachments/assets/0d928e15-6672-4d26-8c91-a63d122bf4b1)


# Prueba adicional — Identificación de tecnologías utilizadas

## Descripción

Se realizó una validación de tecnologías implementadas en el frontend del sistema SICSA utilizando la extensión Wappalyzer en Google Chrome.

## Herramienta utilizada

- Wappalyzer.
- Google Chrome.

## Resultado esperado

La herramienta debe identificar correctamente las tecnologías utilizadas en el desarrollo del sistema.

## Resultado obtenido

La extensión identificó correctamente las tecnologías utilizadas en el sistema SICSA, entre ellas:

- React.
- Next.js 16.2.2.
- Tailwind CSS.
- Lucide Icons.

Esto confirma el correcto despliegue y funcionamiento de la arquitectura frontend implementada.

## Estado

# APROBADA

## Evidencia

![Tecnologías detectadas](https://github.com/user-attachments/assets/af34ed58-d00e-40d0-826d-b983e731c75c)



# Prueba adicional — Evaluación de accesibilidad con WAVE

## Descripción

Se realizó una evaluación de accesibilidad del dashboard del paciente utilizando la herramienta WAVE (Web Accessibility Evaluation Tool) con el fin de identificar posibles errores, alertas y validaciones relacionadas con accesibilidad web.

## Herramienta utilizada

- WAVE Accessibility Tool.
- Google Chrome.

## Resultado esperado

El sistema debe cumplir correctamente con criterios básicos de accesibilidad web, manteniendo bajo número de errores críticos y adecuada estructura semántica.

## Resultado obtenido

La herramienta WAVE mostró los siguientes resultados:

- 2 errores detectados.
- 0 errores de contraste.
- 5 alertas informativas.
- 2 características positivas detectadas.
- 6 elementos estructurales identificados.
- 5 componentes ARIA implementados.

Además, el sistema obtuvo un puntaje AIM de 9/10, evidenciando un alto nivel de accesibilidad visual y estructural.

## Estado

# APROBADA

## Evidencia

![Prueba WAVE](https://github.com/user-attachments/assets/dfe3fab0-524a-4a2f-baf1-ac933602c6d4)


