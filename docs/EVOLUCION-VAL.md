# Evolución de Val — decisiones de dirección (diciembre 2026)

**Estado:** decisiones de dirección y propuestas experimentales. Todavía no hay nada implementado.
**Versión completa:** la documentación interna con detalles técnicos y de infraestructura está en un repositorio privado. Este documento es la versión pública y no incluye infraestructura, credenciales ni datos.

## Qué se decide

- Valdoria sigue en este repositorio: web bilingüe, identidad visual, personalidad de Val, recursos y base de conocimiento. No se crea otro repositorio.
- Val pasa a funcionar sobre el motor de agente de **Khun Aran**, otro proyecto de Nomad Prompters ya operativo en el ámbito de restauración (reservas, consulta de carta, paso a una persona del equipo, voz, confirmaciones por correo y gestión de privacidad).
- Ese proyecto de origen **no se modifica**: Val tiene sus propios datos, almacenamiento y credenciales. Solo se reutilizan la arquitectura, el método de trabajo y la documentación.
- El agente y la voz de Val se desacoplan de HeyGen. Pendiente: comprobar los derechos de uso de la imagen de Val fuera de ese servicio.

## Qué hay que adaptar

- Reservas: de mesas de restaurante a estancias de hotel (fechas de entrada y salida, ocupación, tipo de residencia).
- Carta → servicios del hotel: restauración, spa, experiencias. Incluye menús, ingredientes y alérgenos; no inferir alérgenos sin información explícita.
- Base de conocimiento de Val, migrada a la del proyecto.
- Solo datos sintéticos.

Valdoria es un hotel rural ficticio en Tarancón (Cuenca) con ocho residencias. Los escenarios de 300 huéspedes del laboratorio son una carga sintética de prueba, no la capacidad declarada del establecimiento.

## Val y el Rural Sovereign AI Lab

Val es el caso de prueba principal del Rural Sovereign AI Lab (Nomad Prompters, Saceruela): estudiar si un agente empresarial con modelos de pesos abiertos, ejecutado en local, mantiene capacidades útiles, integridad de operaciones y rendimiento cuando se pierde la conexión a Internet.

- Val es una capa de IA que trabaja con las aplicaciones del negocio mediante herramientas autorizadas. No sustituye un PMS, ERP o CRM ni se desarrolla una suite hotelera completa; se usan aplicaciones existentes o simuladores acotados.
- Paso clave: sustituir el modelo en la nube por un modelo abierto en local y medir latencia, calidad, concurrencia y comportamiento ante cortes.
- Se distinguirá entre funciones esenciales y funciones que pueden degradarse sin conexión.

### Escenarios a estudiar

1. **48 horas sin Internet (duración propuesta):** mantener recepción, entradas y salidas, ocupación, restauración, cargos internos, atención de Val y coordinación interna dentro del alcance simulado. Pagos externos y servicios de terceros no se presuponen disponibles.
2. **Fallo de un nodo:** evaluar replicación, recuperación y continuidad si se dispone de dos equipos. Definir objetivos de recuperación, capacidad degradada y cómo evitar inconsistencias antes de prometer alta disponibilidad. Dos nodos por sí solos no garantizan tolerancia a fallos.

### Canal público y sincronización

Un servidor local sin conexión no puede atender a clientes externos, aunque sí servicios internos. Se evaluarán alternativas para solicitudes recibidas durante un corte (cola persistente, broker de mensajes o inventario reservado al canal online), teniendo claro que una solicitud en cola no es una reserva confirmada. Hay que definir fuente de verdad, idempotencia, identificadores únicos, control de inventario y conciliación al reconectar, y no confirmar nunca disponibilidad que no se pueda garantizar.

## Cómo se trabaja

Por etapas y con confirmación de José antes de cualquier cambio en automatizaciones, contenedores o servidor. Siguiente paso: definir operaciones críticas y criterios de aceptación medibles antes de implementar.
