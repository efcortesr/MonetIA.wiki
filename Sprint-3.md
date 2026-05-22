# Versión final caso de negocio
## Análisis

El análisis sí demuestra que el proyecto **MonetIA** es viable técnica y operativamente según la información presentada. La aplicación cuenta con una arquitectura funcional dividida en dos componentes principales: un **backend en Django REST Framework** y un **frontend en Next.js**. Esta separación permite organizar mejor las responsabilidades del sistema, mantener el código de forma modular y desplegar cada componente de manera independiente.

Desde el punto de vista técnico, el backend expone servicios para la gestión de proyectos, roles, gastos, categorías, alertas, predicciones, recomendaciones, autenticación y chat. Esto demuestra que la lógica principal del sistema ya está implementada y que el MVP no se limita únicamente a una interfaz visual, sino que cuenta con una API funcional para soportar las operaciones principales.

Desde el punto de vista operativo, MonetIA responde a una necesidad clara: apoyar la gestión financiera de proyectos mediante el registro de presupuestos, gastos y roles, el análisis del estado financiero, la generación de alertas automáticas y el uso de inteligencia artificial para recomendaciones. La aplicación permite que los usuarios comprendan mejor el estado económico de sus proyectos, anticipen riesgos y tomen decisiones con base en datos.

Además, el sistema incluye funcionalidades de valor para el usuario final, como el análisis financiero por proyecto, predicciones de riesgo, alertas presupuestales, recomendaciones apoyadas por Gemini y exportación de reportes en PDF y Excel. Estas características fortalecen la viabilidad del MVP, ya que demuestran que el sistema puede ser usado en un contexto real de seguimiento financiero y no solo como una prueba técnica.

Sin embargo, para un entorno productivo completo se deben considerar algunos ajustes técnicos, como utilizar PostgreSQL en lugar de SQLite, configurar correctamente las variables de entorno, definir `ALLOWED_HOSTS`, configurar CORS, manejar archivos estáticos con `STATIC_ROOT` y proteger las claves sensibles como `DJANGO_SECRET_KEY` y `GEMINI_API_KEY`. Con estos ajustes, el proyecto puede operar de forma más segura, estable y escalable.

## Conclusión
La conclusión del Caso de Negocio es coherente con el análisis de viabilidad y costo-beneficio del proyecto, ya que MonetIA resuelve un problema real relacionado con la planeación, control y seguimiento financiero de proyectos. El sistema permite centralizar información presupuestal, registrar gastos, visualizar indicadores, generar reportes y recibir apoyo de inteligencia artificial para interpretar riesgos y recomendaciones.

El beneficio principal de la aplicación está en reducir el trabajo manual, mejorar la visibilidad del estado financiero de los proyectos y apoyar la toma de decisiones con información más clara y organizada. Esto genera valor para usuarios que necesitan controlar presupuestos, identificar desviaciones y anticiparse a posibles sobrecostos.

En términos de costos, el proyecto es viable porque puede desplegarse inicialmente en servicios de bajo costo o con planes gratuitos, como Vercel para el frontend, Render para el backend y una base de datos PostgreSQL administrada. Esta estrategia permite tener una versión funcional y accesible desde internet sin requerir una infraestructura compleja desde el inicio.

Por lo tanto, MonetIA es viable como MVP académico y también tiene potencial de crecimiento hacia una solución más robusta. El costo inicial de despliegue y mantenimiento es bajo en comparación con los beneficios que ofrece: automatización de análisis financiero, reportes, alertas, predicciones y recomendaciones inteligentes.

# Ejecución de pruebas de usabilidad

## Protocolo 

### **1. ¿Se aplicaron todas las tareas definidas en el protocolo tal como estaban planteadas?**

Sí. Durante las sesiones de evaluación se aplicaron las seis tareas definidas en el protocolo y se agrego una adicional dada a la HU implementada en este sprint relacionada al login de usuario con posibilidad de iniciar sesión con Google. Los participantes (en este caso se uso a una gerente de proyectos, un personaje externo a proyectos pero con conocimiento en área y una persona completamente inexperta del  tema ) realizaron actividades relacionadas con:

* Creación de proyectos.
* Registro de gastos.
* Consulta del estado presupuestario.
* Generación de recomendaciones mediante IA.
* Interpretación de predicciones de riesgo en AI Insights.
* Uso del asistente financiero por chat.
* Registro e Inicio de sesión

Cada tarea se ejecutó siguiendo el flujo esperado definido previamente, permitiendo medir tiempos, errores, comprensión y satisfacción de los usuarios.

---

### **2. ¿Se reclutaron y utilizaron participantes que representen al público objetivo definido?**

Sí. Se trabajó con un grupo de 3 persones que representaban perfiles similares a los usuarios objetivo del sistema:

* Personas con experiencia en gestión administrativa y presupuestaria de proyectos (una gerente de proyectos).
* Usuarios sin conocimientos técnicos avanzados pero con conocimiento en el área de desarrollo web (Arquitecto).
* Participantes con poca experiencia en plataformas de gestión de proyectos, con el fin de validar la facilidad de aprendizaje y uso del sistema.(Estudiante de ingeniería de mecatrónica sin conocimiento en presupuestos de proyectos especializados en desarrollo web)

Esto permitió evaluar tanto perfiles acostumbrados al análisis financiero como usuarios más operativos o inexpertos en el tema.

---

### **3. ¿Se formularon correctamente las preguntas de seguimiento o entrevista posterior según el protocolo?**

Sí. Al finalizar cada tarea se realizaron preguntas de seguimiento enfocadas en:

* Claridad de la navegación.
* Comprensión de los indicadores financieros.
* Facilidad de uso de formularios.
* Utilidad y confianza en las recomendaciones generadas por IA.
* Claridad visual de alertas, gráficos y KPIs (ayudan a que el usuario entienda la situación económica del proyecto sin tener que revisar todos los datos manualmente.).
* Nivel general de satisfacción con la experiencia.

Las preguntas permitieron recopilar información acerca de la experiencia del usuario para así nosotros poder mejor la aplicación para la entrega final de este MVP.


---

## Resultados
### **1. ¿Se recopilaron los datos esperados (tiempos, errores, satisfacción, observaciones)?**

Sí. Durante las pruebas se hicieron los análisis de los siguientes valores:

* Tiempo de completitud de cada tarea (el aplicativo como tal se demora un poco en compilar una vez se apaga pero no supera los 5 segundos).
* Número de errores y retrocesos, donde tuvimos q realizar bastantes cambios sobre todo en el registro de gastos (por ejemplo antes no teníamos limitada que la fecha de los gastos debe estar entre el rango de inicio y fin del proyecto).
* Número de intentos requeridos:  como tal el usuario no necesito muchos intentos para interpretar el uso de la aplicación solo en el tema de cerrar sesión pues el botón estaba oculto en el sidebar de la aplicación.
* Tasa de éxito por tarea. Esta tasa fue de un aproximado del 80% pues un usuario inexperto no sabe leer muy bien ni entender la utilidad de las graficas, sin embargo, le fue posible ejecutar tareas como registro de gastos, roles, creación de proyectos,ect.
* Nivel de satisfacción por tarea (escala de 1 a 5): La mayoría de usuarios reportó un nivel de satisfacción alto (4/5) durante las tareas de creación de proyectos y consulta de KPIs, mientras que las funcionalidades de IA obtuvieron puntuaciones ligeramente menores debido a dificultades iniciales de descubrimiento y comprensión.
* Comentarios espontáneos de los usuarios. Se mejoraron sobre todo temas visuales de la plataforma para mejorar su estética y dado a algunos errores q se dieron en las pruebas obvio se tuvo q realizar modificaciones para un segunda prueba por los usuarios.
* Tuvimos algunas dificultades relacionadas con la exportación de datos pues en un inicio no se entendió porque el usuario no pudo exportar los datos, sin embargo se logro corregir el error.
* Opiniones sobre claridad visual y lenguaje utilizado. Se relazaron cambios como un menú desplegable o tipo hamburguesa, también se agrego un saludo cuando inicia sesión entre otros cambios como de colores o de q el sistema fuera responsivo tanto para móvil como desktop.
* La AI les pareció una herramienta muy útil a la hora de generar las alertas, cálculos y dar datos de la base de datos según el perfil de usuario al q este logeado.

Las observaciones fueron registradas durante las sesiones y solucionadas en el transcurso del Sprint.

---

### **2. ¿Se hizo un correcto análisis de los resultados y se plantearon conclusiones congruentes?**

Sí. El análisis permitió identificar patrones consistentes entre los usuarios y validar varias de las hipótesis planteadas inicialmente.

* El formulario de creación de proyectos fue comprendido fácilmente gracias al formato automático del presupuesto en COP, validando parcialmente la hipótesis H1.
* La sección de predicciones fue interpretada correctamente por usuarios con experiencia financiera, mientras que usuarios más inexpertos mostraron confusión con la gráfica de escenarios, validando H3.
* El botón flotante del chat fue descubierto por todos los participantes; sin embargo, lo asociaron inicialmente con soporte técnico y no con consultas financieras del proyecto, confirmando H4.
* Las alertas de color fueron identificadas rápidamente.
* Los KPIs financieros fueron comprendidos después de una breve lectura de etiquetas y subtítulos, apoyando H6.


---



# Manual de Usuario
## Guía
¿El manual explica de forma clara, paso a paso, cómo utilizar
las funciones principales de la aplicación, con un lenguaje
accesible para el público objetivo?
● ¿Incluye capturas de pantalla, ejemplos visuales o diagramas
que facilitan la comprensión del uso de la app?

# Despliegue de aplicación 
## Despliegue
Sí. La aplicación está preparada para desplegarse en una nube pública separando sus componentes principales: el **frontend Next.js** en Vercel y el **backend Django** en Render. Esta separación facilita el mantenimiento del sistema, porque cada componente puede desplegarse, actualizarse y corregirse de forma independiente.

El backend se despliega como un servicio web en Render, donde se configuran las dependencias de Python, las migraciones de Django, los archivos estáticos y las variables de entorno necesarias. El frontend se despliega en Vercel, aprovechando su integración con proyectos Next.js y despliegues automáticos desde GitHub.

El proceso de despliegue automático es mantenible y escalable porque cada cambio subido al repositorio puede activar un nuevo despliegue sin necesidad de hacer el proceso manualmente. Además, al tener backend, frontend y base de datos separados, cada parte puede escalarse de acuerdo con sus necesidades. Por ejemplo, si aumenta el uso de la interfaz, se puede escalar el frontend; si aumentan las consultas, se puede fortalecer el backend o la base de datos.

Para que el proceso sea seguro y resiliente, las credenciales y configuraciones sensibles no deben estar escritas directamente en el código. Deben manejarse mediante variables de entorno, como:

```env
DJANGO_SECRET_KEY=clave_segura
DJANGO_DEBUG=False
DJANGO_ALLOWED_HOSTS=dominio_del_backend
DJANGO_CORS_ALLOWED_ORIGINS=url_del_frontend
DJANGO_CSRF_TRUSTED_ORIGINS=url_del_frontend
GEMINI_API_KEY=clave_de_gemini
NEXT_PUBLIC_API_URL=url_del_backend/api/v1
```

También se recomienda usar PostgreSQL en producción, configurar correctamente `STATIC_ROOT` para los archivos estáticos y validar el funcionamiento del backend mediante el endpoint de salud `/api/health/`.
## Accesibilidad 
Sí. La aplicación puede ser accesible desde internet mediante las URLs públicas generadas por las plataformas de despliegue. El frontend queda disponible para los usuarios desde una URL pública de Vercel, mientras que el backend queda expuesto desde una URL pública de Render.

Para validar la accesibilidad del backend se puede probar el endpoint:

```txt
https://monetia-rk98.onrender.com/api/health/
```

Cuando el backend está correctamente configurado, debe responder:

```json
{"status": "ok"}
```

Si aparece un error `Bad Request (400)`, normalmente significa que falta configurar el dominio público de Render en la variable `DJANGO_ALLOWED_HOSTS`. Por ejemplo:

```env
DJANGO_ALLOWED_HOSTS=monetia-rk98.onrender.com
```

Después de corregir esa variable y redesplegar el servicio, el backend debe quedar accesible desde internet. Luego, el frontend debe conectarse a ese backend usando la variable:

```env
NEXT_PUBLIC_API_URL=https://monetia-rk98.onrender.com/api/v1
```
## Documentación
La documentación actual explica cómo ejecutar el proyecto de forma local, incluyendo la instalación de dependencias, configuración de variables de entorno, migraciones y ejecución del backend y frontend. Sin embargo, para que el proceso de despliegue sea completamente claro, se recomienda complementar el README con una sección específica llamada **Despliegue en Producción**.

Esa sección debe explicar de forma paso a paso:

* Cómo desplegar el backend Django en Render.
* Cómo desplegar el frontend Next.js en Vercel.
* Qué variables de entorno deben configurarse.
* Cómo conectar el frontend con el backend mediante `NEXT_PUBLIC_API_URL`.
* Cómo configurar `DJANGO_ALLOWED_HOSTS`, CORS y CSRF.
* Cómo ejecutar migraciones y recolectar archivos estáticos.
* Cómo probar el backend usando `/api/health/`.
* Qué errores comunes pueden aparecer, como `Bad Request (400)`, problemas de CORS o falta de `STATIC_ROOT`.

Con esta documentación, el proceso de despliegue queda más completo, repetible y fácil de mantener para cualquier integrante del equipo.

# Desarrollo de Código
## Cumplimiento funcional
¿Las historias de usuario planeadas para el Sprint 3 fueron
implementadas correctamente en el MVP?
## Gestión técnica del desarrollo
¿Se usaron adecuadamente las herramientas de desarrollo
como Git?
● ¿El repositorio contiene todo el código correspondiente al
MVP?



# Pruebas de Reuniones 
## Reunión de planning
<img src="https://github.com/user-attachments/assets/d85ab054-abbe-4a53-8858-1567563ffe9f" width="600"/>

## Reunión con la PO
<img src="https://github.com/user-attachments/assets/2d7f8083-5c4e-420c-9b41-7ad138d24d63" width="600"/>


