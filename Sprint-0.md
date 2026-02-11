# Sección 1: Generalidades del proyecto

## Descripción del problema y su solución software
La mayoría de equipos y pymes pierden entre 20% y 50% de rentabilidad en proyectos porque detectan los sobrecostos demasiado tarde: dependen de Excel, no anticipan riesgos y toman decisiones cuando el daño ya está hecho.
MonetIA es la app web que cambia eso: permite planificar presupuestos claros por proyecto, registrar gastos en tiempo real y lo más importante usa inteligencia artificial para predecir desviaciones, lanzar alertas tempranas y dar recomendaciones accionables antes de que el problema explote.
No solo muestra números: piensa, advierte y recomienda.

No es otro dashboard de números. Es un asesor financiero proactivo dentro de tu proyecto.
Nuestro MVP estará enfocado en lo esencial: fácil onboarding, seguimiento real-time y predicciones básicas con alertas.

Hoy gestionas números
¿Cuándo vas a empezar a gestionar riesgos?
## Personas y roles del proyecto

| **Nombre** | **GitHub** | **Correo** | **Rol (Sprint 0)** | **Foto** |
|-----------|-----------|-----------|-------------------|---------|
| **Emmanuel Cortés** | @efcortesr | efcortesr@eafit.edu.co | Scrum Master / Developer | <img src="https://github.com/user-attachments/assets/928d1833-c8e0-4731-bc22-6864feff7ab2" width="120"/> |
| **Samuel Arango** | @samuArango01 | sarangoe3@eafit.edu.co | Developer | <img src="https://github.com/user-attachments/assets/a46e886b-0b34-45c7-8413-4d68b6b45f4d" width="120"/> |
| **Sara Hurtado** | @shurtadom3 | shurtadom3@eafit.edu.co | Developer | <img src="https://github.com/user-attachments/assets/b5953220-95db-474e-80f2-b274872e14db" width="120"/> |
| **Angela Goméz**|| amgomezr4@eafit.edu.co| Product Owner||


## Público objetivo y contexto
**1. Usuarios que interactúan con el sistema**

   *  Usuario principal (por ejemplo un gerente de proyectos.)
      **Descripción:** Es el usuario que utiliza el sistema para la gestión financiera de los proyectos que maneje.
      Encargado de Crear, administrar y registrar datos del proyecto en la aplicación, a su vez que recibe alertas, predicciones y recomendaciones de la IA.

**2. Sistemas de software que interactúan con el sistema**

  * LLM (Modelo de Lenguaje – IA)
    **Descripción:** Componente de inteligencia artificial encargado del análisis de datos y generación de recomendaciones, recibe datos y basado a su historia da recomendación para generar un presupuesto aproximado de los proyectos.

  * MonetIA 
    **Descripción:** Sistema central que gestiona la lógica del negocio relacionada con finanzas y proyectos.

  * Servicio de Autenticación 
   **Descripción:** Sistema encargado de la validación de identidad y control de acceso.

  * Servicio de Notificaciones
    **Descripción:** Sistema responsable de enviar alertas y notificaciones al usuario.

  * Sistema de Exportación 
   **Descripción:** Sistema encargado de la generación y exportación de reportes.

**3. Sistemas de hardware que interactúan con el sistema**

  * Dispositivo usado por el usuario
  * Servidores de la aplicación
  * Servidorres o infrastrucutra en nube


## Glosario del términos
* **Alerta Temprana**
 
    Notificación generada automáticamente por MonetIA cuando se detecta un riesgo potencial de sobrecosto o desviación presupuestal, permitiendo al equipo      tomar acciones preventivas antes de que el problema impacte la rentabilidad del proyecto.

* **Análisis Predictivo**

  Proceso mediante el cual MonetIA utiliza inteligencia artificial y datos históricos para anticipar posibles desviaciones en costos, plazos o presupuestos de un proyecto.

* **Asistente Inteligente**

    Componente del sistema basado en inteligencia artificial que analiza información financiera y operativa para apoyar la toma de decisiones mediante recomendaciones y alertas.

* **Desviación Presupuestal**

    Diferencia entre el presupuesto planificado de un proyecto y los gastos reales registrados durante su ejecución.

* **Equipo de Proyecto**

    Conjunto de personas responsables de la planificación, ejecución y control de un proyecto, quienes utilizan MonetIA para supervisar costos y rentabilidad.

* **Gasto**

    Registro financiero asociado a un proyecto que representa una salida de dinero, incluyendo información como monto, fecha, descripción y categoría.

* **Inteligencia Artificial (IA)**

    Conjunto de técnicas computacionales utilizadas por MonetIA para analizar datos financieros, identificar patrones de gasto, predecir riesgos y generar recomendaciones accionables.

* **Monitoreo en Tiempo Real**

    Capacidad del sistema MonetIA para registrar y analizar gastos conforme ocurren, permitiendo una visualización actualizada del estado financiero del proyecto.

* **Presupuesto de Proyecto**

    Monto de dinero planificado y asignado a un proyecto, definido por categorías o fases, que sirve como referencia para el control financiero.

* **Predicción de Sobrecostos**

    Estimación generada por MonetIA que anticipa la probabilidad de que un proyecto supere su presupuesto, basada en tendencias de gasto y datos históricos.

* **Proyecto**

    Unidad de trabajo gestionada dentro de MonetIA que agrupa presupuestos, gastos, análisis y recomendaciones con el objetivo de controlar la rentabilidad.

* **Pyme**

    Pequeña o mediana empresa que utiliza MonetIA para mejorar la gestión financiera de sus proyectos y reducir pérdidas por sobrecostos.

* **Recomendación Accionable**

    Sugerencia específica generada por MonetIA que indica acciones concretas para corregir o prevenir desviaciones financieras en un proyecto.

* **Registro de Gastos**

    Proceso mediante el cual los usuarios ingresan gastos asociados a un proyecto en MonetIA, de forma manual o automática.

* **Rentabilidad del Proyecto**

    Indicador financiero que mide la relación entre los ingresos y los costos de un proyecto, utilizado para evaluar su éxito económico.

* **Riesgo Financiero**

    Posibilidad de que un proyecto incurra en pérdidas económicas debido a una mala planificación, sobrecostos o decisiones tardías.

* **Software de Gestión de Proyectos**

    Sistema informático, como MonetIA, diseñado para apoyar la planificación, seguimiento y control financiero de proyectos.

* **Sobrecosto**

    Exceso en los gastos reales de un proyecto respecto al presupuesto planificado, que impacta negativamente su rentabilidad.

* **Visualización Financiera**

    Representación gráfica del estado financiero de un proyecto mediante gráficos, indicadores y reportes que facilitan la comprensión y toma de decisiones.



# Sección 2. Determinación de necesidades

## Requisitos funcionales
| Código | Requerimiento |
|------|---------------|
| RF1 | El sistema debe permitir el registro e inicio de sesión de usuarios. |
| RF2 | El sistema debe permitir la creación y gestión de proyectos. |
| RF3 | El sistema debe permitir asignar un presupuesto inicial a cada proyecto. |
| RF4 | El sistema debe permitir definir responsables para cada proyecto. |
| RF5 | El sistema debe permitir el registro de gastos asociados a un proyecto. |
| RF6 | El sistema debe permitir clasificar los gastos por categorías. |
| RF7 | El sistema debe calcular automáticamente el gasto total del proyecto. |
| RF8 | El sistema debe comparar el presupuesto asignado con el gasto real. |
| RF9 | El sistema debe mostrar el saldo disponible del proyecto. |
| RF10 | El sistema debe generar alertas ante posibles sobrecostos. |
| RF11 | El sistema debe analizar el historial de gastos del proyecto mediante inteligencia artificial. |
| RF12 | El sistema debe predecir desviaciones presupuestarias futuras. |
| RF13 | El sistema debe generar recomendaciones para optimizar el uso del presupuesto. |
| RF14 | El sistema debe permitir consultas financieras mediante un asistente conversacional. |
| RF15 | El sistema debe permitir exportar reportes financieros y presupuestarios en formatos como PDF o Excel. |
| RF16 | El sistema debe mostrar la información financiera mediante dashboards interactivos, gráficos y tablas claras. |
| RF17 | El sistema debe permitir visualizar indicadores como desviación presupuestaria, porcentaje de ejecución y consumo del presupuesto. |

## Análisis de la competencia
1. **Forecast.app**

 * **Empresa que la ofrece:** Forecast (desarrollada por la compañía Forecast, con sede en Dinamarca).

 * **Costo:** Planes de suscripción a partir de $6.25 por usuario al mes (con precios personalizados según el tamaño de la empresa; requiere un mínimo de usuarios y cotización para planes enterprise).

 * **Factor diferenciador:** MonetIA se enfoca exclusivamente en la gestión presupuestaria proactiva con IA que genera recomendaciones accionables en lenguaje natural y escenarios "what-if" personalizados, mientras que Forecast integra más ampliamente con la planificación de recursos humanos, lo que puede hacerla menos especializada en predicciones financieras puras para equipos pequeños.

2. **Productive.io**

 * **Empresa que la ofrece:** Productive (desarrollada por la compañía Productive, con sede en Croacia).

 * **Costo:** Planes desde $9 por usuario al mes (facturado anualmente para el plan Essential; sube a $24 para Professional y $32 para Ultimate, con descuentos por volumen en empresas de 50+ usuarios).

 * **Factor diferenciador:** MonetIA se destaca por su IA dedicada a alertas en tiempo real y recomendaciones predictivas basadas en datos históricos del proyecto, con énfasis en simplicidad para pymes, a diferencia de Productive que combina budgeting con módulos de ventas y HR, lo que puede sobrecargar la interfaz para usuarios enfocados solo en finanzas.

3. **Wrike**

 * **Empresa que la ofrece:** Wrike (desarrollada por la compañía Wrike, ahora parte de Citrix Systems).
 * **Costo:** Planes desde $10 por usuario al mes para el plan Team (facturado anualmente; $25 para Business, con mínimo de 5 usuarios en algunos planes).
 * **Factor diferenciador:** MonetIA se diferencia al priorizar la IA para análisis financiero profundo y recomendaciones explicables específicas de presupuestos, transformando la herramienta en un asesor proactivo, mientras que Wrike es una plataforma general de gestión de proyectos con AI añadida para riesgos, lo que la hace menos enfocada en la anticipación de problemas puramente presupuestarios.

# Sección 3. User story mapping y backlog del proudcto

## Story mapping
<img src="https://github.com/user-attachments/assets/1a936c11-35da-4d54-9e1a-8339202f20c2" width="800" />


## Backlog 
[Ir al Backlog del proyecto](https://github.com/users/efcortesr/projects/4/views/1)


## Sprint planning
Estas son las historias de usuario planteadas para el sprint 1.

## 🧩 Historias de Usuario – BudgetMind (con Criterios de Aceptación)

| Código | Nombre | Historia de Usuario | Criterios de Aceptación |
|------|--------|---------------------|------------------------|
| HU2 | Gestión de proyectos | Como usuario del sistema, quiero crear y administrar proyectos, para organizar y controlar su información financiera. | 1. El sistema permite crear un proyecto con nombre y fechas. <br> 2. El sistema permite editar y eliminar proyectos existentes. <br> 3. Los proyectos creados se visualizan en una lista general. |
| HU3 | Asignación de presupuesto | Como usuario del sistema, quiero asignar un presupuesto inicial a cada proyecto, para definir el límite de gasto permitido. | 1. El sistema permite ingresar un monto de presupuesto por proyecto. <br> 2. El presupuesto queda asociado correctamente al proyecto. <br> 3. El presupuesto puede ser modificado por el usuario. |
| HU4 | Asignación de responsables | Como usuario del sistema, quiero asignar cargos para tener claridad sobre que roles se asignarán a en cada proyecto. (TI, QA, desarrolladores, arquitectos,ect) y su respectivo salario. | 1. El sistema permite definir y asignar cargos a un proyecto, indicando el nombre del rol y su salario asociado. <br> 2. El sistema permite editar o eliminar cargos y salarios asignados al proyecto. <br> 3. Los cargos y salarios definidos se reflejan correctamente en el cálculo del presupuesto del proyecto.|
| HU5 | Registro de gastos | Como usuario del sistema, quiero registrar los gastos de un proyecto, para llevar un control detallado del uso del presupuesto. | 1. El sistema permite registrar monto, fecha y categoría del gasto. <br> 2. El gasto queda asociado al proyecto correcto. <br> 3. El gasto registrado se refleja en el total del proyecto. |
| HU7 | Cálculo automático de gastos | Como usuario del sistema, quiero que el sistema calcule automáticamente el gasto total, para evitar errores manuales. | 1. El sistema suma automáticamente todos los gastos del proyecto. <br> 2. El total se actualiza al agregar o eliminar un gasto. <br> 3. El usuario no necesita realizar cálculos manuales. |
| HU9 | Visualización del saldo disponible | Como usuario del sistema, quiero visualizar el saldo disponible del proyecto, para tomar decisiones oportunas de gasto. | 1. El sistema muestra el saldo restante del presupuesto. <br> 2. El saldo se actualiza automáticamente con cada gasto. <br> 3. El saldo es visible en la vista principal del proyecto. |
| HU13 | Recomendaciones financieras | Como usuario del sistema, quiero recibir recomendaciones para optimizar el uso del presupuesto, para mejorar la eficiencia del proyecto. | 1. El sistema analiza los gastos registrados del proyecto. <br> 2. El sistema muestra recomendaciones claras y entendibles. <br> 3. Las recomendaciones se basan en patrones de gasto. |
| HU18 | Facilidad de uso | Como usuario no experto, quiero que el sistema sea intuitivo y fácil de usar, para poder manejarlo sin capacitación avanzada. | 1. La interfaz es clara y comprensible. <br> 2. Las funciones principales son fáciles de identificar. <br> 3. El usuario puede usar el sistema sin ayuda externa. |


# Sección 4. Diseño de la Arquitectura

## Alcance
El alcance del MVP (Minimum Viable Product) de MonetIA se centra en ofrecer únicamente las funcionalidades esenciales que permitan validar la propuesta de valor del sistema. Este MVP busca mejorar la gestión presupuestaria de proyectos, pasando de un enfoque reactivo a uno proactivo mediante el uso de inteligencia artificial básica. La solución está dirigida a equipos pequeños, como pymes, agencias y startups, y les permite anticipar y reducir riesgos financieros de forma sencilla, sin agregar complejidad innecesaria.

## Dimensiones del sistema y requisitos no funcionales

| Código | Categoría | Requerimiento |
|------|----------|---------------|
| RNF15 | Usabilidad | El sistema debe ser intuitivo y fácil de usar para usuarios no expertos. |
| RNF16 | Rendimiento | El sistema debe procesar la información financiera en tiempos aceptables. |
| RNF17 | Seguridad | El sistema debe garantizar la confidencialidad y protección de los datos financieros de los proyectos. |
| RNF18 | Escalabilidad | El sistema debe soportar el crecimiento en número de usuarios y proyectos. |
| RNF19 | Mantenibilidad | El sistema debe permitir la incorporación de mejoras futuras. |


## Modelado del dominio
<img width="609" height="720" alt="MonetIA Presupuesto Flow-2026-02-11-020531" src="https://github.com/user-attachments/assets/cae3b2a8-7bb4-49b1-8df7-71356a47d757" />



## Descripción de los componentes
📊 ARQUITECTURA GENERAL

┌─────────────────────────────────────┐
│   FRONTEND (React + TypeScript)     │
└─────────────────────────────────────┘
              ↓ ↑ REST API
┌─────────────────────────────────────┐
│   BACKEND (NestJS + TypeScript)     │
└─────────────────────────────────────┘
              ↓ ↑
┌─────────────────────────────────────┐
│  BASE DE DATOS (PostgreSQL + Redis) │
└─────────────────────────────────────┘
              ↓ ↑
┌─────────────────────────────────────┐
│   SERVICIOS EXTERNOS (IA, Storage)  │
└─────────────────────────────────────┘

Descripción de los componentes
Componentes del Sistema MonetIA
El sistema MonetIA está compuesto por módulos especializados que interactúan entre sí para proporcionar una solución completa de gestión presupuestaria con inteligencia artificial. A continuación se describen los componentes principales:
1. Módulo de Autenticación

Función: Gestionar el acceso seguro al sistema
Responsabilidades: Registro de usuarios, inicio de sesión, recuperación de contraseña, gestión de sesiones
Tecnología: JWT (JSON Web Tokens), bcrypt para encriptación de contraseñas
Interfaces: Formularios de login/registro, perfil de usuario

2. Módulo de Gestión de Proyectos

Función: Administrar el ciclo de vida de los proyectos
Responsabilidades: Creación de proyectos, asignación de presupuestos, definición de responsables, edición y eliminación
Tecnología: React para frontend, NestJS + Prisma para backend
Interfaces: Listado de proyectos, formulario de creación/edición, vista detallada

3. Módulo de Registro de Gastos

Función: Controlar los gastos asociados a cada proyecto
Responsabilidades: Registro de gastos con monto, fecha, categoría y descripción; carga de comprobantes; aprobación/rechazo de gastos
Tecnología: Multer para subida de archivos, Supabase Storage para almacenamiento
Interfaces: Formulario de registro, lista de gastos, visualización de comprobantes

4. Módulo de Categorización

Función: Clasificar los gastos en categorías predefinidas
Responsabilidades: Gestión de categorías (Personal, Materiales, Equipamiento, Servicios, etc.)
Tecnología: Base de datos PostgreSQL con catálogo de categorías
Interfaces: Selector de categorías en formularios, gestión de categorías

5. Módulo de Cálculos Financieros

Función: Realizar cálculos automáticos sobre presupuestos y gastos
Responsabilidades: Cálculo de gasto total, comparación presupuesto vs. real, cálculo de saldo disponible, porcentaje de ejecución
Tecnología: Lógica de negocio en servicios backend (NestJS), caché en Redis
Fórmulas clave:

  Gasto Total = SUM(expenses.amount WHERE status = 'approved')
  Saldo Disponible = budget - Gasto Total
  % Ejecución = (Gasto Total / budget) * 100
6. Módulo de Alertas Tempranas

Función: Detectar y notificar sobrecostos potenciales
Responsabilidades: Evaluación de umbrales presupuestarios, generación de alertas, envío de notificaciones por email
Tecnología: @nestjs/schedule para tareas programadas, Resend para emails
Lógica de umbrales:

  80-90% ejecución → Alerta WARNING (amarilla)
  90-100% ejecución → Alerta CRITICAL (naranja)
  >100% ejecución → Alerta URGENT (roja)
7. Módulo de Inteligencia Artificial

Función: Proporcionar análisis predictivo y recomendaciones
Responsabilidades:

Análisis de historial de gastos
Predicción de desviaciones presupuestarias
Generación de recomendaciones accionables
Asistente conversacional para consultas


Tecnología: OpenAI API (GPT-4o), WebSockets para chat en tiempo real
Características:

Predicción de probabilidad de sobrecosto (0-100%)
Estimación de fecha de agotamiento de presupuesto
Recomendaciones priorizadas por impacto
Chat interactivo para consultas financieras



8. Módulo de Reportes y Exportación

Función: Generar reportes financieros en múltiples formatos
Responsabilidades: Generación de reportes PDF y Excel, agregación de datos, aplicación de plantillas
Tecnología: Puppeteer para PDF, ExcelJS para hojas de cálculo, Bull Queue para procesamiento asíncrono
Tipos de reportes:

Resumen ejecutivo
Detalle de gastos
Análisis presupuestario
Reporte de predicciones



9. Módulo de Dashboards Interactivos

Función: Visualizar información financiera de forma gráfica
Responsabilidades: Mostrar KPIs, gráficos de tendencias, comparativas, indicadores de desviación
Tecnología: Recharts para gráficos, Tailwind CSS para diseño responsivo
Visualizaciones:

Gráficos de línea (tendencias de gasto)
Gráficos circulares (distribución por categoría)
Tarjetas KPI (métricas clave)
Indicadores de progreso presupuestario



10. Módulo de Notificaciones

Función: Comunicar eventos importantes a los usuarios
Responsabilidades: Notificaciones en app, emails transaccionales, notificaciones push (futuro)
Tecnología: Resend para emails, Firebase FCM para push
Eventos notificables:

Alertas de sobrecosto
Aprobación/rechazo de gastos
Actualizaciones de proyecto
Mensajes del sistema
## Diagrama de componentes del sistema
<img src="https://github.com/user-attachments/assets/3906bbbc-9ce2-4d0b-83d5-52ecd910b132"
     alt="Diagrama Componentes"
     width="1000">



# Sección 5. Diseño del interfaces

## Prototipo
Mock-ups realizado con la ayuda de la inteligencia artificial (Stitch).
Se realizó su diseño interactivo en lovable.

[Link de diseño interactivo] (https://id-preview--9bcbc45d-a9b2-4fdc-8baf-4cec9aca0395.lovable.app/?__lovable_token=eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoicTNtMGQ1OFBUOVdZZFphcWtYN3JLeW5IRnFsMiIsInByb2plY3RfaWQiOiI5YmNiYzQ1ZC1hOWIyLTRmZGMtOGJhZi00Y2VjOWFjYTAzOTUiLCJhY2Nlc3NfdHlwZSI6InByb2plY3QiLCJpc3MiOiJsb3ZhYmxlLWFwaSIsInN1YiI6IjliY2JjNDVkLWE5YjItNGZkYy04YmFmLTRjZWM5YWNhMDM5NSIsImF1ZCI6WyJsb3ZhYmxlLWFwcCJdLCJleHAiOjE3NzE0MTY3NDEsIm5iZiI6MTc3MDgxMTk0MSwiaWF0IjoxNzcwODExOTQxfQ.HzIe_kdBbQcWuuIpvXr7f-4v67nfLwMAGZ6e_zmj5ZfJMIJ56W0rQUXUbwq7Tres0UX3IDapsMT01L_Q0efREhIkFQlmPxO9cN1Piz10niYakCOv9X3VgH6klc1AtIQkx9EKCE8L0QIu8rwBQ2GzvI1xisqCv68-v6v-v5zJDTfpP6A0elhqkt11xmqQ2xpI9AkfOEBKQSBr2dLg9AFyObYN15EVxLsPyN9gqkN4wrGRGdvzLR5O1vuEQbM3TF9gsLU1cob8XPP4kjhYQGXZlTmuJzpa40qItdwqgB8NmltFBvJQyGtIX_KlX1uPAERUOhIzSIwrjsvZYlHqaa9Md9zw7q24CSkI5t-FwApHRqpCKAf0v4p-XUvxBTri5CfZx2ChQL3qHLkeTA4LvzrlJyLaiyfa3NhyWv82dMiWZeYAZmKKbWpF5K708V1UMtOTQd0U_IEc3akUPJy9q6ZA915mqMdD85aBeY7vxQRVdMS4oNFjV6nIQ_X-0lPhdOR3ku-hYXP16Q6WscMvIthgeBmT3_R0rtEdAU7xE4OwzM1iACkqIqhcV3-z5dHrV_Vz5Vnz5xAwvkXjEkaGK4UfVXte5W4APyk6cLzXk_esSNPIKNlmHuF9bTXd9SOZKX4uf3v1Zb0nh5IKAqtEFcaJofjP8FAW3kyHG8JFqumdhiY)

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/d99f73c7-580a-4274-a199-592949e8cd5e" />

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/ea743cdd-9748-4155-8b24-c98bf7888708" />

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/0c99ab7f-3ad8-48de-8cb4-1d98e8779d2f" />

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/8608a1b2-67da-48d2-a698-5f11178503d7" />

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/81e4e4b8-559e-4785-b001-ef557fd0304d" />


## Prueba de prototipo



[Volver a Home](https://github.com/efcortesr/MonetIA/wiki)



