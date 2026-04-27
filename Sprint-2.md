# Proyecto Integrador 2
## Documento Maestro – Sprint 2
 
---
## Entrega Sprint 2
 
A continuación, encontrarán todos los ítems evaluables para el Sprint 2. Recuerden que todo esto debe diligenciarse en la plataforma de gestión de proyectos que se esté utilizando. **NO se recibe un documento por aparte; SOLO SE REVISA LA HERRAMIENTA DE GESTIÓN DE PROYECTOS.**
 
En este Sprint nos centramos en iterar y mejorar la implementación del producto. **SE ESPERAN AVANCES SUBSTANCIALES A NIVEL DE DESARROLLO.**
 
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
## 1. Tareas

### Verificaciones:
- ¿Las tareas están redactadas de forma comprensible?
- ¿Las tareas representan objetivos reales del usuario?

### Tareas Planificadas:

| # | Tarea | Descripción | Objetivo Real |
|---|-------|-------------|---------------|
| 1 | Crear un nuevo proyecto | El usuario debe crear un proyecto con nombre, presupuesto inicial y categorías | Verificar que la interfaz de creación es intuitiva y clara |
| 2 | Registrar un gasto | El usuario debe registrar un gasto asignándolo a un proyecto, categoría, monto y descripción | Validar que el flujo de ingreso de datos es eficiente |
| 3 | Consultar al asistente IA | El usuario debe hacer una pregunta al chat financiero y obtener una respuesta contextualizada | Confirmar que el chatbot proporciona información útil y comprensible |
| 4 | Revisar alertas presupuestales | El usuario debe visualizar las alertas cuando un proyecto alcanza 80%+ de consumo | Verificar que las alertas son visibles y claras |
| 5 | Analizar proyectos | El usuario debe acceder al dashboard de un proyecto y revisar gastos, roles y recomendaciones | Validar que la visualización de datos es clara e informativa |

---

## 2. Hipótesis y Preguntas

### Verificaciones:
- ¿Las hipótesis están formuladas con base en el diseño o supuestos previos?
- ¿Las preguntas de investigación están alineadas con las tareas?
- ¿Los criterios de evaluación son medibles? (p. ej. tiempo, tasa de éxito, errores, satisfacción)

### Hipótesis Planificadas:

| # | Hipótesis | Preguntas de Investigación | Criterios de Evaluación |
|---|-----------|---------------------------|------------------------|
| H1 | Los usuarios pueden crear un proyecto sin ayuda | ¿Cuánto tiempo tarda un usuario en crear un proyecto? ¿Cometió errores? | Tiempo: < 2 min, Tasa de éxito: 100%, Errores: 0 |
| H2 | El registro de gastos es rápido e intuitivo | ¿Es clara la diferencia entre categorías? ¿Se completa sin errores? | Tiempo: < 1.5 min por gasto, Satisfacción: ≥ 4/5 |
| H3 | El asistente IA entiende y responde preguntas financieras | ¿Las respuestas son precisas y útiles? ¿El usuario comprende la respuesta? | Precisión: ≥ 90%, Comprensión: ≥ 4/5 |
| H4 | Las alertas presupuestales son visibles | ¿El usuario identifica inmediatamente las alertas? ¿Las entiende? | Detección: < 5 seg, Comprensión: 100% |
| H5 | El dashboard proporciona análisis útiles | ¿El usuario encuentra la información que busca? ¿Es visual y clara? | Encontrabilidad: ≥ 4/5, Claridad: ≥ 4/5 |

## 3. Escenarios de Prueba

1. **Escenario 1:** Usuario nuevo sin experiencia previa
2. **Escenario 2:** Usuario con experiencia en finanzas
3. **Escenario 3:** Usuario con bajo nivel de alfabetización digital

## 4. Cronograma Previsto

- **Planificación:** Semana actual (Semana de Apr 27)
- **Ejecución:** Sprint 3 (fecha a definir)
- **Análisis de resultados:** Post Sprint 3

---

##  Notas

- Estas pruebas son esenciales antes de hacer cambios mayores en el diseño o UX.
- Se pueden ejecutar en fases (primero 3 usuarios, después 5) para implementar ajustes iterativos.
- Los resultados servirán para mejorar la experiencia de usuario antes del lanzamiento final.
 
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