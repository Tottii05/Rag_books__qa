# RAG sobre «Don Quijote»

[Read in English](README.md)

Sistema de preguntas y respuestas sobre *Don Quijote de la Mancha*, utilizando el texto en español de Project Gutenberg (ebook #2000).

El usuario formula una pregunta, el sistema recupera los fragmentos más relevantes del libro mediante búsqueda semántica y un modelo de lenguaje genera una respuesta basada en el contexto recuperado, incluyendo referencias a los capítulos.

El prompt del sistema instruye al modelo para que responda únicamente con la información de los fragmentos proporcionados y que indique cuando no encuentra la respuesta en ellos. Esta instrucción ayuda a limitar las respuestas no fundamentadas, aunque no garantiza que el modelo nunca genere información incorrecta.

El proyecto incluye un sistema de evaluación para analizar tanto la recuperación de información como el comportamiento de las respuestas, incluyendo sus fallos.

![Captura de la aplicación](docs/app.png)

## Cómo funciona

```mermaid
flowchart TD
    A[Pregunta del usuario] --> B[Traducción al español]
    B --> C[Búsqueda semántica en Pinecone]
    C --> D[Recuperación de top-k fragmentos]
    D --> E[Construcción del contexto y prompt]
    E --> F[LLM mediante API compatible con OpenAI]
    F --> G[Respuesta con referencias a capítulos]
    D --> H[Fragmentos recuperados]
    G --> I[Interfaz Streamlit]
    H --> I
```

### 1. Preparación del corpus

Archivo: `src/corpus.py`

- Carga el texto plano de *Don Quijote*.
- Elimina la cabecera y el pie de Project Gutenberg, además de los textos preliminares.
- Divide el contenido en 126 capítulos: 52 de la primera parte y 74 de la segunda.
- Asocia metadatos a cada capítulo: parte, número, título y referencia para las citas.

Las referencias tienen un formato como `Parte I, capítulo VIII`.

### 2. Fragmentación del texto

Archivo: `src/chunking.py`

El texto de cada capítulo se divide en fragmentos basados en frases.

Configuración:
- Tamaño objetivo: 1.000 caracteres.
- Solapamiento objetivo: 200 caracteres.
- Los fragmentos no cruzan los límites entre capítulos.
- Se reutilizan frases completas para construir el solapamiento.
- Las frases excepcionalmente largas se dividen por cláusulas y, si es necesario, por espacios.

Resultado del corpus procesado:

| Métrica | Resultado |
|---|---:|
| Capítulos | 126 |
| Fragmentos | 2.661 |
| Longitud media | 823 caracteres |
| Tamaño objetivo | 1.000 caracteres |
| Solapamiento objetivo | 200 caracteres |

El tamaño real puede variar porque la fragmentación intenta conservar las frases completas.

### 3. Indexación y embeddings

Archivo: `src/indexing.py`

Los fragmentos se almacenan en Pinecone utilizando embeddings integrados.

- Modelo de embeddings: `llama-text-embed-v2`.
- Índice utilizado: `quijote-qa`.
- Namespace: `quijote-es`.
- Tamaño de lote: 96 registros.

La indexación utiliza el campo `chunk_text` para que Pinecone genere los embeddings y almacena metadatos como el identificador, la referencia del capítulo, el título y la parte del libro.

El proceso incorpora pausas entre lotes para controlar el consumo estimado de tokens por minuto. La estimación utiliza aproximadamente 4 caracteres por token, por lo que no representa un conteo exacto del tokenizer.

También incluye:
- Modo `--dry-run` para revisar la fragmentación sin subir datos.
- Reintentos con espera exponencial ante errores recuperables.
- Aborto ante errores HTTP 4xx distintos de 429.
- Comprobación posterior del número de registros indexados.

### 4. Recuperación semántica

Archivo: `src/retrieval.py`

La pregunta se utiliza como entrada para la búsqueda semántica de Pinecone.

El sistema recupera los `top_k` fragmentos más similares y devuelve:
- Identificador del fragmento.
- Puntuación de similitud proporcionada por Pinecone.
- Texto recuperado.
- Título del capítulo.
- Referencia bibliográfica del capítulo.

El valor predeterminado de `top_k` es 5.

### 5. Traducción y generación de respuestas

Archivos: `src/llm.py` y `src/rag.py`

El sistema utiliza una API compatible con OpenAI para comunicarse con el modelo de lenguaje.

El flujo implementado es:

1. Recibe la pregunta original.
2. Intenta traducirla al español para mejorar la recuperación en el corpus.
3. Si la traducción falla, utiliza la pregunta original.
4. Recupera los fragmentos relevantes de Pinecone.
5. Construye el contexto con el texto recuperado y las referencias de los capítulos.
6. Envía la pregunta original y los fragmentos al LLM.
7. El prompt solicita responder en el idioma original de la pregunta y citar los capítulos utilizados.

La traducción se utiliza para la búsqueda, pero la generación recibe la pregunta original. De este modo, se intenta conservar el idioma de respuesta del usuario.

Si no se recupera ningún fragmento, el sistema devuelve un mensaje indicando que no ha encontrado contenido relacionado y evita realizar una llamada innecesaria al LLM.

**Importante:** las instrucciones del prompt orientan el comportamiento del modelo, pero no constituyen una validación automática de la veracidad de cada afirmación generada.

### 6. Interfaz de usuario

Archivo: `app.py`

La aplicación está desarrollada con Streamlit e incluye:

- Interfaz de chat.
- Preguntas de ejemplo.
- Control para seleccionar `top_k` entre 3 y 8.
- Visualización de los fragmentos recuperados.
- Visualización de la consulta utilizada para la búsqueda cuando se ha aplicado traducción.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Python 3.10+ | Lenguaje principal |
| Pinecone | Almacenamiento y recuperación vectorial |
| `llama-text-embed-v2` | Embeddings integrados de Pinecone |
| Groq | Proveedor LLM utilizado en los experimentos |
| `openai/gpt-oss-120b` | Modelo utilizado en la evaluación de respuestas |
| OpenAI Python SDK | Cliente para APIs compatibles con OpenAI |
| Streamlit | Interfaz de usuario |
| pytest | Tests automatizados |

El cliente permite utilizar otros endpoints compatibles con OpenAI, incluido Ollama mediante su API compatible.

## Estructura del proyecto

```text
Rag_books__qa/
├── src/
│   ├── corpus.py        # Carga y limpieza del libro
│   ├── chunking.py      # Fragmentación por frases
│   ├── indexing.py      # Embeddings y subida a Pinecone
│   ├── retrieval.py     # Recuperación semántica
│   ├── llm.py           # Cliente LLM, prompts y traducción
│   └── rag.py           # Pipeline principal y CLI
├── eval/
│   ├── questions.json
│   ├── check_questions.py
│   ├── run_eval.py
│   ├── run_answers.py
│   └── results_*.json
├── tests/
├── docs/
│   └── app.png
├── app.py
├── .env.example
├── requirements.txt
└── requirements_dev.txt
```

## Puesta en marcha

### Requisitos

- Python 3.10 o superior.
- Una cuenta y una API key de Pinecone.
- Una API key de un proveedor de LLM compatible con OpenAI, o una instancia local de Ollama.
- Conexión a Internet para descargar el corpus y utilizar los servicios externos.

### 1. Clonar el repositorio

```bash
git clone https://github.com/Tottii05/Rag_books__qa.git
cd Rag_books__qa
```

### 2. Crear un entorno virtual

```bash
python -m venv .venv
```

Activación en Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Activación en macOS o Linux:

```bash
source .venv/bin/activate
```

### 3. Instalar dependencias

```bash
python -m pip install -r requirements.txt
```

Para instalar también las dependencias de desarrollo:

```bash
python -m pip install -r requirements_dev.txt
```

### 4. Configurar las variables de entorno

Crea un archivo `.env` a partir de `.env.example`.

En Windows:

```powershell
Copy-Item .env.example .env
```

En macOS o Linux:

```bash
cp .env.example .env
```

Configura las variables:

| Variable | Descripción |
|---|---|
| `PINECONE_API_KEY` | Clave de API de Pinecone |
| `PINECONE_INDEX` | Nombre del índice de Pinecone: `quijote-qa` |
| `LLM_BASE_URL` | URL base de la API compatible con OpenAI |
| `LLM_API_KEY` | Clave del proveedor del LLM |
| `LLM_MODEL` | Identificador del modelo de lenguaje |

Ejemplo con Groq:

```env
PINECONE_API_KEY=tu-clave-de-pinecone
PINECONE_INDEX=quijote-qa

LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_API_KEY=tu-clave-de-groq
LLM_MODEL=openai/gpt-oss-120b
```

**Importante:** mantén `PINECONE_INDEX=quijote-qa` en el archivo `.env`. El indexador y el módulo de recuperación tienen valores predeterminados diferentes cuando esta variable no está definida. Configurarla explícitamente garantiza que ambos utilicen el mismo índice.

El archivo `.env` está excluido del repositorio mediante `.gitignore`. No publiques tus claves API.

También puedes configurar Ollama en lugar de Groq, utilizando su endpoint compatible con OpenAI y un modelo disponible localmente.

### 5. Descargar el corpus

El texto de *Don Quijote* no está incluido en el repositorio.

Descarga la edición de texto plano de Project Gutenberg, ebook #2000, y guárdala en:

```text
data/quijote.txt
```

La carpeta `data/` está excluida del repositorio.

### 6. Indexar el corpus

Primero puedes revisar el proceso de fragmentación sin realizar llamadas a APIs:

```bash
python -m src.indexing --dry-run
```

Después, genera los embeddings y sube los fragmentos a Pinecone:

```bash
python -m src.indexing
```

Este proceso debe ejecutarse cuando se quiera crear o actualizar el índice con el corpus.

### 7. Ejecutar el sistema

Consulta desde la terminal:

```bash
python -m src.rag "¿Cómo se llama el caballo de don Quijote?"
```

Inicia la interfaz web:

```bash
python -m streamlit run app.py
```

## Evaluación

Se creó un conjunto de 30 preguntas para evaluar el comportamiento del sistema:

- 17 preguntas en español.
- 5 preguntas sobre temas que no aparecen en el libro.
- 8 preguntas en otros idiomas: 3 en catalán, 3 en inglés y 2 en ruso.

Las preguntas respondibles están etiquetadas con los capítulos donde se encuentra la información esperada.

Las etiquetas se realizan a nivel de capítulo, no de fragmento. Por tanto, las métricas deben interpretarse como resultados orientativos de un conjunto pequeño, no como benchmarks generales.

### Recuperación

Se utilizan dos métricas:

- **Hit@k:** indica si aparece algún fragmento perteneciente a un capítulo esperado entre los primeros k resultados.
- **MRR:** media del inverso de la posición del primer resultado perteneciente a un capítulo esperado.

| Grupo | n | Hit@3 | Hit@5 | Hit@8 | MRR |
|---|---:|---:|---:|---:|---:|
| Español | 17 | 0.76 | 0.88 | 0.94 | 0.73 |
| Catalán original | 3 | 0.33 | 0.33 | 0.33 | 0.33 |
| Catalán traducido | 3 | 0.67 | 0.67 | 0.67 | 0.67 |
| Inglés original | 3 | 1.00 | 1.00 | 1.00 | 0.78 |
| Inglés traducido | 3 | 1.00 | 1.00 | 1.00 | 1.00 |
| Ruso original | 2 | 0.50 | 0.50 | 0.50 | 0.50 |
| Ruso traducido | 2 | 1.00 | 1.00 | 1.00 | 1.00 |

En las 8 preguntas que no estaban en español, la traducción de la consulta al español mejoró:

- Hit@3: de 5/8 a 7/8.
- MRR: aproximadamente de 0.54 a 0.88.

Estos resultados sugieren una mejora en este conjunto de preguntas, aunque el tamaño reducido de la muestra no permite extraer conclusiones generales.

Una de las preguntas en español que no recuperó el capítulo esperado entre los ocho primeros trataba sobre la revisión de la biblioteca de don Quijote por el cura y el barbero. El mejor fragmento del capítulo correcto apareció en la posición 12.

### Evaluación de respuestas

La evaluación de generación se ejecutó con:

- Modelo: `openai/gpt-oss-120b`.
- Temperatura: 0.
- Configuración base: `top_k=5`.

Se utilizaron los siguientes indicadores:

- **Rechazo fuera de ámbito:** preguntas no relacionadas con el contenido del libro en las que el modelo indica que no encuentra la respuesta en los fragmentos.
- **Falsos rechazos:** preguntas respondibles en las que el modelo rechaza responder.
- **Capítulo esperado citado:** respuestas que citan alguno de los capítulos etiquetados como esperados.
- **Palabra clave:** presencia de al menos una palabra clave esperada, únicamente en las preguntas que tienen palabras clave definidas.

| Configuración | Rechazo fuera de ámbito | Falsos rechazos | Capítulo esperado citado | Palabra clave |
|---|---:|---:|---:|---:|
| Línea base (`top_k=5`) | 5/5 | 3/25 | 19/25 | 6/7 |
| `top_k=8` | 5/5 | 4/25 | 18/25 | 6/7 |
| Título del capítulo añadido al contexto | 5/5 | 2/25 | 19/25 | 6/7 |

La ejecución con `top_k=8` utilizó temperatura 0.2. La ejecución con `top_k=5` a esa misma temperatura produjo los mismos tres falsos rechazos que la configuración base.

### Experimentos que no mejoraron el sistema

**Aumentar el contexto de `top_k=5` a `top_k=8`:**

No produjo una mejora. Se observó un falso rechazo adicional y una cita correcta menos. La diferencia es pequeña y no permite atribuir causalidad con seguridad.

**Utilizar un prompt más permisivo:**

Se probó una instrucción que permitía responder cuando los fragmentos fueran parcialmente relevantes. En la pregunta sobre la penitencia en Sierra Morena el modelo continuó rechazando responder, incluso al proporcionarle manualmente los fragmentos relevantes. No se realizó una evaluación completa con este prompt.

**Añadir el título del capítulo al contexto:**

Redujo un falso rechazo en la pregunta sobre Sierra Morena, pero provocó una atribución incorrecta relacionada con Amadís de Gaula. El resultado global no justificó adoptar este cambio.

## Limitaciones

- **Tamaño de la evaluación:** 30 preguntas constituyen una muestra pequeña y no permiten generalizar los resultados.
- **Etiquetas por capítulo:** recuperar un fragmento del capítulo esperado cuenta como acierto aunque el fragmento concreto no contenga la respuesta.
- **Métricas automáticas:** las métricas de respuestas comprueban rechazos, citas y palabras clave. No verifican completamente la corrección factual de cada respuesta.
- **Evaluación manual incompleta:** no se revisaron manualmente las 25 respuestas respondibles, por lo que no se presenta un porcentaje de respuestas correctas.
- **Preguntas fuera de ámbito sencillas:** las preguntas no relacionadas con el libro utilizadas en la evaluación son relativamente fáciles de identificar.
- **Errores de recuperación:** algunas respuestas pueden quedar fuera de los primeros resultados recuperados.
- **Dependencia del modelo de embeddings:** las consultas en catalán mostraron peores resultados que las consultas traducidas al español.
- **Alucinaciones:** las instrucciones del prompt reducen el riesgo de respuestas no fundamentadas, pero no lo eliminan.
- **No determinismo:** incluso con temperatura 0, la redacción de las respuestas puede variar entre ejecuciones.
- **Límites de API:** el uso de proveedores externos está sujeto a sus cuotas y límites de consumo.

## Tests

El proyecto incluye 19 tests automatizados con pytest.

Cubren principalmente:

- Carga y limpieza del corpus.
- Eliminación de la cabecera y el pie de Gutenberg.
- Tratamiento de los preliminares.
- Numeración de capítulos y números romanos.
- Saltos de línea de Windows.
- Fragmentación y límites de tamaño.
- Solapamiento entre fragmentos.
- Conservación de frases y metadatos.
- Separación correcta entre capítulos.

Los tests utilizan textos sintéticos y no necesitan claves API. Un test adicional comprueba el corpus real cuando `data/quijote.txt` está disponible.

Ejecutar:

```bash
python -m pytest -q
```

## Ejecutar las evaluaciones

Comprobar las preguntas y los capítulos esperados:

```bash
python -m eval.check_questions
```

Evaluar la recuperación:

```bash
python -m eval.run_eval
```

Evaluar las respuestas generadas:

```bash
python -m eval.run_answers
```

El script de evaluación de respuestas admite opciones como `--top-k 8`, `--ids q08 q15` y `--limit 3`.

## Datos y licencia

El texto de *Don Quijote de la Mancha* utilizado en este proyecto procede de Project Gutenberg, ebook #2000, y pertenece al dominio público.

El texto original no se redistribuye en este repositorio.

