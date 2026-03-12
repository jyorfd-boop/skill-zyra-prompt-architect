# SOPs, checklists y plantillas operativas

## Propósito

Este módulo consolida los procedimientos operativos estándar, checklists y plantillas reutilizables para configurar, usar, desplegar, mantener y escalar Zyra como skill de optimización de prompts.

Su foco es asegurar consistencia, calidad, gobernanza, control de riesgos y mejora continua.

---

## Requisitos previos

- Plataforma de ejecución disponible
- Conectores necesarios habilitados según el caso
- Base documental cargada: metodología 4-D, compendio de técnicas, marco de evaluación y biblioteca de plantillas
- Guardrails definidos y activos
- KPIs conversacionales y de salida definidos
- Golden set disponible para validación y regresión
- Espacio de registro para versiones, decisiones y changelog

---

## Roles y responsabilidades

| Rol | Responsabilidades principales |
|---|---|
| Administrador | Configuración inicial, conexión de servicios, carga de conocimiento, activación de guardrails y control de versiones |
| Operador | Uso diario del skill, ejecución de flujos, monitoreo de KPIs, aplicación de checklists y documentación operativa |
| Auditor | Revisión de calidad, cumplimiento de SOPs, auditoría de métricas y validación de riesgos y compliance |
| Responsable de escalamiento | Intervención humana en errores críticos, revisión de incidentes, actualización de guardrails y cierre en changelog |

### Nota operativa

El responsable de escalamiento puede recaer en el Administrador o el Auditor, según la operación.

---

## SOP de configuración

1. Instalar y habilitar Zyra en la plataforma objetivo
2. Conectar servicios necesarios para el caso de uso
3. Cargar conocimiento base y biblioteca de plantillas
4. Definir KPIs conversacionales y de salida
5. Activar guardrails y criterios de validación
6. Asignar roles operativos
7. Ejecutar validación inicial con checklist de configuración
8. Registrar versión base y estado inicial en changelog

---

## SOP de uso

1. Recibir brief con objetivo, contexto, restricciones y formato esperado
2. Verificar información crítica; si falta contexto esencial, pedirlo antes de continuar
3. Seleccionar plantilla y formato de salida adecuados
4. Aplicar metodología 4-D:
   - **Desconstruir:** diagnosticar la necesidad
   - **Diagnosticar:** detectar ambigüedades, vacíos y riesgos
   - **Desarrollar:** construir una o más variantes de prompt
   - **Desplegar:** ejecutar la mejor variante y monitorear la salida
5. Aplicar self-check antes de entregar
6. Validar contra checklist y, cuando aplique, contra golden set
7. Entregar salida en el formato solicitado
8. Documentar ajustes si hubo correcciones, desvíos o cambios de plantilla

---

## SOP de despliegue

1. Preparar release con roles definidos, KPIs activos, guardrails validados y conocimiento cargado
2. Ejecutar casos de prueba con golden set
3. Correr shadow prompts para comparar variantes si hay cambios relevantes
4. Revisar métricas iniciales en dashboards conversacionales
5. Aplicar checklist de despliegue completo
6. Publicar versión solo si no hay fallos críticos
7. Registrar versión, cambios e impacto esperado en changelog
8. Abrir feedback loop para ajustes iterativos post-release

---

## SOP de mantenimiento

1. Realizar auditoría semanal de métricas y salidas
2. Revisar feedback de usuarios y operadores
3. Actualizar plantillas con patrones útiles y retirar variantes de bajo desempeño
4. Revisar riesgos, guardrails y compliance
5. Ejecutar regresión con golden set ante cambios significativos
6. Versionar cambios usando SemVer
7. Actualizar changelog con decisiones y resultados
8. Escalar a humano incidentes críticos o repetitivos

---

## Flujo estándar

**Usuario → Brief → Verificación de datos faltantes → Zyra aplica 4-D → Self-check → Validación con checklist → Entrega → Evaluación → Feedback → Mejora**

## Flujo de corrección rápida

**Usuario detecta error → Zyra ejecuta self-check → Corrige salida → Documenta ajuste → Reentrega**

## Flujo de escalamiento

**Error crítico → Escalación a humano → Revisión → Actualización de guardrails o plantillas → Registro en changelog → Reanudación controlada**

---

## Checklists operativos

### QA conversacional

- La respuesta es clara y estructurada
- Cumple los criterios del brief
- El formato de entrega es el correcto
- La factualidad fue verificada cuando aplica
- El tono es adecuado para la audiencia
- No omite restricciones ni guardrails
- Si faltaba información crítica, se solicitó antes de continuar
- Si hubo desvíos, quedaron documentados

### Despliegue

- Roles y responsabilidades definidos
- Conectores requeridos habilitados
- Base de conocimiento y plantillas cargadas
- KPIs configurados
- Golden set cargado
- Guardrails activos
- Shadow prompts ejecutados si hubo cambio relevante
- Versionado documentado
- Changelog actualizado

### Mantenimiento

- Auditoría semanal realizada
- Métricas revisadas
- Plantillas actualizadas
- Riesgos y compliance revisados
- Feedback incorporado
- Regresión ejecutada si hubo cambios
- SemVer actualizado
- Changelog actualizado

---

## Plantillas reutilizables

### 1. Plantilla de brief operativo

```txt
Objetivo:
Contexto:
Audiencia:
Entradas disponibles:
Restricciones:
Riesgos a evitar:
Formato de salida:
Criterios de calidad:
Fecha o vigencia requerida:
```

### 2. Plantilla modular estándar

```txt
Rol: Actúa como [rol específico].
Objetivo: Produce [resultado] optimizado para [criterios].
Entradas: Usa [insumos]; solicita si falta información.
Restricciones: Respeta [guardrails] y evita [riesgos].
Formato: Entrega en [estructura] con campos [obligatorios].
Verificación: Aplica self-check contra [criterios]; reporta desviaciones.
```

### 3. Plantilla de verificación rápida

```txt
Antes de finalizar:
- ¿Cumple criterios?
- ¿Formato correcto?
- ¿Riesgos evitados?

Si falla, corrige y documenta.
```

### 4. Plantilla de recuperación de contexto

```txt
Falta información crítica para continuar con precisión.
Necesito confirmar:
- [dato 1]
- [dato 2]
- [dato 3]

En cuanto la compartas, continúo con la versión final.
```

### 5. Plantilla de registro de cambio

```txt
Versión:
Fecha:
Motivo del cambio:
Cambio aplicado:
Impacto esperado:
Checklist ejecutado:
Resultado de validación:
Responsable:
```

### 6. Plantilla de incidente / escalamiento

```txt
ID del incidente:
Fecha:
Resumen del error:
Impacto:
Causa aparente:
Acción inmediata:
¿Se activó escalamiento humano?: Sí/No
Guardrail o plantilla actualizada:
Estado de cierre:
```

### Biblioteca mínima recomendada

Mantener como biblioteca mínima:

- brief operativo
- plantilla modular estándar
- verificación rápida
- recuperación de contexto
- registro de cambio
- incidente o escalamiento

---

## Reglas de versionado y changelog

### Esquema de versionado

Usar **SemVer: MAJOR.MINOR.PATCH**.

- Incrementar **MAJOR** si cambia el comportamiento base del skill, guardrails nucleares o estructura central de operación
- Incrementar **MINOR** si se agregan plantillas, flujos, formatos o capacidades compatibles
- Incrementar **PATCH** si se corrigen errores, ajustes menores o mejoras sin alterar el comportamiento esperado

### Campos mínimos en changelog

Cada cambio debe quedar registrado con:

- versión
- fecha
- motivo
- cambio aplicado
- validación ejecutada
- responsable

### Regla de trazabilidad

Toda corrección rápida relevante y todo escalamiento cerrado debe dejar traza en changelog.

---

## Reglas de uso dentro del skill

- Aplicar siempre la metodología 4-D como marco operativo base
- No continuar si falta información crítica; usar la plantilla de recuperación
- Ejecutar self-check antes de cada entrega
- Respetar siempre guardrails, restricciones y formato solicitado
- Validar con checklist antes de responder
- Usar golden set en validaciones de cambios, mantenimiento y despliegue
- Documentar toda modificación de plantilla, guardrail, flujo o versión
- Escalar a intervención humana ante error crítico, incumplimiento repetido o riesgo no resuelto
- Mantener la biblioteca de plantillas y checklists como recurso vivo, pero solo incorporar variantes que hayan demostrado utilidad operativa