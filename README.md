# Radar de tendencias para educación superior y aprendizaje en LATAM

Sistema automatizado que cada semana busca señales sobre aprendizaje, empleabilidad e IA en educación, las filtra y prioriza con IA, y publica un briefing listo para tomar decisiones.

Lo diseñé y construí yo, sin equipo dedicado y con herramientas gratuitas o de bajo costo.

> Este repositorio es una presentación del proyecto. El código fuente es privado.

---

## El problema

Quien toma decisiones en educación recibe demasiada información y poca señal. Las noticias sobre IA y aprendizaje se repiten, llegan tarde a LATAM o no tienen datos detrás. Revisar todo a mano cada semana no es sostenible para una persona ni para un equipo pequeño.

Necesitaba un sistema que:
- separe lo que es una señal real de lo que es ruido,
- la conecte con decisiones concretas, y
- funcione solo, sin que yo tenga que acordarme de correrlo.

## Qué hace

Cada lunes por la mañana aparece en Notion un briefing con las señales de la semana, organizadas por carril temático. Cada señal trae:

- **Score de 1 a 10** según impacto, capacidad de acción y evidencia de demanda.
- **Horizonte:** H1 (menos de 6 meses), H2 (6 a 18 meses) o H3 (18 meses a 3 años).
- **Tipo:** Oportunidad, Amenaza o Vigilancia.
- **Geografía:** LATAM, con prioridad en Perú, o señal adelantada de otra región que puede llegar a la región.
- **Una acción concreta:** qué hacer, quién y para cuándo.
- **Fuente verificable.** Si una señal no tiene fuente, se descarta.

Las señales descartadas quedan en una sección aparte al final, para revisar el criterio y afinar el sistema.

## Carriles que monitorea

1. **Desarrollo profesional y empleabilidad:** brechas que sienten los profesionales, qué pagan para cerrarlas y qué hacen las empresas (reskilling, contratación por habilidades).
2. **IA, analítica y educación a distancia** en universidades, institutos y áreas de L&D corporativo.
3. **Inversión en startups educativas:** rondas, adquisiciones, cierres y pivotes.
4. **Rol docente e IA:** qué tareas cambian, dónde hay resistencia y qué brechas faltan cerrar.
5. **Personalización del aprendizaje con IA**, exigiendo evidencia de resultados.

## Cómo funciona

```
Búsqueda (Tavily)  →  Filtro y análisis (Claude)  →  Briefing (Notion)
         ↑                                                   │
   GitHub Actions (cada lunes)              Historial de señales (Notion)
```

1. **Búsqueda:** consultas separadas por carril con la API de Tavily. Filtro redes sociales y limito los resultados por búsqueda para controlar el costo.
2. **Filtro y decisión:** Claude aplica un protocolo de pasos: asignar a un carril, descartar lo mainstream o sin datos, exigir al menos un indicador concreto (lanzamiento, inversión, regulación o cifras de adopción), agrupar patrones, asignar horizonte, puntuar y clasificar. Las cifras se verifican en código contra el texto de la fuente.
3. **Publicación:** el script arma el briefing y lo publica como página de Notion.
4. **Historial:** las señales se guardan en una base de datos de Notion con columnas para mis correcciones (score, tipo y horizonte final, estado de la acción). Sirve para ver tendencias en el tiempo y evitar repetir señales de semanas anteriores.

## Stack

| Componente | Herramienta |
|---|---|
| Búsqueda web | Tavily API (plan gratuito) |
| Análisis y redacción | Claude API (Anthropic) |
| Automatización | GitHub Actions (cron semanal) |
| Publicación e historial | Notion API |
| Lenguaje | Python |

## Decisiones de diseño

- **Un carril, una configuración.** Cada tema tiene sus propias consultas y criterios. Cuando mezclé temas en un solo briefing, el scoring dejó de ser comparable.
- **Evidencia antes que volumen.** Prefiero 3 señales con fuente y dato a 10 titulares. La regla de "sin fuente verificable, se descarta" está en el prompt y en el código.
- **La decisión final es humana.** El sistema propone; yo corrijo en el historial, y esas correcciones sirven para ajustar los criterios.
- **Costo bajo.** Elegí herramientas con plan gratuito y ajusté el volumen de búsqueda para que cada corrida sea barata.

## Evolución

- **v1:** radar con 3 temas para monitorear prioridades estratégicas de una institución de educación superior: IA en programas académicos, credenciales alternativas y expansión regional.
- **v2:** 5 carriles orientados a tres usos: una startup de desarrollo de carrera, consultoría en estrategia de aprendizaje y contenido para LinkedIn. Agregué el historial de señales, la sección de descartadas y la verificación de cifras.
- **Próximo paso:** estoy rediseñando el sistema para mejorar la calidad de las fuentes y la forma de presentar el briefing.

## Contacto

Miluska Bellido. Estrategia de aprendizaje y analítica del aprendizaje.

[LinkedIn](https://www.linkedin.com/in/miluska-bellido/)
