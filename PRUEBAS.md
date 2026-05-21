= PW3C-001 — Validación bajo estándares W3C =

== Objetivo ==
Validar que la estructura HTML del sistema SICSA cumpla con los estándares básicos definidos por el W3C, garantizando compatibilidad y correcta interpretación en navegadores web.

== Precondiciones ==
* Frontend del sistema SICSA desplegado y en ejecución.
* Conexión a internet.
* Acceso a la herramienta oficial W3C Validator.

== Herramienta utilizada ==
* W3C Nu Html Checker
* https://validator.w3.org/

== Datos de prueba ==
URL validada:

<code>
http://74.161.42.39:3001/login?role=patient
</code>

== Pasos de ejecución ==
# Ingresar al sitio oficial del validador W3C.
# Seleccionar la opción “Validate by URI”.
# Ingresar la URL del frontend del sistema SICSA.
# Ejecutar la validación HTML.
# Revisar los resultados generados por la herramienta.

== Resultado esperado ==
El sistema debe validar correctamente la estructura HTML y no presentar errores críticos que afecten el funcionamiento del aplicativo web.

== Resultado obtenido ==
La validación fue ejecutada exitosamente mediante W3C Nu Html Checker. El sistema no presentó errores críticos en la estructura HTML y la herramienta indicó que el documento fue validado correctamente.

== Estado ==
'''APROBADA'''

== Evidencia ==
<img width="1881" height="911" alt="image" src="https://github.com/user-attachments/assets/40f3ace4-ff0d-4a1c-9d39-0b29473195ec" />

<blockquote>
“Document checking completed. No errors or warnings to show.”
</blockquote>

