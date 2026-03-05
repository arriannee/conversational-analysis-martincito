# Análisis conversacional

Análisis de datos sobre conversaciones de WhatsApp e Instagram: preprocesamiento, visualizaciones y estadísticas (mensajes por fecha, por autor, palabras más usadas, emojis, etc.).

## Requisitos

- Python ≥ 3.8
- Dependencias en `requirements.txt`

```bash
pip install -r requirements.txt
```

## Datos

**Los archivos de datos no están incluidos en el repositorio por privacidad (ojalá nunca lean las atrocidades que me dice Martincito a veces).**

Para reproducir el análisis:

1. Exporta tus propias conversaciones de **WhatsApp** y **Instagram** (según las opciones de exportación de cada app).
2. Coloca los archivos en `data/raw/`:
   - WhatsApp: archivo de texto (por ejemplo `_chat.txt`) dentro de una carpeta, p. ej. `data/raw/wsp/`.
   - Instagram: archivos HTML de mensajes (p. ej. `message_1.html`, `message_2.html`) dentro de una carpeta, p. ej. `data/raw/ig/`.

El notebook en `src/conversational-analysis.ipynb` describe los formatos esperados y el preprocesamiento.

## Estructura del proyecto

- `src/conversational-analysis.ipynb` — Notebook con todo el análisis (exploración, preprocesamiento, gráficos).
- `requirements.txt` — Dependencias de Python.

## Agradecimientos
Feliz cumpleaños Martín Meza, espero que hayas tenido un buen cumpleaños.
