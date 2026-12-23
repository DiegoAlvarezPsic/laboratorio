# IA local con Ollama y Open WebUI
Fecha: 2026-12-22

## Objetivo
Usar un modelo de IA en mi laptop, sin enviar mis conversaciones a un servicio externo.

## Equipo
Acer Aspire A515-43, Ryzen 5 3500U, 16 GB de RAM, Windows.

## Qué instalé
- Ollama: ejecuta los modelos gemma3:4b y gemma3:1b.
- uv: instala y ejecuta Open WebUI con Python 3.11.
- Open WebUI: la interfaz web, en http://localhost:8080.

## Problema 1: el modelo se guardó en C: y no en D:
- Causa probable: Ollama se abrió sin tomar la variable OLLAMA_MODELS.
- Solución: cerré Ollama, moví los modelos con robocopy y lo abrí de nuevo.

## Problema 2: "gemma3:4b does not support tools"
- Causa: Open WebUI enviaba sus herramientas integradas y el modelo no las admite.
- Solución: desactivé Builtin Tools en la configuración del modelo.

## Prueba de velocidad
Pregunta: "Explica qué es el phishing en dos líneas"
- gemma3:4b: 3.99 tokens/s, 43.6 s en total.
- gemma3:1b: 5.92 tokens/s, 14.4 s en total.

Limitación: hice una sola prueba por modelo y Open WebUI seguía trabajando, así que los tiempos son aproximados.

## Prueba de calidad
Pedí 3 señales de phishing y la emoción que explota cada una. gemma3:4b respondió que los errores del correo explotan la desconfianza, pero la desconfianza protege a la víctima. El phishing suele explotar miedo, urgencia, codicia, curiosidad o confianza en la autoridad.

## Qué aprendí
- Después de cambiar una variable de entorno debo reiniciar el programa.
- Que un comando diga "success" no confirma que todo quedó donde yo quería.
- Con --host 127.0.0.1 solo mi laptop puede entrar a Open WebUI.
- Una IA puede sonar segura y equivocarse, hay que revisar lo que dice.

## Cómo iniciarlo
    uvx --python 3.11 open-webui@latest serve --host 127.0.0.1
