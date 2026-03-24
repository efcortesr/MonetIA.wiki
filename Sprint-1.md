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
MonetIA es una aplicación web diseñada para apoyar a equipos de desarrollo de software en la gestión financiera de sus proyectos. La plataforma permite planificar presupuestos desde el inicio del proyecto, registrar gastos en tiempo real y monitorear el estado financiero de forma clara y centralizada. A diferencia de herramientas tradicionales que solo almacenan información, MonetIA integra inteligencia artificial para analizar el comportamiento financiero del proyecto. A partir de datos como presupuesto, gastos registrados, categorías y roles del equipo, el sistema identifica patrones, detecta riesgos financieros y genera recomendaciones accionables que ayudan a optimizar el uso de los recursos. 

Dentro de sus principales funcionalidades se encuentran: 

* Creación y gestión de proyectos con presupuesto definido. 
* Registro de gastos asociados a cada proyecto. 
* Clasificación de gastos por categorías. 
* Visualización del estado financiero del proyecto. 
* Generación automática de recomendaciones inteligentes basadas en IA. 
* Vista global de recomendaciones y vista específica por proyecto. 

## Propuesta de Valor 
La propuesta de valor de MonetIA es bastante  clara, ayudar a los equipos de desarrollo a gestionar mejor sus finanzas mediante el uso de inteligencia artificial, convirtiendo datos complejos en recomendaciones simples y accionables para cuidar su presupuesto, y a diferencia de otras herramientas que solo muestran información (gráficos incomprensibles y desordenados), MonetIA analiza el estado financiero del proyecto y sugiere acciones concretas para optimizar el presupuesto y evitar problemas futuros. 

Algunos de los beneficios clave para el cliente son:

* Una mejor toma de decisiones gracias a recomendaciones claras. 
* La prevención de sobrecostos y desviaciones del presupuesto. 
* Optimización del uso de recursos financieros. 
* Ahorro de tiempo al automatizar el análisis de gastos. 
* Mayor visibilidad y control sobre el estado del proyecto. 

De esta forma, MonetIA no solo gestiona información, sino que aporta valor real al facilitar la toma de decisiones y mejorar la eficiencia financiera del proyecto. 

# Diseños de casos de Pruebas Funcionales

## Casos de Pruebas
## Ejecución de Pruebas y Reporte de Errores 
## Conexión HU-CP-Errores 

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




