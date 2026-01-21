# Aplicacion de la Inteligencia Artificial (IA) en entornos IT

## Contexto y objetivo
La empresa opera en el sector de servicios IT (administracion de sistemas y soporte a clientes).
El objetivo es modernizar procesos para optimizar la produccion del servicio, mejorar la toma de
decisiones y personalizar la relacion con los clientes.

## Fase 1. Tipos de IA y aplicabilidad en el sector productivo
- **IA estrecha (debil o especializada):** Es la unica disponible hoy. En IT permite:
  - Clasificar y priorizar tickets automaticamente.
  - Detectar anomalias en logs y metricas de infraestructura.
  - Recomendar pasos de resolucion basados en casos previos.
- **IA general (fuerte):** No existe implementacion practica. En el futuro podria coordinar
  de extremo a extremo tareas de soporte, planificacion, comunicacion con clientes y mejoras
  de arquitectura sin limites de dominio.
- **Superinteligencia artificial:** Concepto hipotetico. Superaria capacidades humanas y
  requeriria controles eticos, legales y de seguridad muy estrictos.

## Fase 2. Machine Learning (aprendizaje automatico)
Las tecnicas mas relevantes para el sector IT son:
- **Supervisado:** Aprender con datos etiquetados. Ejemplo: predecir fallos o clasificar
  incidentes por severidad usando historicos de tickets.
- **No supervisado:** Encontrar patrones sin etiquetas. Ejemplo: agrupar activos o servicios
  con comportamientos similares para detectar desviaciones.
- **Por refuerzo:** Aprender con prueba y error. Ejemplo: un sistema que ajusta
  automaticamente la asignacion de tecnicos en funcion de tiempos de resolucion y SLAs.

## Fase 3. Aplicaciones de la IA en el sector
- **Automatizacion de procesos:** triage de tickets, respuestas iniciales, enriquecimiento
  de incidencias, automatizacion de tareas repetitivas.
- **Optimizacion de produccion y logistica:** planificacion de capacidad, asignacion de
  turnos y rutas de tecnicos, gestion de inventario de repuestos.
- **Personalizacion de productos y servicios:** recomendaciones de mantenimiento
  proactivo y planes de soporte ajustados al uso real del cliente.
- **Analisis predictivo y toma de decisiones:** prediccion de riesgos de caida de servicios,
  alertas anticipadas de incumplimiento de SLA y estimacion de costos.

## Estrategia de implementacion (resumen)
1. **Mapeo de procesos y datos:** identificar puntos de dolor, fuentes de datos y calidad.
2. **Gobierno y seguridad:** politicas de privacidad, acceso, trazabilidad y compliance.
3. **Pilotos con KPIs:** seleccionar 1-2 casos de uso con impacto medible.
4. **Integracion y MLOps:** conectar con ITSM/monitorizacion y automatizar despliegues.
5. **Escalado y cambio organizativo:** formacion, comunicacion y mejora continua.

---

## Actividad 6.1. Ejemplo de uso de cada tipo de aprendizaje automatico
**Empresa elegida:** proveedor de administracion de sistemas y soporte IT para PYMEs.

- **Aprendizaje supervisado:** entrenar un modelo con historicos etiquetados de tickets
  (categoria, prioridad, causa raiz) para predecir la prioridad y el equipo responsable al
  crear un nuevo incidente, reduciendo el tiempo de triage.
- **Aprendizaje no supervisado:** aplicar clustering sobre metricas de servidores y
  estaciones para descubrir grupos con patrones de consumo similares y detectar
  comportamientos anormales sin etiquetas previas.
- **Aprendizaje por refuerzo:** optimizar la asignacion de tecnicos a incidencias en tiempo
  real. El sistema recibe recompensa cuando se resuelven tickets dentro del SLA y penaliza
  asignaciones que aumentan el tiempo medio de resolucion.

## Actividad 6.2. Ejemplos de empresas que usan IA en el sector y beneficios
- **ServiceNow (ITSM con IA):** usa IA para clasificacion de tickets, sugerencias de
  resolucion y busqueda en base de conocimiento. Beneficios: mayor automatizacion,
  tiempos de respuesta menores y mejor experiencia del usuario final.
- **IBM (Watson AIOps):** aplica IA para correlacionar eventos, reducir ruido de alertas y
  priorizar incidentes. Beneficios: deteccion mas rapida de causa raiz y menor carga
  operativa.
- **Microsoft (Azure/AIOps y Copilot):** integra IA para analizar logs, recomendar
  acciones y acelerar la resolucion de incidencias. Beneficios: mejora de decisiones y
  reduccion de tiempos de diagnostico.
- **Dynatrace (AIOps):** usa IA para deteccion de anomalias y analisis de dependencias en
  aplicaciones. Beneficios: observabilidad proactiva y reduccion de caidas no previstas.
