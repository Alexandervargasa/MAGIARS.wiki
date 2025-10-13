## Sección 1: Entrega2_Template_HistoriasUsuario y Cono de la Incertidumbre

### Análisis del Backlog y Estimación

El proyecto MAGIARS contempla 11 historias de usuario para el Sprint 2, con un total de **83 Story Points** en el escenario más probable. El análisis del backlog mediante el template Excel revela información crucial sobre la distribución de esfuerzo, incertidumbre y complejidad del proyecto.

#### Historias de Usuario del Sprint 2:

| ID | Historia de Usuario | T-Shirt Size | Story Points | Business Uncertainty | Technical Complexity |
|----|---------------------|--------------|--------------|---------------------|---------------------|
| HU-03F | Escalar mi caso a un humano | M | 8 | Low | Medium |
| HU-06F | Entrenar nuevas respuestas y ajustar intenciones | L | 13 | Medium | High |
| HU-07F | Consultar métricas e informes | M | 8 | Low | Medium |
| HU-08F | Consultar preguntas frecuentes | S | 5 | Low | Low |
| HU-09F | Recibir notificación cuando mi caso fue respondido | S | 5 | Low | Low |
| HU-12F | Definir horarios de disponibilidad del chatbot | S | 5 | Low | Low |
| HU-14F | Asignar permisos diferenciados a otros usuarios | M | 8 | Medium | Medium |
| HU-15F | Valorar la atención recibida (encuesta breve) | S | 5 | Low | Low |
| HU-16F | Etiquetar conversaciones por tema | S | 5 | Low | Low |
| HU-17NF | Que el chatbot use un lenguaje natural cercano y amigable | M | 8 | Medium | Medium |
| HU-20NF | Que el chatbot escale horizontalmente con la demanda | L | 13 | High | High |

**Total Story Points:** 83 puntos (escenario más probable)

---

### Análisis por Tamaño de Historias (Features analysis by Size)

**Distribución del esfuerzo:**
- **Small (S):** 30.1% del esfuerzo → 5 historias de usuario → 25 SP
- **Medium (M):** 38.6% del esfuerzo → 4 historias de usuario → 32 SP  
- **Large (L):** 31.3% del esfuerzo → 2 historias de usuario → 26 SP
- **XS, XL, XXL:** 0% (no hay historias de estos tamaños)

**Interpretación:**
El backlog tiene una distribución balanceada entre historias pequeñas, medianas y grandes. La mayoría del esfuerzo (38.6%) se concentra en historias de tamaño medio, lo cual es saludable pues indica que el equipo ha descompuesto adecuadamente las funcionalidades complejas. Las 5 historias pequeñas (30.1% del esfuerzo total) representan funcionalidades bien definidas y de baja complejidad, mientras que las 2 historias grandes (31.3%) corresponden a funcionalidades estratégicas que requieren mayor inversión: el entrenamiento del bot (HU-06F) y el escalamiento horizontal (HU-20NF).

---

### Análisis por Incertidumbre de Negocio (Features analysis by Uncertainty)

**Distribución de incertidumbre:**
- **Low:** 49.4% del esfuerzo → 41 SP (escenario más probable)
- **Medium:** 34.9% del esfuerzo → 29 SP  
- **High:** 15.7% del esfuerzo → 13 SP

**Interpretación:**
Casi la mitad del esfuerzo del sprint (49.4%) corresponde a historias con baja incertidumbre de negocio, lo que indica que el equipo tiene claridad sobre los requisitos de estas funcionalidades. Esto incluye historias como el FAQ, las notificaciones, el etiquetado y la calificación de servicio. 

El 34.9% del esfuerzo tiene incertidumbre media, principalmente en historias que requieren definiciones más detalladas de procesos (entrenamiento del bot, permisos de usuarios, lenguaje natural). Solo el 15.7% presenta alta incertidumbre de negocio, correspondiente únicamente a la historia de escalamiento horizontal (HU-20NF), que requiere decisiones arquitectónicas importantes sobre infraestructura y capacidad.

**Recomendación:** Priorizar reuniones de refinamiento con el Product Owner para las historias de incertidumbre media y alta, especialmente HU-06F, HU-14F, HU-17NF y HU-20NF.

---

### Análisis por Complejidad Técnica (Features analysis by Complexity)

**Distribución de complejidad:**
- **Low:** 30.1% del esfuerzo → 25 SP
- **Medium:** 38.6% del esfuerzo → 32 SP  
- **High:** 31.3% del esfuerzo → 26 SP

**Interpretación:**
La distribución de complejidad técnica está relativamente equilibrada, con una ligera concentración en complejidad media (38.6%). Las historias de baja complejidad (30.1%) son funcionalidades CRUD estándar o features que utilizan patrones bien conocidos por el equipo.

El 31.3% de alta complejidad técnica corresponde a dos historias críticas:
- **HU-06F (Entrenar respuestas):** Requiere implementar un sistema de procesamiento de lenguaje natural, gestión de intenciones y palabras clave, posiblemente integrando con APIs de IA.
- **HU-20NF (Escalamiento horizontal):** Implica rediseñar la arquitectura para soportar múltiples instancias, implementar balanceo de carga, y gestionar sesiones distribuidas.

**Riesgo identificado:** Las dos historias de mayor complejidad (L size + High complexity) suman 26 story points, lo que representa el 31.3% del sprint. Existe riesgo de bloqueos técnicos o subestimación.

**Recomendación:** Asignar a los desarrolladores más experimentados (Senior y CL) a estas historias, realizar spikes técnicos al inicio del sprint, y considerar la posibilidad de dividir HU-20NF en subtareas más manejables.

---

### Análisis del Cono de la Incertidumbre

**Proyección de Story Points:**
- **Best Case (escenario optimista):** 65.6 SP
- **Most Likely (escenario más probable):** 83.0 SP
- **Worst Case (escenario pesimista):** 100.5 SP

**Rango de incertidumbre:** ±20.6% respecto al escenario más probable

**Interpretación del Cono:**
El cono de incertidumbre muestra una variación de **34.9 story points** entre el mejor y peor escenario, lo que representa una variabilidad significativa. Esta amplitud se debe principalmente a:

1. **Historias con alta incertidumbre:** HU-06F y HU-20NF tienen un cone of uncertainty del 20%, lo que amplía significativamente el rango de estimación.

2. **Historias de tamaño Large:** Las dos historias L contribuyen desproporcionadamente a la variabilidad total debido a su magnitud.

3. **Combinación de factores:** HU-06F (Medium uncertainty + High complexity) y HU-20NF (High uncertainty + High complexity) amplifican el riesgo.

**Capacidad del equipo:**
Con una velocidad promedio estimada de **20 SP por sprint**, el escenario más probable de 83 SP requeriría aproximadamente **4.15 sprints** para completarse. Sin embargo:
- En el mejor caso: 3.3 sprints
- En el peor caso: 5.0 sprints

**Estrategia recomendada:**
Dado el tamaño del backlog y la incertidumbre, se recomienda:
1. **Priorizar historias de baja incertidumbre** al inicio del sprint para generar momentum
2. **Realizar refinamiento continuo** de HU-06F y HU-20NF durante las primeras semanas
3. **Considerar dividir el Sprint 2** en dos iteraciones más pequeñas de ~40 SP cada una
4. **Implementar checkpoints semanales** para evaluar progreso vs. estimación y ajustar plan

---

### Conclusiones del Análisis

1. **Balance saludable:** El backlog presenta una distribución equilibrada de tamaños, con predominancia de historias pequeñas y medianas fáciles de gestionar.

2. **Riesgo concentrado:** El 31.3% del esfuerzo está en dos historias de alta complejidad y/o incertidumbre, lo que representa el principal riesgo del sprint.

3. **Claridad de requisitos:** El 49.4% del esfuerzo tiene baja incertidumbre de negocio, indicando buena preparación del backlog.

4. **Desafío técnico:** El 69.9% del esfuerzo tiene complejidad media o alta, lo que requerirá fuerte colaboración técnica y posiblemente investigación de soluciones.

5. **Capacidad realista:** Con 83 SP en total y una velocidad estimada de 20 SP por sprint, el equipo debe considerar que este backlog representa trabajo para múltiples iteraciones, no un solo sprint.

---

## Sección 2: Aspectos generales de la entrega

### Propósito del documento

El propósito de este documento es establecer un consenso entre los miembros del equipo de trabajo sobre el diseño de la arquitectura de software de la aplicación **MAGIARS (Sistema de Asistencia Inteligente para Redes Sociales)**. 

Este documento sirve como referencia técnica para:
- Alinear el equipo de desarrollo en decisiones arquitectónicas clave
- Documentar patrones y estilos arquitectónicos adoptados
- Facilitar la incorporación de nuevos miembros al equipo
- Servir como base para revisiones técnicas y mejoras futuras

### Descripción del sistema

**MAGIARS** es una plataforma web que permite a organizaciones gestionar la comunicación con sus clientes a través de múltiples redes sociales de forma centralizada. El sistema combina:

- **Asistencia automatizada**: Un chatbot inteligente que responde consultas frecuentes basándose en palabras clave e intenciones configurables
- **Soporte humano**: Escalamiento de conversaciones complejas a Community Managers cuando el bot no puede resolver la consulta
- **Integración multicanal**: Conexión con Facebook, Instagram, Twitter y potencialmente otras plataformas
- **Gestión centralizada**: Dashboard unificado para monitorear, responder y analizar todas las interacciones

### Alcance del Sprint 2

Este documento de arquitectura cubre específicamente el diseño para las funcionalidades del Sprint 2:
- Sistema de escalamiento de conversaciones (HU-03F)
- Entrenamiento del bot con nuevas respuestas (HU-06F)
- Dashboard de métricas e informes (HU-07F)
- Base de conocimiento con preguntas frecuentes (HU-08F)
- Sistema de notificaciones (HU-09F)
- Gestión de roles y permisos (HU-14F)
- Etiquetado de conversaciones (HU-16F)
- Escalamiento horizontal (HU-20NF)

### Vistas arquitectónicas

La arquitectura planteada en este documento se basa en el modelo de vistas 4+1 adaptado:

**Vista Lógica:**
- Organización de componentes del sistema
- Diagrama de clases de diseño
- Modelo de datos (Entidad-Relación)
- Separación de responsabilidades por capas

**Vista Física:**
- Diagrama de componentes y sus dependencias
- Diagrama de despliegue
- Distribución del procesamiento entre cliente, servidor y servicios externos
- Infraestructura y tecnologías de hosting

**Vista de Desarrollo:**
- Estructura del código fuente (frontend/backend)
- Organización de repositorios
- Estrategia de branching (git-flow)
- Gestión de dependencias

**Vista de Procesos:**
- Flujos de interacción principales
- Manejo de concurrencia
- Comunicación entre componentes
- Gestión de estado

### Decisiones arquitectónicas clave

**1. Arquitectura Cliente-Servidor con separación frontend/backend**
- **Justificación**: Permite desarrollo independiente, facilita escalamiento y mejora la seguridad
- **Impacto**: Requiere definir contratos claros (API REST) entre capas

**2. Single Page Application (SPA) con React**
- **Justificación**: Experiencia de usuario fluida, ecosistema robusto, componentes reutilizables
- **Impacto**: Requiere manejo de estado complejo (Context API)

**3. API REST para comunicación**
- **Justificación**: Estándar de la industria, fácil de documentar y consumir
- **Impacto**: Consideración futura de WebSockets para comunicación en tiempo real

**4. Migración planificada a MongoDB**
- **Justificación**: Flexibilidad en el esquema de datos, buena integración con Node.js, escalabilidad
- **Impacto**: Actualmente en memoria para desarrollo rápido, migración planificada para Sprint 3

**5. Arquitectura modular por capas**
- **Justificación**: Separación de responsabilidades, testabilidad, mantenibilidad
- **Impacto**: Estructura clara de carpetas (routes/controllers/services/models)

### Restricciones y supuestos

**Restricciones:**
- Presupuesto limitado para servicios cloud (uso de planes gratuitos)
- Tiempo de desarrollo de 2 semanas por sprint
- Equipo de 4 desarrolladores con experiencia variable
- Dependencia de APIs externas de redes sociales (rate limits)

**Supuestos:**
- Las APIs de redes sociales mantendrán compatibilidad
- El volumen de mensajes estará dentro de los límites de planes gratuitos
- Los usuarios tendrán conexión a internet estable
- El sistema operará principalmente en horario laboral (9 AM - 6 PM)