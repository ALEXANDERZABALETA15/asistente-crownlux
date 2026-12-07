# Asistente de atención al cliente CROWNLUX

Chatbot en Python que responde preguntas de clientes de CROWNLUX, una tienda colombiana de gorras premium, usando un modelo de lenguaje a través de la API de Groq.

## Qué hace
- Responde sobre envíos, pagos, precios y cambios usando solo la información de la tienda.
- Mantiene el historial de la conversación.
- Si no tiene un dato, no lo inventa y dirige al cliente al WhatsApp.
- Rechaza con amabilidad los temas que no son de CROWNLUX.

## Tecnologías
- Python
- API de Groq (modelo openai/gpt-oss-20b)
- python-dotenv para guardar la clave fuera del código

## Cómo ejecutarlo
1. Clona el repositorio y entra a la carpeta.
2. Crea y activa un entorno virtual: `python -m venv venv` y luego `venv\Scripts\activate`
3. Instala las dependencias: `pip install -r requirements.txt`
4. Crea un archivo `.env` con la línea `GROQ_API_KEY=tu_clave` (puedes sacar una gratis en console.groq.com)
5. Ejecuta `python main.py`

## Qué aprendí
## Qué aprendí

- **System prompt:** son las instrucciones que le doy al modelo antes de que hable con el cliente. Define quién es (asistente de CROWNLUX), cómo responde (amable, corto, en español), de qué puede hablar y qué hacer cuando no sabe algo. Sin él, el modelo se presentaba como ChatGPT y respondía cualquier cosa, como la capital de España.

- **Alucinación:** es cuando el modelo inventa información que suena creíble pero no tiene de dónde sacar. La detecté probando preguntas fuera de los datos de la tienda: el bot afirmó cosas que yo nunca le di, como que había una política de "no reembolsos". La corregí dándole los datos reales de la tienda, una regla de usar solo esa información y una instrucción de qué hacer cuando no sabe (pasar al asesor por WhatsApp), y volví a probar.

- **Historial de la conversación:** el modelo no tiene memoria propia, cada llamada es independiente. Para que "recuerde", guardo todos los mensajes en una lista y la envío completa en cada llamada, con las preguntas del usuario y las respuestas del assistant. Por eso, cuando pregunté "¿cuánto tiempo tengo para reclamar?", el bot entendió que hablaba de la gorra rayada.

## Próximos pasos
- Conectar el catálogo real de CROWNLUX para que responda con datos actualizados (RAG).