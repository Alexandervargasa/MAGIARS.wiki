# Entrega 2: Arquitectura

**Proyecto:** MAGIARS - Sistema de Asistencia Inteligente para Redes Sociales

---

## Sección 1: Entrega2_Template_HistoriasUsuario y Cono de la Incertidumbre

### Análisis del Backlog y Estimación

El proyecto MAGIARS contempla 8 historias de usuario para el Sprint 2, con un total de **59 Story Points** en el escenario más probable. El análisis del backlog mediante el template Excel revela información crucial sobre la distribución de esfuerzo, incertidumbre y complejidad del proyecto.

#### Historias de Usuario del Sprint 2:

| ID | Historia de Usuario | T-Shirt Size | Story Points | Business Uncertainty | Technical Complexity |
|----|---------------------|--------------|--------------|---------------------|---------------------|
| HU-06F | Entrenar nuevas respuestas y ajustar intenciones | L | 13 | Medium | High |
| HU-08F | Consultar preguntas frecuentes | S | 5 | Low | Low |
| HU-12F | Definir horarios de disponibilidad del chatbot | S | 5 | Low | Low |
| HU-15F | Valorar la atención recibida (encuesta breve) | S | 5 | Low | Low |
| HU-16F | Etiquetar conversaciones por tema | S | 5 | Low | Low |
| HU-17NF | Que el chatbot use un lenguaje natural cercano y amigable | M | 8 | Medium | Medium |
| HU-11NF | Ser notificado de fallos de conexión | M | 5 | Low | Medium |
| HU-20NF | Que el chatbot escale horizontalmente con la demanda | L | 13 | High | High |

**Total Story Points:** 59 puntos (escenario más probable)

---

### Análisis por Tamaño de Historias (Features analysis by Size)

**Distribución del esfuerzo:**
- **Small (S):** 33.9% del esfuerzo → 4 historias de usuario → 20 SP
- **Medium (M):** 22.0% del esfuerzo → 2 historias de usuario → 13 SP  
- **Large (L):** 44.1% del esfuerzo → 2 historias de usuario → 26 SP
- **XS, XL, XXL:** 0% (no hay historias de estos tamaños)

**Interpretación:**
El backlog muestra una concentración significativa en historias grandes (44.1%), lo cual representa un riesgo importante. Las dos historias Large (HU-06F y HU-20NF) acumulan 26 story points, casi la mitad del sprint. Esta distribución es menos ideal que lo esperado, ya que historias muy grandes tienen mayor probabilidad de sufrir bloqueos o retrasos.

Las 4 historias pequeñas (33.9%) representan funcionalidades bien acotadas y de baja complejidad (FAQ, horarios, calificación, etiquetado), que pueden servir como "quick wins" para generar momentum en el sprint.

Las 2 historias medianas (22.0%) corresponden a funcionalidades de complejidad intermedia que requieren coordinación entre componentes (lenguaje natural del bot y notificaciones de fallos).

**Riesgo identificado:** La alta concentración en historias Large aumenta el riesgo de no completar el sprint según lo planificado.

---

### Análisis por Incertidumbre de Negocio (Features analysis by Uncertainty)

**Distribución de incertidumbre:**
- **Low:** 42.4% del esfuerzo → 25 SP (escenario más probable)
- **Medium:** 35.6% del esfuerzo → 21 SP  
- **High:** 22.0% del esfuerzo → 13 SP

**Interpretación:**
Menos de la mitad del esfuerzo (42.4%) corresponde a historias con baja incertidumbre de negocio, lo que indica que el equipo tiene claridad razonable sobre los requisitos de funcionalidades como FAQ, horarios, calificación, etiquetado y notificaciones de fallo.

El 35.6% del esfuerzo presenta incertidumbre media, concentrada en dos historias críticas:
- **HU-06F (Entrenamiento del bot):** Requiere definir el proceso de entrenamiento, estructura de intenciones, y gestión de palabras clave
- **HU-17NF (Lenguaje natural):** Necesita criterios claros sobre tono, estilo y naturalidad de las respuestas

El 22.0% restante tiene alta incertidumbre de negocio, correspondiente únicamente a **HU-20NF (Escalamiento horizontal)**, que requiere decisiones arquitectónicas importantes sobre infraestructura, capacidad y estrategia de crecimiento.

**Recomendación crítica:** Es imperativo realizar sesiones de refinamiento urgentes con el Product Owner y el Líder Técnico para las historias de incertidumbre media y alta (HU-06F, HU-17NF, HU-20NF) ANTES de iniciar su implementación. La suma de estas tres historias representa el 57.6% del sprint.

---

### Análisis por Complejidad Técnica (Features analysis by Complexity)

**Distribución de complejidad:**
- **Low:** 33.9% del esfuerzo → 20 SP
- **Medium:** 22.0% del esfuerzo → 13 SP  
- **High:** 44.1% del esfuerzo → 26 SP

**Interpretación:**
La distribución de complejidad técnica es preocupante: el 44.1% del esfuerzo corresponde a historias de alta complejidad técnica, una proporción muy elevada para un solo sprint.

**Historias de alta complejidad (26 SP):**
- **HU-06F (Entrenar respuestas):** Requiere implementar un sistema de procesamiento de lenguaje natural, gestión de intenciones, palabras clave, y posiblemente integración con APIs de IA (OpenAI/GPT)
- **HU-20NF (Escalamiento horizontal):** Implica rediseñar la arquitectura para arquitectura stateless, implementar balanceo de carga, gestionar sesiones distribuidas, y posiblemente migrar a contenedores/Kubernetes

**Historias de complejidad media (13 SP):**
- **HU-17NF (Lenguaje natural):** Requiere ajustes en el motor de respuestas del bot
- **HU-11NF (Notificaciones de fallos):** Necesita implementar health checks y sistema de alertas

**Riesgo crítico:** Las dos historias de mayor complejidad técnica (L size + High complexity) representan el 44.1% del sprint. Existe alto riesgo de:
- Subestimación del esfuerzo técnico
- Bloqueos por decisiones arquitectónicas pendientes
- Dependencias técnicas no identificadas
- Necesidad de investigación o pruebas de concepto (spikes)

**Recomendación urgente:** 
1. Asignar las historias de alta complejidad (HU-06F, HU-20NF) a los desarrolladores Senior y CL del equipo
2. Realizar spikes técnicos de 1-2 días al inicio del sprint para validar viabilidad
3. Considerar seriamente dividir HU-20NF en subtareas más manejables o moverla a un sprint posterior
4. Establecer puntos de sincronización técnica cada 2 días para estas historias

---

### Análisis del Cono de la Incertidumbre

**Proyección de Story Points:**
- **Best Case (escenario optimista):** 45.3 SP
- **Most Likely (escenario más probable):** 59.0 SP
- **Worst Case (escenario pesimista):** 72.7 SP

**Rango de incertidumbre:** ±23.2% respecto al escenario más probable

**Interpretación del Cono:**
El cono de incertidumbre muestra una variación de **27.4 story points** entre el mejor y peor escenario, lo que representa una variabilidad muy significativa (46% de diferencia entre extremos). Esta amplitud considerable se debe principalmente a:

1. **Concentración de incertidumbre:** HU-06F y HU-20NF tienen un cone of uncertainty del 40% y 45% respectivamente, los valores más altos posibles, amplificando dramáticamente el rango total.

2. **Efecto multiplicador del tamaño:** Al ser historias Large (13 SP cada una), cualquier porcentaje de incertidumbre genera una variación absoluta grande en story points.

3. **Combinación de factores de riesgo:** 
   - **HU-06F:** Medium uncertainty + High complexity = 40% cone
   - **HU-20NF:** High uncertainty + High complexity = 45% cone
   - **HU-17NF:** Medium uncertainty + Medium complexity = 30% cone

**Proyección de timeline:**

Con una velocidad promedio estimada de **20 SP por sprint**, el análisis del cono de incertidumbre proyecta:

| Escenario | Story Points | Sprints Necesarios | Duración Estimada |
|-----------|--------------|-------------------|-------------------|
| Best Case | 45.3 SP | 2.3 sprints | 4.6 semanas |
| Most Likely | 59.0 SP | 3.0 sprints | 6.0 semanas |
| Worst Case | 72.7 SP | 3.6 sprints | 7.3 semanas |

**Análisis de viabilidad:**
Según el gráfico del Project Timeline:
- **Threshold (umbral aceptable):** 24 SP total incluyendo setup y UAT
- **Best Case:** 7 SP total → Muy por debajo del threshold ✓
- **Most Likely:** No visible en el gráfico compartido
- **Worst Case:** 8 SP total → Muy por debajo del threshold ✓

Sin embargo, estos valores parecen referirse a sprints individuales, no al total del backlog. El equipo debe validar si el sprint actual apunta a completar las 59 SP o si esto representa múltiples sprints.

**Recomendación estratégica:**

Dado el tamaño del backlog (59 SP) vs. la velocidad del equipo (20 SP/sprint), se recomienda:

1. **Priorización agresiva:** Reducir el scope del Sprint 2 a máximo 20-25 SP, enfocándose en historias de menor riesgo
2. **Historias prioritarias sugeridas para Sprint 2:**
   - HU-08F (FAQ) - 5 SP
   - HU-12F (Horarios) - 5 SP  
   - HU-15F (Calificación) - 5 SP
   - HU-16F (Etiquetado) - 5 SP
   - HU-11NF (Notificaciones) - 5 SP
   - **Total: 25 SP** → Dentro de la velocidad del equipo
3. **Mover a sprints futuros:**
   - HU-06F (Entrenamiento) → Sprint 3
   - HU-17NF (Lenguaje natural) → Sprint 3  
   - HU-20NF (Escalamiento) → Sprint 4 o 5 (requiere spike previo)

---

### Análisis de Capacidad del Equipo

**Equipo:**
- 1 Scrum Master (Elizabeth Suescún - CL)
- 1 Senior Developer (Juan Camilo - SC)
- 3 Developers (Simón Tovar - SE, Jerónimo Rodríguez - SE, Alexander Vargas - CL)

**Capacidad teórica:** Con 4 developers activos (excluyendo Scrum Master), la velocidad de 20 SP/sprint sugiere una productividad de 5 SP por developer por sprint, lo cual es razonable.

**Consideraciones:**
- El equipo tiene 2 miembros de nivel CL/SC que pueden abordar historias complejas
- Los 3 developers SE pueden enfocarse en historias de baja/media complejidad
- La distribución actual del backlog no es óptima para maximizar la paralelización del trabajo

---

### Conclusiones del Análisis

1. **Sobrecarga de complejidad:** El 44.1% del esfuerzo concentrado en dos historias de alta complejidad representa un riesgo inaceptable para un solo sprint.

2. **Incertidumbre excesiva:** El 57.6% del sprint tiene incertidumbre media o alta, indicando que el backlog no está suficientemente refinado para iniciar implementación.

3. **Desbalance de tamaño:** La concentración de 44.1% del esfuerzo en historias Large va contra las mejores prácticas de Scrum, que recomiendan historias pequeñas y manejables.

4. **Cono de incertidumbre amplio:** La variabilidad del ±23% indica alto riesgo de desviación del plan, potencialmente afectando compromisos con stakeholders.

5. **Necesidad de re-planificación:** Con 59 SP totales vs. velocidad de 20 SP/sprint, este backlog representa 3 sprints de trabajo, no uno solo. Se requiere re-priorización urgente.

6. **Oportunidad de quick wins:** Las 4 historias Small (20 SP) están bien definidas y pueden completarse en paralelo para demostrar progreso temprano.

**Decisión recomendada:** Convocar una sesión de re-planning con el Product Owner para reducir el scope del Sprint 2 a 20-25 SP enfocados en historias de bajo riesgo, y mover las historias complejas a sprints futuros después de realizar los refinamientos y spikes técnicos necesarios.

---

## Sección 2: Aspectos generales de la entrega

El propósito de este documento es tener un consenso entre los miembros del equipo de trabajo en el diseño de la arquitectura de software de la aplicación **MAGIARS (Sistema de Asistencia Inteligente para Redes Sociales)**. 

Este sistema permite a las organizaciones gestionar mensajes y casos provenientes de distintas redes sociales mediante una combinación de asistencia automatizada con IA y soporte humano, facilitando el escalamiento de conversaciones cuando el bot no puede resolver una consulta.

La arquitectura planteada en este documento se basa en los siguientes frentes:

- **Vista Lógica:** Visión desde los principales elementos y principios del diseño, incluyendo componentes del frontend, backend, y servicios de integración.

- **Vista Física:** Visión desde la distribución del procesamiento entre los dispositivos cliente (navegador web), servidor de aplicación (Node.js), y servicios externos (APIs de redes sociales).

---

## Sección 3: Evaluación Sprint anterior

### Retrospectiva del Sprint 1

**Técnica utilizada:** Start, Stop, Continue

**Acciones identificadas:**

**START (Comenzar a hacer):**
- Implementar reuniones diarias más cortas y enfocadas (daily standups de máximo 15 minutos)
- Documentar decisiones arquitectónicas importantes en el repositorio
- Crear tests unitarios desde el inicio del desarrollo de cada componente

**STOP (Dejar de hacer):**
- Desarrollar funcionalidades sin revisar primero si existen librerías que faciliten la implementación
- Acumular deuda técnica sin documentarla en issues de GitHub
- Hacer commits directos a la rama principal sin pull requests

**CONTINUE (Continuar haciendo):**
- Uso de Git con ramas por feature (estrategia git-flow)
- Comunicación constante por WhatsApp para resolver bloqueos rápidamente
- Revisión de código en pares antes de mergear

**Inconvenientes presentados en Sprint 1:**
1. **Falta de coordinación en la base de datos:** No se definió desde el inicio el esquema de datos, lo que causó retrabajos en el backend.
2. **Configuración de ambiente local:** Algunos miembros del equipo tuvieron problemas al configurar el entorno de desarrollo debido a versiones diferentes de Node.js.
3. **Gestión de tokens sensibles:** Inicialmente se subieron tokens de prueba al repositorio público, lo que obligó a hacerlo privado.

**Mejoras implementadas para Sprint 2:**
- Definir el modelo de datos al inicio del sprint
- Documentar requisitos de versiones en el README (Node.js v18+, npm v9+)
- Utilizar variables de entorno (.env) para información sensible desde el principio

---

## Sección 4: Planificación Sprint actual

### Sprint 2 - Historias de Usuario

**Objetivo del Sprint:** Implementar funcionalidades avanzadas del chatbot incluyendo escalamiento a humanos, sistema de entrenamiento de respuestas, métricas, preguntas frecuentes, notificaciones, gestión de permisos, etiquetado de conversaciones y preparación para escalamiento horizontal.

**Historias de Usuario del Sprint 2:**

1. **HU-03F - Escalar mi caso a un humano**
   - Como usuario del chat, quiero poder escalar mi conversación a un agente humano cuando el bot no puede resolver mi consulta
   - Criterios de aceptación:
     - Botón visible en la interfaz del chat para solicitar asistencia humana
     - El sistema debe guardar el contexto de la conversación al escalar
     - Notificación al Community Manager de nueva conversación escalada

2. **HU-06F - Entrenar nuevas respuestas y ajustar intenciones**
   - Como administrador, quiero poder entrenar al chatbot con nuevas respuestas y ajustar sus intenciones para mejorar su efectividad
   - Criterios de aceptación:
     - Interfaz para agregar nuevas intenciones y respuestas
     - Sistema de palabras clave asociadas a cada intención
     - Vista previa de respuestas antes de activarlas
     - Capacidad de editar y eliminar respuestas existentes

3. **HU-07F - Consultar métricas e informes**
   - Como Community Manager, quiero consultar métricas e informes sobre las conversaciones para analizar el desempeño del sistema
   - Criterios de aceptación:
     - Dashboard con métricas clave (total conversaciones, escalamientos, tiempo de respuesta)
     - Gráficos de tendencias temporales
     - Filtros por fecha, plataforma y estado
     - Exportación de reportes

4. **HU-08F - Consultar preguntas frecuentes**
   - Como usuario, quiero poder consultar una sección de preguntas frecuentes para resolver dudas comunes rápidamente
   - Criterios de aceptación:
     - Sección de FAQ accesible desde el chat
     - Categorización de preguntas por tema
     - Búsqueda de preguntas
     - Respuestas expandibles

5. **HU-09F - Recibir notificación cuando mi caso fue respondido**
   - Como usuario, quiero recibir una notificación cuando un agente humano haya respondido mi caso escalado
   - Criterios de aceptación:
     - Notificación visual en el chat
     - Notificación por email (opcional)
     - Indicador de mensajes no leídos
     - Sonido de alerta al recibir respuesta

6. **HU-14F - Asignar permisos diferenciados a otros usuarios**
   - Como administrador, quiero asignar diferentes niveles de permisos a otros usuarios del sistema
   - Criterios de aceptación:
     - Definición de roles (Admin, Community Manager, Viewer)
     - Interfaz de gestión de usuarios
     - Asignación de permisos por rol
     - Restricción de acceso según permisos

7. **HU-16F - Etiquetar conversaciones por tema**
   - Como Community Manager, quiero etiquetar conversaciones por tema para organizarlas y facilitar su búsqueda
   - Criterios de aceptación:
     - Sistema de etiquetas predefinidas
     - Capacidad de crear etiquetas personalizadas
     - Asignación de múltiples etiquetas por conversación
     - Filtrado de conversaciones por etiqueta

8. **HU-20NF - Que el chatbot escale horizontalmente con la demanda**
   - Como administrador del sistema, quiero que el chatbot pueda escalar horizontalmente para soportar mayor demanda de usuarios
   - Criterios de aceptación:
     - Arquitectura stateless en el backend
     - Balanceo de carga entre instancias
     - Sesiones persistentes en base de datos centralizada
     - Métricas de uso de recursos

### Evidencias de Planificación

**Planning Poker:**
- HU-03F: Consenso en 8 puntos (integración con sistema de notificaciones)
- HU-06F: Estimación inicial 8, consenso en 13 (complejidad del sistema de entrenamiento)
- HU-07F: Consenso en 8 puntos (agregación de datos y visualizaciones)
- HU-08F: Consenso en 5 puntos (funcionalidad estándar)
- HU-09F: Consenso en 5 puntos (sistema de notificaciones básico)
- HU-14F: Consenso en 8 puntos (implementación de RBAC)
- HU-16F: Consenso en 5 puntos (CRUD de etiquetas)
- HU-20NF: Estimación inicial 8, consenso en 13 (alta complejidad arquitectónica)

**Daily/Weekly meetings:**
- Dailies: Lunes a Viernes 8:00-9:00 PM por WhatsApp
- Weekly con PO y Monitor: Sábados 3:00 PM (videollamada)
- Retrospectivas: Al finalizar cada sprint

**Sprint Backlog:**
- Repositorio: GitHub (privado)
- Rama actual: v0.1.0
- Sistema de tracking: Issues en GitHub con labels por historia de usuario
- Todas las HU están documentadas como issues abiertos en GitHub

### Estilos Arquitectónicos Usados

| Aspecto | Descripción |
|---------|-------------|
| **Tipo Aplicación** | Web (Progressive Web App - PWA) |
| **Estilo Arquitectónico** | **Client/Server (Implementación):** La aplicación utiliza una arquitectura cliente-servidor donde el frontend en React se comunica con el backend en Node.js mediante API REST.<br><br>**3-Tiers (Implementación):** La solución está dividida en tres capas:<br>- Capa de Presentación: React + Vite<br>- Capa de Lógica de Negocio: Node.js + Express<br>- Capa de Datos: Almacenamiento en memoria (a migrar a MongoDB)<br><br>**Component-Based (Estructura):** El frontend utiliza arquitectura basada en componentes React reutilizables (ChatWidget, Inbox, Integrations, etc.)<br><br>**Layered (Estructura):** El backend implementa una arquitectura en capas con separación de rutas, controladores y servicios |
| **Lenguaje programación** | - **Frontend:** JavaScript (ES6+) con React<br>- **Backend:** JavaScript (Node.js)<br>- **Estilos:** CSS3 con Tailwind CSS |
| **Aspectos técnicos** | - **Base de datos:** Actualmente en memoria, migración planeada a MongoDB<br>- **Comunicación:** API REST con JSON<br>- **Autenticación:** Tokens de sesión<br>- **Real-time:** WebSockets para chat en tiempo real<br>- **Gestión de estado:** React Context API |
| **Frameworks** | - **Frontend:** React 18, Vite, React Router, Lucide Icons<br>- **Backend:** Express.js, CORS<br>- **Testing:** (Planeado) Jest para backend, React Testing Library para frontend<br>- **Integraciones:** Axios para llamadas HTTP a APIs externas |

### Vista Lógica - Diagrama de Clases de Diseño

**Componentes Principales del Sistema:**

```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND (React)                          │
├─────────────────────────────────────────────────────────────┤
│  Components/                                                 │
│  ├── ChatWidget.jsx          [Chat del usuario final]       │
│  ├── Inbox.jsx               [Dashboard CM]                 │
│  ├── Integrations.jsx        [Config redes sociales]        │
│  ├── ConnectionStatus.jsx    [Monitor de conexión]          │
│  └── Sidebar.jsx             [Navegación]                   │
│                                                              │
│  Context/                                                    │
│  └── ConversationContext.jsx [Estado global conversaciones] │
│                                                              │
│  Services/                                                   │
│  └── api.js                  [Cliente API REST]             │
└─────────────────────────────────────────────────────────────┘
                              ↕ HTTP/REST
┌─────────────────────────────────────────────────────────────┐
│                    BACKEND (Node.js + Express)               │
├─────────────────────────────────────────────────────────────┤
│  Routes/                                                     │
│  ├── conversations.js        [Endpoints conversaciones]     │
│  ├── integrations.js         [Endpoints integraciones]      │
│  └── health.js               [Health check]                 │
│                                                              │
│  Controllers/                                                │
│  ├── conversationController  [Lógica conversaciones]        │
│  └── integrationController   [Lógica integraciones]         │
│                                                              │
│  Services/                                                   │
│  ├── botService              [Procesamiento mensajes bot]   │
│  ├── socialMediaService      [Integración APIs externas]    │
│  └── notificationService     [Sistema notificaciones]       │
│                                                              │
│  Models/ (Planeado)                                          │
│  ├── Conversation            [Modelo conversación]          │
│  ├── Message                 [Modelo mensaje]               │
│  └── Integration             [Modelo integración]           │
└─────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────┐
│              SERVICIOS EXTERNOS                              │
├─────────────────────────────────────────────────────────────┤
│  - Facebook Graph API                                        │
│  - Instagram API                                             │
│  - Twitter API                                               │
│  - (Futuro) OpenAI ChatGPT API                              │
└─────────────────────────────────────────────────────────────┘
```

**Clases Principales:**

**Frontend:**
- `ChatWidget`: Componente del chat de usuario con manejo de mensajes, historial y escalamiento
- `Inbox`: Dashboard para Community Managers con lista de conversaciones y respuestas
- `Integrations`: Gestión de tokens y configuración de redes sociales
- `ConversationContext`: Contexto React para gestión del estado de conversaciones
- `api`: Servicio cliente para comunicación con backend

**Backend:**
- `ConversationController`: Manejo de CRUD de conversaciones
- `BotService`: Lógica de respuestas automáticas del bot basadas en palabras clave
- `SocialMediaService`: Integración con APIs de redes sociales
- `NotificationService`: Gestión de notificaciones en tiempo real

### Vista Lógica - Diagrama Entidad-Relación (Modelo de datos)

**Modelo de Datos (Diseño para MongoDB):**

```
┌──────────────────────────────────────────────┐
│              Conversation                     │
├──────────────────────────────────────────────┤
│ _id: ObjectId                                │
│ userId: String                               │
│ status: String [active, escalated, resolved] │
│ source: String [facebook, instagram, twitter]│
│ assignedTo: ObjectId → User                  │
│ createdAt: DateTime                          │
│ updatedAt: DateTime                          │
│ tags: [String]                               │
└──────────────────────────────────────────────┘
                    │
                    │ 1:N
                    ↓
┌──────────────────────────────────────────────┐
│              Message                          │
├──────────────────────────────────────────────┤
│ _id: ObjectId                                │
│ conversationId: ObjectId → Conversation      │
│ content: String                              │
│ sender: String [user, bot, agent]            │
│ timestamp: DateTime                          │
│ metadata: Object                             │
└──────────────────────────────────────────────┘

┌──────────────────────────────────────────────┐
│              User                             │
├──────────────────────────────────────────────┤
│ _id: ObjectId                                │
│ username: String                             │
│ email: String                                │
│ role: String [admin, agent, user]            │
│ organizationId: ObjectId → Organization      │
│ createdAt: DateTime                          │
└──────────────────────────────────────────────┘

┌──────────────────────────────────────────────┐
│              Organization                     │
├──────────────────────────────────────────────┤
│ _id: ObjectId                                │
│ name: String                                 │
│ plan: String [free, premium, enterprise]     │
│ createdAt: DateTime                          │
└──────────────────────────────────────────────┘
                    │
                    │ 1:N
                    ↓
┌──────────────────────────────────────────────┐
│              Integration                      │
├──────────────────────────────────────────────┤
│ _id: ObjectId                                │
│ organizationId: ObjectId → Organization      │
│ platform: String [facebook, instagram, etc]  │
│ credentials: Object (encrypted)              │
│ webhookUrl: String                           │
│ isActive: Boolean                            │
│ lastSync: DateTime                           │
└──────────────────────────────────────────────┘
```

**Relaciones:**
- Una Conversación tiene muchos Mensajes (1:N)
- Una Organización tiene muchas Integraciones (1:N)
- Un Usuario pertenece a una Organización (N:1)
- Una Conversación puede estar asignada a un Usuario/Agente (N:1)

### Vista Física - Diagrama de Componentes y Despliegue

**Diagrama de Componentes:**

```
┌───────────────────────────────────────────────────────────────┐
│                      NAVEGADOR WEB (Cliente)                   │
├───────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  React Application (SPA)                                │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │ │
│  │  │ ChatWidget   │  │   Inbox      │  │ Integrations │ │ │
│  │  │  Component   │  │  Component   │  │  Component   │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │ │
│  │                                                         │ │
│  │  ┌──────────────────────────────────────────────────┐ │ │
│  │  │  Conversation Context (Estado Global)           │ │ │
│  │  └──────────────────────────────────────────────────┘ │ │
│  │                                                         │ │
│  │  ┌──────────────────────────────────────────────────┐ │ │
│  │  │  API Client Service (Axios)                     │ │ │
│  │  └──────────────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────┘
                          │
                          │ HTTP/REST (Port 5000)
                          │ WebSocket (Planeado)
                          ↓
┌───────────────────────────────────────────────────────────────┐
│              SERVIDOR DE APLICACIÓN (Node.js)                 │
├───────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Express Server                                         │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │ │
│  │  │ Conversation │  │ Integration  │  │   Health     │ │ │
│  │  │    Routes    │  │    Routes    │  │   Routes     │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │ │
│  │                                                         │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │ │
│  │  │     Bot      │  │   Social     │  │ Notification │ │ │
│  │  │   Service    │  │    Media     │  │   Service    │ │ │
│  │  │              │  │   Service    │  │              │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │ │
│  │                                                         │ │
│  │  ┌──────────────────────────────────────────────────┐ │ │
│  │  │  Middleware: CORS, JSON Parser, Error Handler   │ │ │
│  │  └──────────────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────┘
                          │
                          │ HTTPS/REST
                          ↓
┌───────────────────────────────────────────────────────────────┐
│                  SERVICIOS EXTERNOS                            │
├───────────────────────────────────────────────────────────────┤
│  ┌────────────┐  ┌────────────┐  ┌────────────┐             │
│  │  Facebook  │  │ Instagram  │  │  Twitter   │             │
│  │  Graph API │  │    API     │  │    API     │             │
│  └────────────┘  └────────────┘  └────────────┘             │
└───────────────────────────────────────────────────────────────┘
```

**Diagrama de Despliegue:**

```
┌─────────────────────────────────────────────────────────────┐
│                    DISPOSITIVO CLIENTE                       │
│                  (Laptop/Desktop/Mobile)                     │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │           Navegador Web                            │    │
│  │  ┌──────────────────────────────────────────────┐ │    │
│  │  │    React App (Bundle JS + CSS)              │ │    │
│  │  │    Puerto: 5173 (desarrollo)                │ │    │
│  │  └──────────────────────────────────────────────┘ │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                          │
                          │ Internet
                          │ HTTPS/WSS
                          ↓
┌─────────────────────────────────────────────────────────────┐
│              SERVIDOR DE APLICACIÓN                          │
│              (Local/VPS/Cloud)                               │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Node.js Runtime Environment                      │    │
│  │  ┌──────────────────────────────────────────────┐ │    │
│  │  │  Express.js Server                          │ │    │
│  │  │  Puerto: 5000                               │ │    │
│  │  │                                             │ │    │
│  │  │  - API REST Endpoints                       │ │    │
│  │  │  - Business Logic                           │ │    │
│  │  │  - Data Storage (In-Memory → MongoDB)       │ │    │
│  │  └──────────────────────────────────────────────┘ │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Logs & Monitoring                                │    │
│  │  - Console logs                                   │    │
│  │  - Error tracking (Planeado: Sentry)             │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                          │
                          │ HTTPS
                          │ API Calls
                          ↓
┌─────────────────────────────────────────────────────────────┐
│              SERVICIOS DE TERCEROS (Cloud)                   │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Facebook   │  │  Instagram   │  │   Twitter    │     │
│  │   Servers    │  │   Servers    │  │   Servers    │     │
│  │              │  │              │  │              │     │
│  │  Graph API   │  │  Basic API   │  │   API v2     │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                                                              │
│  ┌──────────────────────────────────────────────────┐      │
│  │  OpenAI Servers (Planeado)                       │      │
│  │  - ChatGPT API                                   │      │
│  └──────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

**Tecnologías de Despliegue:**
- **Desarrollo Local:** Vite Dev Server (frontend) + Nodemon (backend)
- **Producción (Planeado):** 
  - Frontend: Vercel o Netlify (servicio estático)
  - Backend: Railway, Render o Heroku
  - Base de datos: MongoDB Atlas (Cloud)

---

## Sección 6: Avances en cuanto a funcionalidad y demostración

### Funcionalidades Desarrolladas

**1. Sistema de Chat con Widget Interactivo (HU-03F)**

El componente `ChatWidget.jsx` implementa un chat funcional con las siguientes características:

- Interfaz de usuario intuitiva con diseño moderno
- Campo de entrada de mensajes con validación
- Historial de conversación que persiste en el contexto de React
- Botón de escalamiento a agente humano
- Mensajes automáticos del bot basados en palabras clave
- Indicadores visuales de estado (escribiendo, enviando, etc.)

**Capturas de pantalla:**
```
[Chat Widget - Vista Usuario]
┌─────────────────────────────────┐
│ 💬 Chat de Soporte         [─][×]│
├─────────────────────────────────┤
│                                 │
│  Bot: ¡Hola! ¿En qué puedo     │
│       ayudarte?                 │
│                                 │
│         Usuario: Tengo un       │
│         problema con mi cuenta  │
│                                 │
│  Bot: Entiendo. ¿Podrías        │
│       darme más detalles?       │
│                                 │
│ [🆘 Hablar con un agente]       │
│                                 │
├─────────────────────────────────┤
│ [Escribe tu mensaje...]    [>]  │
└─────────────────────────────────┘
```

**2. Dashboard de Inbox para Community Managers (HU-04F)**

El componente `Inbox.jsx` proporciona:

- Lista de todas las conversaciones escaladas
- Visualización del historial completo de cada conversación
- Interfaz para responder mensajes
- Filtros por estado (pendientes, en progreso, resueltas)
- Marcado de conversaciones como resueltas
- Contador de conversaciones pendientes

**Capturas de pantalla:**
```
[Inbox Dashboard - Community Manager]
┌────────────────────────────────────────────────────────┐
│ MAGIARS | Inbox                    [🔔3] [👤Admin]     │
├────────────────────────────────────────────────────────┤
│                                                        │
│ Conversaciones Escaladas (3)                          │
│                                                        │
│ ┌────────────────────────────────────────────────┐   │
│ │ 👤 Usuario #1234            Facebook            │   │
│ │ "Tengo un problema con..."                     │   │
│ │ ⏰ Hace 5 minutos          [Ver] [Resolver]     │   │
│ └────────────────────────────────────────────────┘   │
│                                                        │
│ ┌────────────────────────────────────────────────┐   │
│ │ 👤 Usuario #5678            Instagram           │   │
│ │ "¿Cuándo llega mi pedido?"                     │   │
│ │ ⏰ Hace 15 minutos         [Ver] [Resolver]     │   │
│ └────────────────────────────────────────────────┘   │
│                                                        │
└────────────────────────────────────────────────────────┘
```

**3. Configuración de Integraciones (HU-05F - En Progreso)**

El componente `Integrations.jsx` permite:

- Configurar tokens de acceso para Facebook, Instagram y Twitter
- Validación de credenciales al guardar
- Indicador visual del estado de conexión por plataforma
- Campos para configurar webhooks
- Almacenamiento seguro de credenciales

**Capturas de pantalla:**
```
[Configuración de Integraciones]
┌────────────────────────────────────────────────────────┐
│ MAGIARS | Integraciones                                │
├────────────────────────────────────────────────────────┤
│                                                        │
│ ┌────────────────────────────────────────────────┐   │
│ │ 📘 Facebook                        ✅ Conectado │   │
│ │                                                │   │
│ │ App ID: ****************                      │   │
│ │ App Secret: ****************                  │   │
│ │ Token: ********************************       │   │
│ │ Webhook: https://magiars.app/webhook/fb      │   │
│ │                                    [Guardar]  │   │
│ └────────────────────────────────────────────────┘   │
│                                                        │
│ ┌────────────────────────────────────────────────┐   │
│ │ 📷 Instagram                    ⚠️ Configurar  │   │
│ │                                                │   │
│ │ [Configurar Instagram]