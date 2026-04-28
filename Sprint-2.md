# Proyecto Integrador 2
## Documento Maestro – Sprint 2
 
---
### Entregables
 
- ✔ Producto Software con la funcionalidad comprometida para el Sprint 2.
- ✔ Actualización de los documentos de las entregas pasadas (solo si se considera necesario).
- ✔ Backlog al día (¡Es necesario cerrar los Sprints!).
- ✔ Evidencias de las ceremonias.
- ✔ Segunda versión del Caso de Negocio.
- ✔ Casos de Prueba diseñados y ejecutados para el Sprint 2.
- ✔ Ejecución de Pruebas Automáticas de Software.
- ✔ Protocolo para las Pruebas de Usabilidad.
- ✔ Sustentación (hay sustentación para los clientes y para los profesores).

 
---
## Segunda Versión del Caso de Negocio

## 4. Finanzas
 
### Presupuesto Pre-Operación
 
| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|---|---|---|---|---|
| PERSONAL | Valor mensual | $1.800.000 COP (Desarrollador junior) | 3 | $5.400.000 |
| EQUIPOS | Computador portátil | $3.000.000 COP | 3 | $9.000.000 |
| LICENCIAS / ACTIVOS DIGITALES | Licencia | $150.000 COP | 3 | $450.000 |
| TRANSPORTE | Mensual | $120.000 COP | 3 | $360.000 |
| REGISTRO DE PROPIEDAD INTELECTUAL | Servicio | $400.000 COP | 1 | $400.000 |
| PUBLICIDAD | Campaña (redes sociales + publicidad física) | $700.000 COP | 1 | $700.000 |
| **TOTAL** | | | | **$16.310.000 COP** |
 
#### Justificación de Valores
 
- **Personal:** Se estimó un valor de $1.800.000 mensual por desarrollador considerando prácticas académicas o perfiles junior en Medellín, basado en rangos reportados por plataformas como Computrabajo, Glassdoor Colombia y observatorios laborales del sector TI.
- **Equipos:** El costo promedio de un portátil de desarrollo en Colombia oscila entre $2.5M y $4M COP (referencia: Mercado Libre, Alkosto, Éxito), por lo que se toma un promedio de $3.000.000.
- **Licencias:** Incluye herramientas como dominios, servicios cloud básicos o herramientas premium. Muchas son gratuitas en etapa académica, pero se estima un costo moderado.
- **Transporte:** Basado en tarifa integrada del sistema Metro de Medellín (~$3.200 por trayecto en 2026), estimando uso frecuente mensual.
- **Propiedad intelectual:** Basado en tarifas aproximadas de registro ante la SIC (Superintendencia de Industria y Comercio).
- **Publicidad:** Estimación de campañas básicas en redes sociales (Meta Ads / Google Ads) en Colombia.
---
 
### Presupuesto de la Operación
 
Una vez desarrollado el sistema, se estiman los costos necesarios para su funcionamiento continuo.
 
#### Costos Fijos
 
| Rubro | Valor mensual |
|---|---|
| Servidor (VPS / Cloud básico) | $200.000 |
| Base de datos / almacenamiento | $150.000 |
| Mantenimiento técnico | $1.200.000 |
| Licencias de software | $100.000 |
| **TOTAL** | **$1.650.000** |
 
##### Justificación
 
- **Servidor:** Basado en servicios como AWS, DigitalOcean o Render, con instancias básicas para aplicaciones web.
- **Base de datos:** Costos asociados a almacenamiento en la nube o servicios gestionados.
- **Mantenimiento:** Considera un desarrollador part-time para soporte del sistema.
- **Licencias:** Incluye herramientas SaaS o APIs necesarias.
#### Costos Variables
 
| Rubro | Valor por unidad o cliente |
|---|---|
| Uso de APIs de IA (Gemini) | $100 - $300 por 1.000 requests |
| Soporte por cliente | $5.000 |
| Escalabilidad infraestructura | Variable según uso |
 
##### Justificación
 
- **IA (Gemini):** Basado en costos públicos de APIs de modelos generativos (Google AI / OpenAI), donde el costo depende del número de consultas.
- **Soporte:** Tiempo estimado de atención por cliente.
- **Infraestructura:** Escala según número de usuarios activos.
---
 
## 5. Riesgos
 
### Inventario de Riesgos
 
Se identificaron los principales riesgos asociados al desarrollo e implementación del sistema MonetIA, considerando aspectos técnicos, operativos y de negocio.
 
| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Fallo en integración con IA | Problemas en la integración con la API de Gemini pueden impedir generar recomendaciones. |
| R2 | Datos inconsistentes | Errores en el registro de gastos pueden afectar los indicadores financieros. |
| R3 | Bajo rendimiento del sistema | El uso de múltiples consultas y gráficos puede afectar el rendimiento del sistema. |
| R4 | Sobrecostos en APIs | Uso excesivo de la API de IA puede generar costos mayores a los previstos. |
| R5 | Mala experiencia de usuario | Interfaces complejas pueden dificultar la interacción con el dashboard. |
| R6 | Pérdida de datos | Fallos en la base de datos pueden ocasionar pérdida de información financiera. |
| R7 | Problemas de seguridad | Accesos no autorizados pueden comprometer datos sensibles del proyecto. |
 
---
 
### Matriz de Probabilidad e Impacto
 
|  | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | | | | | |
| **Muy Probable** | | | R5 | R1, R2 | |
| **Posible** | | | R3, R4 | R7 | |
| **Poco Probable** | | | R6 | | |
| **Raro** | | | | | |
 
#### Justificación Individual
 
**R1 – Fallo en la integración con IA**
Se clasifica como probabilidad *posible* debido a que la dependencia de servicios externos como la API de Gemini puede generar fallos ocasionales por latencia o disponibilidad. Su impacto es *crítico*, ya que afecta directamente la funcionalidad principal del sistema: la generación de recomendaciones. Por ello se ubica en un nivel de riesgo **alto**.
 
**R2 – Datos inconsistentes en los gastos**
Se considera *muy probable*, ya que depende directamente de la entrada de datos por parte del usuario, lo que aumenta la posibilidad de errores. El impacto es *crítico*, porque afecta la precisión de los indicadores financieros y las recomendaciones de la IA. Por esta razón se clasifica como riesgo **extremo**.
 
**R3 – Bajo rendimiento del sistema**
Se clasifica como probabilidad *posible*, dado que el uso de múltiples consultas, cálculos y gráficos puede afectar el desempeño bajo ciertas condiciones. El impacto es *moderado*, ya que, aunque no detiene el sistema, sí afecta la experiencia del usuario. Se ubica como riesgo **moderado**.
 
**R4 – Sobrecostos en el uso de la API de IA**
Se considera probabilidad *posible*, ya que depende del volumen de uso por parte de los usuarios. El impacto es *moderado*, debido a que afecta principalmente el aspecto económico, pero no detiene la operación del sistema. Por ello se clasifica como riesgo **moderado**.
 
**R5 – Mala experiencia de usuario**
Se clasifica como *muy probable*, dado que el sistema incluye dashboards y múltiples funcionalidades que pueden generar confusión si no están bien diseñadas. El impacto es *moderado*, ya que afecta la adopción del sistema pero no su funcionamiento técnico. Se ubica como riesgo **moderado**.
 
**R6 – Pérdida de datos**
Se considera *poco probable*, ya que el uso de bases de datos modernas reduce este riesgo. Sin embargo, su impacto es *crítico*, debido a que implica la pérdida de información financiera sensible. Por esta razón se clasifica como riesgo **moderado**.
 
**R7 – Problemas de seguridad**
Se clasifica como probabilidad *posible*, debido a la exposición de endpoints y datos financieros en aplicaciones web. El impacto es *crítico*, ya que compromete la confidencialidad de la información. Se ubica como riesgo **alto**.
 
---
 
### Matriz RACI
 
Use la matriz RACI (R: Responsible, A: Accountable, C: Consulted, I: Informed) para establecer el nivel de involucramiento de las personas en el proyecto; incluido el Product Owner.
 
| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder |
|---|---|---|---|---|
| 1. Identificar riesgos | A | R | C | I |
| 2. Analizar y evaluar riesgos | A | R | C | I |
| 3. Priorizar riesgos | A | R | C | I |
| 4. Definir estrategias de mitigación | A | C | R | I |
| 5. Implementar acciones de mitigación | I | C | R | I |
| 6. Monitorear y controlar riesgos | A | R | C | I |
| 7. Comunicar estado de riesgos | A | R | C | I |
 
---
 
### Estrategias de Mitigación
 
**R1 – Fallo en la integración con IA**
Se implementará un sistema de respaldo (*fallback*) basado en reglas predefinidas cuando la API de Gemini no responda o falle. Adicionalmente, se controlará el tiempo de espera de las peticiones para evitar bloqueos del sistema.
*Responsable: Tech Lead (implementación) – Scrum Master (seguimiento)*
 
**R2 – Datos inconsistentes en los gastos**
Se establecerán validaciones estrictas tanto en frontend como en backend para asegurar la calidad de los datos ingresados. Además, se implementarán restricciones de formato, rangos válidos y confirmaciones de usuario antes de guardar la información.
*Responsable: Tech Lead (implementación) – Product Owner (definición de reglas)*
 
**R3 – Bajo rendimiento del sistema**
Se optimizarán las consultas a la base de datos mediante el uso de agregaciones y reducción de carga en memoria. También se implementarán técnicas de carga progresiva (*lazy loading*) en el frontend para mejorar la experiencia del usuario.
*Responsable: Tech Lead*
 
**R4 – Sobrecostos en el uso de la API de IA**
Se limitará la generación de recomendaciones mediante un enfoque bajo demanda (botón "Generar recomendaciones"), evitando llamadas innecesarias a la API. Adicionalmente, se controlará el número de peticiones por usuario.
*Responsable: Product Owner (definición) – Tech Lead (implementación)*
 
**R5 – Mala experiencia de usuario**
Se aplicarán principios de usabilidad y diseño centrado en el usuario, incluyendo mejoras en contraste visual, claridad de información y simplificación de interfaces. Se realizarán pruebas de usuario para validar la comprensión del sistema.
*Responsable: Scrum Master (coordinación) – Tech Lead (implementación)*
 
**R6 – Pérdida de datos**
Se implementarán mecanismos de respaldo (*backups*) periódicos en la base de datos y control de versiones en el sistema. También se validará la integridad de los datos antes de operaciones críticas.
*Responsable: Tech Lead*
 
**R7 – Problemas de seguridad**
Se implementarán mecanismos de autenticación y autorización en los endpoints del backend, asegurando que solo usuarios autorizados puedan acceder a la información. Además, se evitará exponer datos sensibles en las respuestas del sistema.
*Responsable: Tech Lead – Scrum Master (seguimiento)*
 
---
 
## Protocolo Pruebas de Usabilidad
 
Planear las pruebas de usabilidad con los usuarios finales que van a utilizar el sistema, usando como referencia el "Protocolo de Pruebas de Usabilidad".

### Objetivos de las Pruebas
 
- Verificar que los usuarios pueden completar las tareas clave sin asistencia externa.
- Identificar puntos de fricción en la navegación y comprensión de la información financiera.
- Medir la eficacia de los componentes de IA (recomendaciones, predicciones, chat financiero).
- Evaluar la claridad del lenguaje, íconos y estructuras visuales.

 
## Participantes
 
**Perfil objetivo:**
- Gestores de proyectos con experiencia en seguimiento presupuestario.
- Coordinadores financieros o administrativos que trabajan con reportes de gastos.
- No se requiere conocimiento técnico previo en software de IA.
- gente inexperta en proyectos que pruebe la pagina.
**Número de participantes:** 5 a 8 personas.
 
 
### Tareas de Usabilidad
 
#### Tarea 1 — Crear un nuevo proyecto
 
**Enunciado para el usuario:**
> "Imagina que tu equipo va a iniciar un nuevo proyecto de infraestructura tecnológica con un presupuesto de 80 millones de pesos, que comienza en mayo y termina en octubre de este año. Ingresa esta información en el sistema."
 
**Objetivo real del usuario:** Registrar un proyecto con nombre, fechas y presupuesto desde cero.
 
**Flujo esperado:** `/projects/new` → formulario → redirección a detalle del proyecto.
 
**Criterios de evaluación:**
- Tiempo en completar la tarea (benchmark: menos de 3 minutos).
- Tasa de éxito sin ayuda (meta: 100%).
- Número de errores o retrocesos en el formulario.
- Comprensión del campo "Presupuesto" con formato COP.

 
#### Tarea 2 — Registrar un gasto en un proyecto existente
 
**Enunciado para el usuario:**
> "Acabas de recibir una factura por servicios en la nube por 2.500.000 pesos, correspondiente al 15 de abril. Regístrala en el proyecto que acabas de crear o en uno de los proyectos existentes."
 
**Objetivo real del usuario:** Agregar un gasto con categoría, monto y fecha desde el detalle del proyecto.
 
**Flujo esperado:** `/projects/[id]` → sección "Registrar gastos" → formulario → confirmación visual.
 
**Criterios de evaluación:**
- Tiempo en completar la tarea (benchmark: menos de 2 minutos).
- El usuario encuentra el formulario sin instrucciones adicionales.
- Selección correcta de categoría.
- Comprensión del mensaje de confirmación o actualización del dashboard.


#### Tarea 3 — Consultar el estado presupuestario de un proyecto
 
**Enunciado para el usuario:**
> "Necesitas preparar un informe rápido sobre el estado financiero de uno de tus proyectos. Averigua cuánto se ha gastado, cuánto queda disponible y si el proyecto tiene alguna alerta activa."
 
**Objetivo real del usuario:** Interpretar los KPIs financieros y alertas sin necesitar instrucciones externas.
 
**Flujo esperado:** `/projects/[id]` → tarjetas KPI → alertas de presupuesto → gráficos del dashboard financiero.
 
**Criterios de evaluación:**
- El usuario puede responder verbalmente las tres preguntas (gastado, disponible, alertas) en menos de 2 minutos.
- Comprensión correcta de los indicadores "Consumo" y "Presupuesto restante".
- Identificación espontánea de alertas de color (rojo/amarillo).
- Satisfacción con la claridad de la información (escala 1–5).

 
#### Tarea 4 — Generar y leer recomendaciones de IA para un proyecto
 
**Enunciado para el usuario:**
> "Quieres saber si la inteligencia artificial tiene sugerencias para optimizar los costos del proyecto. Búscalas y cuéntanos qué acciones recomendarías tomar con base en lo que encontraste."
 
**Objetivo real del usuario:** Acceder, generar e interpretar las recomendaciones generadas por Gemini.
 
**Flujo esperado:** `/projects/[id]` → sección "Recomendaciones IA" → botón "Generar recomendaciones" → lectura e interpretación.
 
**Criterios de evaluación:**
- El usuario encuentra el botón de generación sin ayuda.
- Tiempo de espera percibido durante la generación (indicador de carga visible).
- Comprensión de los niveles de prioridad (Alta, Media, Baja).
- El usuario puede parafrasear al menos una recomendación con sus propias palabras.
- Satisfacción con la utilidad percibida de las sugerencias (escala 1–5).

 
#### Tarea 5 — Consultar predicciones de riesgo en AI Insights
 
**Enunciado para el usuario:**
> "Tienes una reunión con la dirección en una hora y necesitas explicar qué tan probable es que alguno de los proyectos se salga del presupuesto. Usa el sistema para encontrar esa información."
 
**Objetivo real del usuario:** Navegar a la sección de predicciones, interpretar la gráfica de proyección y los factores de riesgo.
 
**Flujo esperado:** Sidebar → "AI Insights" (`/predictions`) → resumen de severidad → gráfica → factores de riesgo.
 
**Criterios de evaluación:**
- El usuario encuentra la sección desde el sidebar sin instrucciones.
- Comprensión de la gráfica de 3 escenarios (optimista, esperado, pesimista).
- El usuario puede identificar el proyecto con mayor riesgo.
- Tiempo de interpretación del panel completo (benchmark: menos de 3 minutos).
- Satisfacción con la claridad visual (escala 1–5).

 
#### Tarea 6 — Usar el asistente financiero de chat
 
**Enunciado para el usuario:**
> "Imagina que no tienes tiempo de revisar todos los proyectos uno por uno. Usa el asistente del sistema para preguntarle cuál es el proyecto que más presupuesto ha consumido y qué categoría concentra más gastos."
 
**Objetivo real del usuario:** Interactuar con el chatbot financiero para obtener información consolidada en lenguaje natural.
 
**Flujo esperado:** Botón flotante o menú → `/chat` → formulación de pregunta → lectura de respuesta.
 
**Criterios de evaluación:**
- El usuario descubre el acceso al chat sin instrucciones (ícono flotante).
- La pregunta formulada es reconocida correctamente por el sistema.
- La respuesta es comprensible sin conocimientos técnicos.
- Número de intentos necesarios para obtener la respuesta deseada.
- Satisfacción general con la experiencia del chat (escala 1–5).

 
###  Hipótesis de Usabilidad
 
Las hipótesis están formuladas con base en decisiones de diseño actuales y suposiciones sobre el comportamiento del usuario:
 
| # | Hipótesis | Base del diseño |
|---|-----------|-----------------|
| H1 | Los usuarios completarán el formulario de nuevo proyecto sin errores gracias al formato automático del campo "Presupuesto" (COP con separadores). | Campo con formateo dinámico en `NewProjectPage`. |
| H2 | Los usuarios no sabrán de forma inmediata que deben presionar "Generar recomendaciones" para obtener sugerencias de IA, ya que el estado vacío no es suficientemente llamativo. | Estado vacío con texto pequeño en `ProjectRecommendations`. |
| H3 | La gráfica de proyección presupuestaria (3 escenarios) será interpretada correctamente por usuarios con experiencia financiera, pero resultará confusa para perfiles más operativos. | Gráfica SVG en `PredictionsPage` sin leyenda interactiva. |
| H4 | El botón flotante del chat será descubierto por la mayoría de usuarios sin instrucciones, pero algunos lo asociarán con "soporte técnico" en lugar de "consulta financiera". | Ícono de burbuja de mensaje en `AppShell`. |
| H5 | Las alertas de presupuesto (rojo/amarillo) serán identificadas correctamente, pero la diferencia entre "Moderada" y "Crítica" no será intuitiva sin leer el texto. | Uso de colores y badges en `ProjectDetailsPage`. |
| H6 | Los usuarios comprenderán la diferencia entre "Gastos directos" y "Costo de roles" en los KPIs del proyecto después de leer las etiquetas, sin necesidad de documentación adicional. | KPI cards con subtítulo en `ProjectDetailsPage`. |
 
 
### Preguntas de Investigación
  
**Relacionadas con navegación y descubrimiento:**
- ¿Los usuarios encuentran las secciones principales (Dashboard, Proyectos, AI Insights, Chat) sin usar el buscador o ayuda externa?
- ¿El sidebar comunica claramente la jerarquía y propósito de cada sección?
**Relacionadas con formularios y registro de datos:**
- ¿El usuario comprende qué información es obligatoria y cuál es opcional al crear un proyecto o gasto?
- ¿El formato del campo de presupuesto (COP con separadores de miles) reduce o genera errores?
**Relacionadas con la interpretación financiera:**
- ¿Los usuarios pueden extraer conclusiones accionables de los KPIs sin formación previa en el sistema?
- ¿Las alertas de color (rojo/ámbar) son suficientes para comunicar urgencia sin leer el texto completo?
**Relacionadas con la IA:**
- ¿Los usuarios confían en las recomendaciones generadas por IA o las cuestionan?
- ¿El tiempo de respuesta al generar recomendaciones (indicador de carga) es tolerado o genera abandono?
- ¿El chatbot responde preguntas financieras de manera que el usuario considere útil y precisa?
**Relacionadas con la satisfacción general:**
- ¿El sistema genera confianza como herramienta de toma de decisiones financieras?
- ¿Hay elementos que el usuario encuentre innecesarios o que le generen confusión recurrente?
 
### Criterios de Evaluación
 
### Métricas cuantitativas
 
| Métrica | Descripción | Benchmark esperado |
|---------|-------------|-------------------|
| Tasa de éxito por tarea | % de usuarios que completan cada tarea sin ayuda | ≥ 80% en todas las tareas |
| Tiempo de completitud | Segundos/minutos por tarea | Ver benchmarks por tarea (sección 4) |
| Número de errores | Clics en elementos incorrectos, retrocesos, recargas | ≤ 2 errores por tarea |
| Número de intentos | Veces que el usuario debe intentar una acción antes de lograrlo | ≤ 1 reintento por tarea |
| Tasa de abandono | % de usuarios que no completan la tarea | ≤ 10% por tarea |
 
### Métricas cualitativas
 
| Métrica | Método de recolección | Escala |
|---------|----------------------|--------|
| Satisfacción por tarea | Pregunta post-tarea | 1 (muy insatisfecho) a 5 (muy satisfecho) |
| Confianza en la IA | Pregunta abierta + escala | 1 a 5 |
| Claridad de la información | Observación + pregunta directa | 1 a 5 |
| Satisfacción general (SUS simplificado) | Cuestionario al final | 0 a 100 |
 
 

## Cronograma de Ejecución (Sprint 3)
 
| Actividad | Responsable | Fecha estimada |
|-----------|-------------|----------------|
| Revisión y aprobación de este plan | Equipo completo | Inicio Sprint 3 |
| Preparación del ambiente de pruebas | Desarrollador backend/frontend | Semana 1, Sprint 3 |
| Reclutamiento de participantes | Product Owner / Equipo | Semana 1, Sprint 3 |
| Ejecución de sesiones (5–8 participantes) | Moderador + Observador | Semana 2, Sprint 3 |
| Análisis de resultados y síntesis | Equipo UX / Diseño | Semana 2–3, Sprint 3 |
| Presentación de hallazgos y plan de mejoras | Todo el equipo | Cierre Sprint 3 |
 
---
 
## Pruebas Automáticas de Software
 
| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| Creación de proyectos | Integración / API | Se valida que el sistema permita crear un proyecto correctamente cuando el usuario envía datos válidos, verificando que el endpoint responda exitosamente y que la información quede registrada. |
| Creación de proyectos con datos inválidos | Integración / API | Se prueba un flujo alternativo donde faltan campos obligatorios o se envían valores incorrectos, garantizando que el sistema rechace la solicitud y devuelva errores de validación. |
| Consulta de proyectos registrados | Integración / API | Se verifica que el sistema pueda listar o consultar los proyectos existentes, asegurando que el frontend pueda consumir correctamente la información del backend. |
| Registro de gastos asociados a un proyecto | Integración / API | Se comprueba que un gasto pueda registrarse correctamente y quedar asociado a un proyecto y una categoría, ya que esta funcionalidad es central para el control financiero de MonetIA. |
| Registro de gastos con monto inválido | Integración / API | Se valida un flujo alternativo en el que el usuario intenta registrar un gasto con un monto negativo, vacío o no permitido, evitando inconsistencias en los datos financieros. |
| Gestión de categorías de gasto | Integración / API | Se prueba que las categorías puedan ser creadas o consultadas correctamente, ya que permiten clasificar los gastos y alimentar los análisis financieros del sistema. |
| Cálculo de consumo del presupuesto | Unitaria | Se valida la lógica encargada de calcular cuánto presupuesto ha sido consumido a partir de los gastos registrados, sin depender de la interfaz ni de servicios externos. |
| Generación de recomendaciones financieras | Unitaria / Servicio | Se prueba la lógica del servicio de recomendaciones para verificar que genere sugerencias coherentes según el estado del proyecto, presupuesto, gastos y categorías dominantes. |
| Generación de recomendaciones cuando falla la IA | Unitaria / Flujo alternativo | Se valida que el sistema use correctamente el mecanismo de respaldo cuando no hay API Key de Gemini o cuando el servicio externo falla, evitando que la aplicación se rompa. |
| Consulta de recomendaciones desde el frontend | Integración / API | Se verifica que el frontend pueda solicitar recomendaciones al backend y recibir una respuesta válida en formato JSON para mostrarla al usuario. |
| Validación de construcción del frontend | Build / Estática | Se ejecuta el proceso de construcción del frontend para comprobar que no existan errores de TypeScript, dependencias o estructura que impidan desplegar la aplicación. |
| Calidad general del código | Análisis estático | Se usa SonarQube como herramienta complementaria para detectar code smells, duplicación, posibles vulnerabilidades y problemas de mantenibilidad. No reemplaza las pruebas automáticas, pero aporta evidencia adicional de calidad. |

 
### Extras
 
- Corregir los elementos detectados en el Sprint 1 por las herramientas de análisis estático de código.
- Ejecutar las pruebas automáticas en cada pull request y evitar un merge si las pruebas fallan.
- Llevar un control sobre el coverage del código.
---