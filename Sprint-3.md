# Versión final caso de negocio
## Análisis

¿El análisis demuestra si el proyecto es viable técnica y
operativamente según la información presentada?

## Conclusión
¿La conclusión del Caso de Negocio es coherente con el
análisis de viabilidad y costo-beneficio del proyecto?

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
● ¿La aplicación está desplegada correctamente en

una nube pública?

● En caso de tener un despliegue automático: ¿Es el
proceso mantenible y escalable?
● En caso de tener un despliegue manual: ¿Es el
proceso seguro y resiliente a errores?
## Accesibilidad 
¿La aplicación es accesible desde internet?
## Documentación
¿La documentación del proceso de despliegue es

completa y clara?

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


