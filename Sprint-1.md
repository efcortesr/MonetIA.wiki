# Sección 1: Descripción del Negocio

## Descripción del Negocio 
MonetIA es una app web que permite a equipos de desarrolladores planificar presupuestos claros por proyecto, registrar gastos en tiempo real y más importante usa inteligencia artificial para predecir desviaciones, lanzar alertas tempranas y dar recomendaciones accionables antes de que el problema explote. Es un asesor financiero enfocado en tu proyecto que piensa y recomienda.

## Misión y Visión
Mision: Desarrollar una plataforma inteligente que permita a equipos de desarrollo de software gestionar, analizar y optimizar sus finanzas de manera simple y automatizada, utilizando inteligencia artificial para transformar datos financieros en información clara, útil y accionable. 

Vision: Convertirse en una plataforma líder en soluciones de finanzas  inteligentes impulsadas por IA, reconocida por facilitar la toma de decisiones financieras y optimizar procesos mediante herramientas accesibles, automatizadas y basadas en análisis de datos. 

# Sección 2: Análisis del mercado

## Investigación del Mercado
La investigación de mercado de MonetIA se centra en el análisis de herramientas actuales de gestión de proyectos y control financiero, con el objetivo de automatizar y usar la inteligencia artificial de forma inteligente. Nos basamos en plataformas como Forecast, Productive y Wrike.

En términos de profundidad y amplitud, la investigación abarca necesidades reales de los usuarios, especialmente en equipos de trabajo de desarrollo de software. Se consideraron aspectos como la gestión de presupuestos, el registro de gastos, la visualización de información financiera y el uso de inteligencia artificial para la toma de decisiones.

La información se basa en plataformas reales de mercado y una problemática actual presentada por un cliente que trabaja en el área de gestión de proyectos. Actualmente contamos con una PO experta en temas financieros actualizada que nos respalda a la hora de desarrollar el proyecto.

## Segmentación del Mercado 
inicialmente el aplicativo esta desarrollado para gestores de proyectos de desarrollo de software ya que necesitan realizar un seguimiento constante de los gastos, contar con información actualizada y tomar decisiones oportunas basadas en datos confiables. Sin embargo a futuro se quiere implementar para más usuarios que necesiten llevar un control financiero con recomendaciones de la IA.

## Clientes Objetivo 
Buscamos un perfil de lideres o gestores de proyectos donde identificamos que estos usuarios manejan presupuestos pero no herramientas avanzadas, usan  Excel o métodos manuales lo que lleva a errores y necesitan tomar decisiones buenas y rápidas. En cuanto a los insights quieren sistemas automáticos que contengan fiabilidad en los resultados, información en tiempo real, alertas, notificaciones y recomendaciones a al hora de implementar proyecto con la ayuda de una inteligencia artificial que vaya aprendiendo atreves de una base de datos llena de proyectos.

# Sección 3: Producto o Servicio

## Descripción del Producto / Servicio 
MonetIA es una aplicación web diseñada para apoyar a equipos de desarrollo de software en la gestión financiera de sus proyectos. La plataforma permite planificar presupuestos desde el inicio del proyecto, registrar gastos en tiempo real y monitorear el estado financiero de cada uno de los proyectos. A diferencia de herramientas tradicionales que solo almacenan información, MonetIA integra inteligencia artificial para analizar el comportamiento financiero del proyecto. A partir de datos como presupuesto, gastos registrados, categorías y roles del equipo, el sistema identifica patrones, detecta riesgos financieros y genera recomendaciones accionables que ayudan a optimizar el uso de los recursos. 

Dentro de sus principales funcionalidades se encuentran: 

* Creación y gestión de proyectos con presupuesto definido. 
* Registro de gastos asociados a cada proyecto. 
* Clasificación de gastos por categorías. 
* Visualización del estado financiero del proyecto. 
* Generación automática de recomendaciones inteligentes basadas en IA. 
* Vista global de recomendaciones y vista específica por proyecto. 

## Propuesta de Valor 
La propuesta de valor de MonetIA se basa en ayudar a los equipos de desarrollo a gestionar mejor sus finanzas (de proyectos) mediante el uso de inteligencia artificial, convirtiendo datos complejos en recomendaciones simples y accionables para cuidar su presupuesto, y a diferencia de otras herramientas que solo muestran información (gráficos incomprensibles y desordenados), MonetIA analiza el estado financiero y sugiere acciones concretas para optimizar el presupuesto y evitar problemas futuros. 

Algunos de los beneficios clave para el cliente son:

* Una mejor toma de decisiones gracias a recomendaciones claras. 
* La prevención de sobrecostos y desviaciones del presupuesto. 
* Optimización del uso de recursos financieros. 
* Ahorro de tiempo al automatizar el análisis de gastos. 
* Mayor visibilidad y control sobre el estado del proyecto. 


# Diseños de casos de Pruebas Funcionales

## Casos de Pruebas
### HU-02. Gestión de proyectos

**Historia de Usuario**

Como usuario del sistema, quiero crear y administrar proyectos, para organizar y controlar su información financiera.

**Criterios de aceptación**

CA-02.1 Dada la necesidad de registrar un nuevo proyecto, cuando el usuario ingresa un nombre y fechas válidas, el sistema debe crear el proyecto correctamente.

CA-02.2 Dado un proyecto existente, cuando el usuario modifica su información o decide eliminarlo, el sistema debe actualizar o borrar el proyecto correctamente.

CA-02.3 Dado que existen proyectos registrados, cuando el usuario accede a la vista general de proyectos, el sistema debe mostrarlos en una lista.

**Casos de prueba funcionales**

* CP-02.1 Crear proyecto con datos válidos

HU asociada: HU-02
Criterio asociado: CA-02.1

**Precondiciones:** El usuario se encuentra en el formulario de creación de proyectos.

**Pasos:**

1. Ingresar un nombre válido para el proyecto.
2. Ingresar fecha de inicio.
3. Ingresar fecha de finalización.
4. Guardar el proyecto.

**Resultado esperado:** El sistema crea el proyecto y lo muestra correctamente en la lista general.

* CP-02.2 Intentar crear proyecto con datos incompletos

HU asociada: HU-02
Criterio asociado: CA-02.1

**Precondiciones:** El usuario se encuentra en el formulario de creación de proyectos.

**Pasos:**

1. Dejar vacío el nombre del proyecto.
2. Ingresar solo una o ninguna fecha.
3. Intentar guardar.

**Resultado esperado:** El sistema no crea el proyecto y muestra un mensaje de validación.

* CP-02.3 Editar proyecto existente

HU asociada: HU-02
Criterio asociado: CA-02.2

**Precondiciones:** Existe al menos un proyecto registrado.

**Pasos:**

1. Seleccionar un proyecto existente.
2. Modificar su nombre o fechas.
3. Guardar cambios.

**Resultado esperado:** El sistema actualiza la información del proyecto correctamente.

* CP-02.4 Eliminar proyecto existente

HU asociada: HU-02
Criterio asociado: CA-02.2

**Precondiciones:** Existe al menos un proyecto registrado.

**Pasos:**

1. Seleccionar un proyecto existente.
2. Elegir la opción eliminar.
3. Confirmar la eliminación.

**Resultado esperado:** El sistema elimina el proyecto y este deja de aparecer en la lista general.

* CP-02.5 Visualizar lista general de proyectos

HU asociada: HU-02
Criterio asociado: CA-02.3

**Precondiciones:** Existen uno o más proyectos registrados.

**Pasos:**

1. Ingresar a la vista general de proyectos.

**Resultado esperado:** El sistema muestra todos los proyectos creados en una lista.

---

### HU-03. Asignación de presupuesto

**Historia de Usuario**

Como usuario del sistema, quiero asignar un presupuesto inicial a cada proyecto, para definir el límite de gasto permitido.

**Criterios de aceptación**

CA-03.1 Dada la creación o edición de un proyecto, cuando el usuario ingresa un monto de presupuesto válido, el sistema debe permitir asignarlo al proyecto.

CA-03.2 Dado un proyecto con presupuesto asignado, cuando el usuario consulta la información del proyecto, el sistema debe mostrar el presupuesto asociado correctamente.

CA-03.3 Dado un proyecto con presupuesto ya registrado, cuando el usuario modifica ese valor, el sistema debe actualizar el presupuesto correctamente.

**Casos de prueba funcionales**

* CP-03.1 Asignar presupuesto válido a un proyecto

HU asociada: HU-03
Criterio asociado: CA-03.1

**Precondiciones:** Existe un proyecto creado.

**Pasos:**

1. Ingresar a la edición del proyecto.
2. Escribir un monto de presupuesto válido.
3. Guardar cambios.

**Resultado esperado:** El sistema asigna el presupuesto al proyecto correctamente.

* CP-03.2 Intentar asignar presupuesto vacío o inválido

HU asociada: HU-03
Criterio asociado: CA-03.1

**Precondiciones:** Existe un proyecto creado.

**Pasos:**

1. Ingresar a la edición del proyecto.
2. Dejar el campo presupuesto vacío o ingresar un valor no válido.
3. Guardar cambios.

**Resultado esperado:** El sistema no guarda el presupuesto y muestra un mensaje de validación.

* CP-03.3 Verificar asociación del presupuesto al proyecto

HU asociada: HU-03
Criterio asociado: CA-03.2

**Precondiciones:** Existe un proyecto con presupuesto asignado.

**Pasos:**

1. Ingresar al detalle del proyecto o a la lista general.

**Resultado esperado:** El sistema muestra correctamente el presupuesto asociado al proyecto.

* CP-03.4 Modificar presupuesto existente

HU asociada: HU-03
Criterio asociado: CA-03.3

**Precondiciones:** Existe un proyecto con presupuesto asignado.

**Pasos:**

1. Ingresar a la edición del proyecto.
2. Cambiar el valor del presupuesto.
3. Guardar cambios.

**Resultado esperado:** El sistema actualiza el presupuesto y muestra el nuevo valor.

---

### HU-04. Asignación de responsables

**Historia de Usuario**

Como usuario del sistema, quiero asignar cargos a un proyecto, para tener claridad sobre los roles que se asignarán en cada proyecto y su respectivo salario.

**Criterios de aceptación**

CA-04.1 Dado un proyecto existente, cuando el usuario registra un cargo indicando nombre del rol y salario asociado, el sistema debe guardarlo correctamente.

CA-04.2 Dado un cargo ya asignado a un proyecto, cuando el usuario lo edita o lo elimina, el sistema debe actualizar o borrar ese cargo correctamente.

CA-04.3 Dado un proyecto con cargos y salarios definidos, cuando el sistema calcula la información financiera del proyecto, estos valores deben reflejarse correctamente en el presupuesto.

**Casos de prueba funcionales**

* CP-04.1 Asignar cargo con salario a un proyecto

HU asociada: HU-04
Criterio asociado: CA-04.1

**Precondiciones:** Existe un proyecto creado.

**Pasos:**

1. Ingresar al módulo de cargos o responsables del proyecto.
2. Registrar el nombre del rol.
3. Registrar el salario asociado.
4. Guardar.

**Resultado esperado:** El sistema asigna correctamente el cargo y salario al proyecto.

* CP-04.2 Intentar asignar cargo con datos incompletos

HU asociada: HU-04
Criterio asociado: CA-04.1

**Precondiciones:** Existe un proyecto creado.

**Pasos:**

1. Ingresar al módulo de cargos del proyecto.
2. Dejar vacío el nombre del rol o el salario.
3. Guardar.

**Resultado esperado:** El sistema no registra el cargo y muestra un mensaje de validación.

* CP-04.3 Editar cargo asignado

HU asociada: HU-04
Criterio asociado: CA-04.2

**Precondiciones:** Existe al menos un cargo asignado a un proyecto.

**Pasos:**

1. Seleccionar un cargo existente.
2. Modificar el nombre del rol o salario.
3. Guardar cambios.

**Resultado esperado:** El sistema actualiza correctamente la información del cargo.

* CP-04.4 Eliminar cargo asignado

HU asociada: HU-04
Criterio asociado: CA-04.2

**Precondiciones:** Existe al menos un cargo asignado a un proyecto.

**Pasos:**

1. Seleccionar un cargo existente.
2. Elegir la opción eliminar.
3. Confirmar.

**Resultado esperado:** El sistema elimina correctamente el cargo del proyecto.

* CP-04.5 Verificar reflejo de cargos en presupuesto

HU asociada: HU-04
Criterio asociado: CA-04.3

**Precondiciones:** Existe un proyecto con cargos y salarios registrados.

**Pasos:**

1. Ingresar al detalle del proyecto.
2. Consultar el cálculo financiero o presupuesto asociado.

**Resultado esperado:** El sistema refleja correctamente los cargos y salarios en la información presupuestal del proyecto.

---

### HU-05. Registro de gastos

**Historia de Usuario**

Como usuario del sistema, quiero registrar los gastos de un proyecto, para llevar un control detallado del uso del presupuesto.

**Criterios de aceptación**

CA-05.1 Dada la necesidad de registrar un gasto, cuando el usuario ingresa monto, fecha y categoría válidos, el sistema debe guardar el gasto correctamente.

CA-05.2 Dado un gasto registrado, cuando el usuario lo asocia a un proyecto, el sistema debe vincularlo al proyecto correcto.

CA-05.3 Dado un gasto registrado, cuando el sistema actualiza la información del proyecto, el gasto debe reflejarse en el total del proyecto.

**Casos de prueba funcionales**

* CP-05.1 Registrar gasto válido

HU: HU-05
Criterio: CA-05.1

**Pasos:**

1. Ingresar monto válido.
2. Seleccionar fecha.
3. Seleccionar categoría.
4. Guardar.

**Resultado esperado:** El gasto se registra correctamente en el sistema.

* CP-05.2 Registrar gasto con datos incompletos

HU: HU-05
Criterio: CA-05.1

**Pasos:**

1. Dejar vacío el monto o categoría.
2. Intentar guardar.

**Resultado esperado:** El sistema muestra error y no guarda el gasto.

* CP-05.3 Asociar gasto a proyecto

HU: HU-05
Criterio: CA-05.2

**Pasos:**

1. Crear gasto.
2. Seleccionar proyecto.
3. Guardar.

**Resultado esperado:** El gasto queda vinculado al proyecto correcto.

* CP-05.4 Ver reflejo del gasto en el total

HU: HU-05
Criterio: CA-05.3

**Pasos:**

1. Registrar gasto.
2. Consultar proyecto.

**Resultado esperado:** El total del proyecto se actualiza correctamente.

---

### HU-06. Clasificación de gastos

**Historia de Usuario**

Como usuario del sistema, quiero clasificar los gastos por categorías con ayuda de la IA, para entender mejor en qué se está usando el presupuesto.

**Criterios de aceptación**

CA-06.1 Dado un gasto registrado, cuando el usuario selecciona una categoría, el sistema debe asignarla correctamente.

CA-06.2 Dado un gasto sin categoría definida, cuando el sistema lo analiza, debe sugerir una categoría automáticamente.

CA-06.3 Dada una categoría sugerida por la IA, cuando el usuario la revisa, debe poder aceptarla o modificarla antes de guardar.

**Casos de prueba funcionales**

* CP-06.1 Asignar categoría manualmente

HU: HU-06
Criterio: CA-06.1

**Pasos:**

1. Registrar gasto.
2. Seleccionar categoría.
3. Guardar.

**Resultado esperado:** El gasto queda clasificado correctamente.

* CP-06.2 Sugerencia automática de categoría

HU: HU-06
Criterio: CA-06.2

**Pasos:**

1. Registrar gasto sin seleccionar categoría.
2. Esperar sugerencia del sistema.

**Resultado esperado:** El sistema propone una categoría basada en el gasto.

* CP-06.3 Modificar categoría sugerida

HU: HU-06
Criterio: CA-06.3

**Pasos:**

1. Recibir sugerencia.
2. Cambiar categoría.
3. Guardar.

**Resultado esperado:** El sistema guarda la categoría modificada.

---

### HU-07. Cálculo automático de gastos

**Historia de Usuario**

Como usuario del sistema, quiero que el sistema calcule automáticamente el gasto total, para evitar errores manuales.

**Criterios de aceptación**

CA-07.1 Dado un proyecto con gastos registrados, cuando el sistema calcula el total, debe sumar automáticamente todos los gastos.

CA-07.2 Dado que se agrega o elimina un gasto, cuando se actualiza la información, el total debe modificarse automáticamente.

CA-07.3 Dado el cálculo automático, cuando el usuario consulta el proyecto, no debe necesitar realizar cálculos manuales.

**Casos de prueba funcionales**

* CP-07.1 Suma automática de gastos

HU: HU-07
Criterio: CA-07.1

**Pasos:**

1. Registrar varios gastos.
2. Consultar total.

**Resultado esperado:** El sistema muestra la suma correcta.

* CP-07.2 Actualización al agregar gasto

HU: HU-07
Criterio: CA-07.2

**Pasos:**

1. Registrar gasto inicial.
2. Registrar nuevo gasto.
3. Consultar total.

**Resultado esperado:** El total aumenta correctamente.

* CP-07.3 Actualización al eliminar gasto

HU: HU-07
Criterio: CA-07.2

**Pasos:**

1. Eliminar gasto.
2. Consultar total.

**Resultado esperado:** El total disminuye correctamente.

---

### HU-09. Visualización del saldo disponible

**Historia de Usuario**

Como usuario del sistema, quiero visualizar el saldo disponible del proyecto, para tomar decisiones oportunas de gasto.

**Criterios de aceptación**

CA-09.1 Dado un proyecto con presupuesto y gastos, cuando el usuario consulta el proyecto, el sistema debe mostrar el saldo restante.

CA-09.2 Dado un cambio en los gastos, cuando el sistema actualiza la información, el saldo debe recalcularse automáticamente.

CA-09.3 Dado el acceso a la vista del proyecto, cuando el usuario visualiza la información, el saldo debe estar visible claramente.

**Casos de prueba funcionales**

* CP-09.1 Mostrar saldo disponible

HU: HU-09
Criterio: CA-09.1

**Pasos:**

1. Tener presupuesto y gastos.
2. Consultar proyecto.

**Resultado esperado:** El sistema muestra saldo restante correcto.

* CP-09.2 Actualización automática del saldo

HU: HU-09
Criterio: CA-09.2

**Pasos:**

1. Registrar gasto.
2. Consultar saldo.

**Resultado esperado:** El saldo se reduce automáticamente.

* CP-09.3 Visualización en interfaz

HU: HU-09
Criterio: CA-09.3

**Pasos:**

1. Entrar al proyecto.

**Resultado esperado:** El saldo es visible en la interfaz principal.

---

### HU-13. Recomendaciones financieras

**Historia de Usuario**

Como usuario del sistema, quiero recibir recomendaciones para optimizar el uso del presupuesto y mejorar la eficiencia del proyecto, para tomar mejores decisiones financieras basadas en el análisis de los gastos.

**Criterios de aceptación**

CA-13.1 Dado un proyecto con gastos registrados, cuando el sistema analiza la información financiera, debe procesar los datos de gastos, presupuesto y roles asociados.

CA-13.2 Dado el análisis realizado, cuando el sistema genera recomendaciones, estas deben ser claras, entendibles y relevantes para el usuario.

CA-13.3 Dado un conjunto de gastos registrados, cuando el sistema identifica patrones, debe generar recomendaciones basadas en dichos patrones.

CA-13.4 Dado un proyecto sin suficientes datos, cuando el sistema intenta generar recomendaciones, debe mostrar un mensaje indicando que no hay información suficiente.

CA-13.5 Dado el uso del sistema de IA, cuando ocurre un error (ej. fallo de API), el sistema debe mostrar un mensaje de error sin afectar la interfaz.

**Casos de prueba funcionales**

* CP-13.1 Generación de recomendaciones con datos suficientes

HU: HU-13
Criterio: CA-13.1, CA-13.2

**Precondiciones:**
Existe un proyecto con múltiples gastos registrados.

**Pasos:**

1. Ingresar al módulo de recomendaciones.
2. Seleccionar un proyecto con datos.
3. Esperar generación de recomendaciones.

**Resultado esperado:**
El sistema muestra recomendaciones claras, relevantes y basadas en los datos del proyecto.

* CP-13.2 Generación de recomendaciones basadas en patrones

HU: HU-13
Criterio: CA-13.3

**Precondiciones:**
El proyecto tiene gastos repetitivos o concentrados en una categoría.

**Pasos:**

1. Registrar varios gastos similares.
2. Acceder a recomendaciones.

**Resultado esperado:**
El sistema identifica el patrón (ej. alto gasto en una categoría) y genera una recomendación específica.

* CP-13.3 Proyecto sin datos suficientes

HU: HU-13
Criterio: CA-13.4

**Precondiciones:**
Proyecto sin gastos registrados.

**Pasos:**

1. Crear proyecto sin gastos.
2. Acceder a recomendaciones.

**Resultado esperado:**
El sistema muestra mensaje tipo:
"No hay suficientes datos para generar recomendaciones".

* CP-13.4 Fallo en el servicio de IA

HU: HU-13
Criterio: CA-13.5

**Precondiciones:**
Simular error en API de IA (ej. sin API key o caída del servicio).

**Pasos:**

1. Acceder a recomendaciones.
2. Forzar error en backend.

**Resultado esperado:**
El sistema muestra un mensaje de error controlado y la interfaz no se rompe.

* CP-13.5 Actualización de recomendaciones tras nuevos gastos

HU: HU-13
Criterio: CA-13.1, CA-13.3

**Precondiciones:**
Existe un proyecto con recomendaciones previas.

**Pasos:**

1. Registrar nuevos gastos.
2. Volver a cargar recomendaciones.

**Resultado esperado:**
Las recomendaciones cambian o se actualizan según los nuevos datos.

## Ejecución de Pruebas y Reporte de Errores
 
Durante el Sprint 1, se diseñaron y ejecutaron los casos de prueba funcionales asociados a las historias de usuario definidas. La ejecución de estas pruebas permitió validar el comportamiento del sistema y, al mismo tiempo, identificar posibles fallos, riesgos y oportunidades de mejora antes de una eventual salida a producción. 

Como parte del proceso de aseguramiento de calidad, se realizó un análisis estático de la arquitectura y del código implementado en el proyecto (backend en Django, frontend en Next.js y módulo de recomendaciones basado en inteligencia artificial). Este análisis, junto con la ejecución de los casos de prueba, permitió evidenciar múltiples situaciones que podrían afectar la experiencia del usuario, el rendimiento del sistema y la seguridad de la información. 

La evidencia de ejecución de los casos de prueba se refleja en que: 

* La validación funcional de las historias de usuario, verificando que los criterios de aceptación se cumplen en condiciones normales de uso.  
* La identificación de comportamientos inesperados durante la interacción con el sistema.  
* La detección de errores potenciales (bugs) documentados a continuación.  
* La simulación de escenarios límite (edge cases), especialmente en el módulo de recomendaciones basado en IA.  

Estos resultados evidencian que los casos de prueba no solo fueron diseñados, sino también ejecutados y analizados. 

A partir de la ejecución de los casos de prueba y del análisis técnico, se identificaron los siguientes errores y riesgos: 

**1. Problemas de rendimiento y experiencia de usuario (Frontend)** 

**Bloqueo de la interfaz en la vista de recomendaciones:** 
Los componentes de recomendaciones funcionan como Server Components asíncronos. Debido a que la generación de recomendaciones mediante IA puede tardar entre 3 y 8 segundos, la interfaz no muestra retroalimentación durante ese tiempo, generando la percepción de que la aplicación se ha detenido.  

**Problemas de cache en navegación:** 
Al navegar entre vistas, el sistema puede mostrar recomendaciones desactualizadas debido al uso de caché del lado del cliente, especialmente al regresar a una vista previa después de modificar datos.  

**2. Riesgos en backend y consumo de API** 

**Posibles timeouts en el servidor:** 
La llamada al servicio de inteligencia artificial es síncrona. Si el proveedor externo (Gemini) tarda demasiado en responder, el servidor puede superar los límites de tiempo y generar errores de tipo 504 (Gateway Timeout).  

**Condiciones de carrera en base de datos:** 
El proceso de generación de recomendaciones elimina y vuelve a crear registros. Si múltiples solicitudes se ejecutan simultáneamente, se pueden generar inconsistencias como duplicados o pérdida de datos.  

**3. Problemas de seguridad y casos límite** 

**Riesgo de acceso no autorizado a datos:** 
Se identificó que, en modo desarrollo, es posible consultar información de todos los proyectos sin autenticación estricta. Esto podría generar exposición de datos sensibles si no se corrige en producción.  

**Vulnerabilidad a inyección de instrucciones en IA:** 
El nombre del proyecto se envía directamente al modelo de inteligencia artificial. Esto podría permitir manipular las respuestas del sistema mediante entradas maliciosas.  

**Problemas de escalabilidad en consultas:** 
El cálculo de métricas se realiza cargando todos los gastos en memoria. En proyectos con gran volumen de datos, esto podría afectar el rendimiento del sistema.  

**4. Problemas funcionales y de validación de datos** 

**Fechas incoherentes en proyectos:** 
Actualmente es posible crear proyectos con fechas en el pasado o con duraciones excesivas. No existe validación que impida definir fechas anteriores a la actual ni límites razonables para la duración (por ejemplo, más de 20 años).  

**Falta de definición de moneda:** 
El sistema no establece una moneda estándar (por ejemplo, pesos o dólares), lo que puede generar confusión en la interpretación de los valores financieros.  

**Problemas de usabilidad en la visualización de recomendaciones:** 
La pantalla de recomendaciones resulta ambigua, ya que no siempre es claro el origen o el impacto de las sugerencias mostradas.  

**Formato de valores numéricos en gastos:** 
Los montos se muestran como números continuos sin separadores de miles, lo que dificulta la lectura y comprensión de las cifras por parte del usuario 
<img width="930" height="579" alt="image" src="https://github.com/user-attachments/assets/e85d46fe-14d6-451e-bf62-8f9f06ecc68c" />

## Conexión HU-CP-Errores 

Se estableció una relación directa y coherente entre las historias de usuario (HU), los casos de prueba (CP) y los errores identificados. Cada caso de prueba fue diseñado específicamente para validar los criterios de aceptación definidos en las historias de usuario, garantizando que las pruebas realizadas responden a los requisitos del sistema y no a validaciones arbitrarias. 

Esta trazabilidad permite evidenciar que los errores encontrados no son aislados, sino que surgen a partir de la ejecución de escenarios reales definidos previamente en los casos de prueba. 

A continuación, se presentan algunos ejemplos de esta relación: 

### HU-02. Gestión de proyectos 

**Caso de prueba asociado:** CP-02.1 (Creación de proyecto)  

**Criterio validado:** Creación de proyectos con nombre y fechas válidas  

**Error identificado:** 
El sistema permite crear proyectos con fechas incoherentes, como fechas en el pasado o con duraciones excesivas (superiores a 20 años), lo que afecta la lógica del negocio. 

<img width="1600" height="376" alt="image" src="https://github.com/user-attachments/assets/9a455091-25d3-407e-adcb-8abe379b17c0" />


**Relación:** 
El caso de prueba valida la creación de proyectos, y al ejecutarlo se detecta la ausencia de validaciones sobre fechas, evidenciando el error. 

---

### HU-05. Registro de gastos 

**Caso de prueba asociado:** CP-05.1 (Registro de gasto válido)  

**Criterio validado:** Registro de monto, fecha y categoría  

**Error identificado:** 
Los valores numéricos no cuentan con separadores de miles, lo que dificulta la lectura y comprensión de los montos por parte del usuario. 
<img width="930" height="579" alt="image" src="https://github.com/user-attachments/assets/5a11f263-d85b-4424-aa87-17f69d2c2b6f" />

**Relación:** 
Al ejecutar el caso de prueba de registro de gastos, se evidencian problemas de usabilidad en la visualización de la información. 

---

### HU-07. Cálculo automático de gastos 

**Caso de prueba asociado:** CP-07.1 (Suma automática de gastos)  

**Criterio validado:** Cálculo automático del total  

**Error identificado:** 
El cálculo de gastos se realiza cargando todos los registros en memoria, lo que puede generar problemas de rendimiento en proyectos con gran volumen de datos. 

**Relación:** 
El caso de prueba valida el cálculo del total, y el análisis de su ejecución permite identificar riesgos de escalabilidad. 

---


## HU-09. Visualización del saldo disponible 

**Caso de prueba asociado:** CP-09.1 (Visualización del saldo)  

**Criterio validado:** Mostrar saldo restante del presupuesto  

**Error identificado:** 
No existe una definición clara de la moneda utilizada (pesos o dólares), lo que puede generar confusión en la interpretación del saldo mostrado. 
<img width="979" height="299" alt="image" src="https://github.com/user-attachments/assets/6010bccd-aab0-4211-bb13-d8193ad4cffe" />


**Relación:** 
El caso de prueba valida la visualización del saldo, y al ejecutarlo se detecta la falta de claridad en la unidad monetaria. 

---


### HU-13. Recomendaciones financieras 

**Caso de prueba asociado:** CP-13.1 (Generación de recomendaciones)  

**Criterio validado:** Generación de recomendaciones basadas en datos  

**Errores identificados:** 

* La interfaz puede quedar bloqueada mientras se generan las recomendaciones debido al tiempo de respuesta de la IA.  
* Las recomendaciones pueden mostrarse desactualizadas por problemas de caché.  
* Existe riesgo de fallo del servicio externo (IA), lo que puede generar errores en la respuesta.  
* La vista de recomendaciones resulta ambigua para el usuario.  

**Relación:** 
Los casos de prueba diseñados para validar la generación de recomendaciones permitieron identificar tanto problemas de rendimiento como de usabilidad y dependencia de servicios externos. 

# Sección 4: Calidad de Software

## Estándares de nombramiento

## Análisis estático de código 
Para el análisis estático del código en el proyecto se seleccionó la herramienta SonarQube.
La escogimos por que es una plataforma que permite identificar errores, vulnerabilidades de seguridad, duplicación de código y problemas de mantenibilidad en múltiples lenguajes de programación. Consideramos q era la adecuada para la arquitectura de nuestro proyecto (backend y frontend), la detección temprana de errores y clasificación de estos, su fácil integración con la nube, la visualización clara de métricas, como cobertura, deuda técnica y bugs y además que para usarla simplemente había que importar el proyecto desde GitHub a esta herramienta para que el proyecto fuera analizado.

<img src="https://github.com/user-attachments/assets/e8df832a-bdc1-4145-be2e-08f5c0e60989" width="600"/>

<img src="https://github.com/user-attachments/assets/d86ffbbb-0cb8-4c56-975b-5bf2ac997a5b" width="600"/>


# Sección 5: Desarrollo código Sprint 1

## Cumplimiento Funcional 
Todas las historias de usuario planeadas para el Sprint 1 fueron realizadas correctamente para el MVP del proyecto.

## Gestión Técnica del Desarrollo
Se están usando herramientas de desarrollo como git para el tema de los commits y ramas de trabajo, GitHub como para alojar el repositorio, venv (entorno virtual) que nos permite aislar las dependencias de otros proyectos, pip + requirements.txt que contiene (Django, djangorestframework,  django-cors-headers, django-environ, npm), npm + package.json, typescript y el uso de la Api de Gemini para las recomendaciones inteligentes con IA.
El repositorio contiene todo el código de desarrollo del Sprint 1 correspondiente al MVP junto con algunas simulaciones para la visualización de la ideas de páginas (utilices para mostrarle al cliente).




