# Radar-de-tendencias-para-universidades-LATAM
Sistema automático de inteligencia de tendencias para educación superior LATAM
Automatiza un pequeño pipeline de *futuring*:

1. **Busca** señales con la API de **Tavily** (3 consultas específicas).
2. **Analiza** los resultados con **Claude** (`claude-sonnet-4-6`): filtra lo
   mainstream, clasifica por horizonte **H1 / H2 / H3** y genera un briefing
   con **máximo 5 señales** rankeadas del 1 al 10.
3. **Publica** el briefing como una nueva página en **Notion**, bajo la página
   padre que indiques.

Cada señal del briefing incluye: `SEÑAL`, `SCORE`, `HORIZONTE`,
`QUÉ ESTÁ PASANDO`, `POR QUÉ ME IMPORTA`, `PREGUNTA ESTRATÉGICA` y `FUENTES`.

---

## Requisitos

- Python 3.10 o superior
- Cuentas: Tavily, Claude, Notion

## Instalación

```bash
# 1. (Opcional pero recomendado) crear un entorno virtual
python3 -m venv .venv
source .venv/bin/activate

# 2. Instalar dependencias
pip install anthropic requests python-dotenv
```

## Configuración

```bash
# Copia la plantilla y completa tus claves
cp .env.example .env
```

Edita `.env`:

| Variable            | Dónde obtenerla                                                        |
| ------------------- | ---------------------------------------------------------------------- |
| `TAVILY_API_KEY`    | https://app.tavily.com → *API Keys* (comienza con `tvly-`)             |
| `ANTHROPIC_API_KEY` | https://console.anthropic.com → *API Keys* (comienza con `sk-ant-`)    |
| `NOTION_TOKEN`      | https://www.notion.so/my-integrations → *New integration* (`secret_…`) |
| `NOTION_PAGE_ID`    | Los 32 caracteres del ID en la URL de la página padre                  |

### Dar acceso a Notion (paso clave)

La integración solo puede escribir en páginas que le hayas compartido:

1. Abre la **página padre** en Notion.
2. Menú `•••` (arriba a la derecha) → **Connections / Conexiones** → añade tu
   integración.
3. Copia el ID de la página desde su URL. Por ejemplo, en
   `https://www.notion.so/Mi-Radar-8a1b2c3d4e5f6071829304a5b6c7d8e9`
   el `NOTION_PAGE_ID` es `8a1b2c3d4e5f6071829304a5b6c7d8e9`.

## Uso

```bash
python tendencias.py
```

La salida en consola muestra el progreso de cada paso, imprime el briefing
generado y, al final, la URL de la página creada en Notion.

## Notas

- El modelo usado es `claude-sonnet-4-6` con *adaptive thinking* activado.
- Notion limita cada bloque de texto a 2000 caracteres y a 100 bloques por
  creación de página; el script trocea y recorta automáticamente.
- Si falta alguna variable en `.env`, el script indica cuáles y se detiene.

## Automatización (opcional)

Para ejecutarlo, por ejemplo, cada lunes a las 8:00 con `cron`:

```cron
0 8 * * 1 cd /ruta/al/proyecto && /ruta/al/.venv/bin/python tendencias.py >> tendencias.log 2>&1
```
