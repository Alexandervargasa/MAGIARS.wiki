<html>
<body>
<!--StartFragment--><html><head></head><body><p>Claro, aquí está el documento completo en formato Markdown normal:</p>
<hr>
<h1>Entrega 2: Arquitectura</h1>
<p><strong>Proyecto:</strong> MAGIARS - Sistema de Asistencia Inteligente para Redes Sociales</p>
<hr>
<h2>Sección 1: Entrega2_Template_HistoriasUsuario y Cono de la Incertidumbre</h2>
<h3>Análisis del Backlog y Estimación</h3>
<p>El proyecto MAGIARS contempla las siguientes historias de usuario principales para el Sprint 2:</p>
<p><strong>Historias de Usuario del Sprint 2:</strong></p>

ID | Historia de Usuario | T-Shirt Size | Story Points | Business Uncertainty | Technical Complexity
-- | -- | -- | -- | -- | --
HU-03F | Escalar mi caso a un humano | M | 8 | Low | Medium
HU-06F | Entrenar nuevas respuestas y ajustar intenciones | L | 13 | Medium | High
HU-07F | Consultar métricas e informes | M | 8 | Low | Medium
HU-08F | Consultar preguntas frecuentes | S | 5 | Low | Low
HU-09F | Recibir notificación cuando mi caso fue respondido | S | 5 | Low | Low
HU-14F | Asignar permisos diferenciados a otros usuarios | M | 8 | Medium | Medium
HU-16F | Etiquetar conversaciones por tema | S | 5 | Low | Low
HU-20NF | Que el chatbot escale horizontalmente con la demanda | L | 13 | High | High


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