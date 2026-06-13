# Mi Blog Técnico

# Mejorando el registro de usuarios en una plataforma de cursos

## Contexto

Durante el desarrollo de una plataforma de cursos online, el equipo detectó algunos inconvenientes en el proceso de registro de nuevos usuarios. La funcionalidad permitía crear cuentas rápidamente, pero comenzaron a aparecer errores relacionados con la información ingresada.

El objetivo del proyecto era mejorar la experiencia de registro para evitar problemas posteriores en el acceso a la plataforma.

---

## Problema

El principal problema identificado fue que los usuarios podían registrarse utilizando correos electrónicos incorrectos o incompletos.

Por ejemplo:

* Correos sin “@”
* Correos escritos con errores
* Campos obligatorios vacíos

Esto generaba dificultades porque algunos usuarios no podían recibir confirmaciones de cuenta ni recuperar sus contraseñas.

Además, se observó confusión durante el proceso de registro, ya que el sistema no mostraba mensajes claros cuando ocurría un error.

---

## Acciones

Para resolver este problema, se realizaron varias acciones:

### 1. Revisión del problema

El equipo revisó el flujo de registro para identificar en qué momento ocurrían los errores.

### 2. Mejora de validaciones

Se agregaron validaciones para:

* Verificar que el correo tuviera un formato correcto.
* Evitar enviar formularios vacíos.
* Mostrar mensajes de error claros para orientar al usuario.

### 3. Post-mortem constructivo

Después de implementar la solución, el equipo realizó una revisión para reflexionar sobre lo sucedido.

Se identificó que el problema podría haberse detectado antes si se hubieran realizado más pruebas desde etapas iniciales del desarrollo.

Como mejora, se decidió incorporar revisiones tempranas antes de lanzar nuevas funcionalidades.

---

## Aprendizajes

Este desafío permitió aprender varias lecciones importantes:

* La importancia de validar información antes de guardar datos.
* La necesidad de escribir mensajes de error fáciles de entender.
* El valor de revisar problemas sin buscar culpables, enfocándose en mejorar el proceso.

También se entendió que pequeños errores técnicos pueden impactar significativamente en la experiencia de las personas usuarias.

---

## Evidencia de control de versiones

Durante el proyecto se documentaron los cambios realizados mediante commits en GitHub, permitiendo registrar mejoras y mantener un historial de modificaciones del sistema.

Ejemplo de commits:

* “Se agregan validaciones de email”
* “Mejora de mensajes de error en registro”
* “Corrección de campos obligatorios”

---

## Reflexión sobre feedback radicalmente sincero

Durante el proceso se buscó aplicar feedback claro, específico y respetuoso entre integrantes del equipo.

En lugar de señalar errores de forma general, se intentó explicar concretamente qué podía mejorarse y cómo hacerlo. Esto ayudó a generar conversaciones más constructivas y enfocadas en encontrar soluciones.
