# Sistemas Adaptativos - PIA
## Entrenando un pequeño modelo de lenguaje

El modelo de que estamos entrenando es el pequeño modelo destilado de lenguaje: `distilgpt2`.

Este modelo solo tiene un basico conocimiento del ingles, por lo que, si queremos hacerle un ajuste fino para que tenga conocimientos en temas relacionados al futbol, primero necesitaremos enseñarle el idioma español.

Dividiremos este proyectos en tres pasos:

1. Entrenamiento del modelo y tokenizador en idioma español.
2. Entrenamiento del modelo en el tema especifico seleccionado.
3. Ajuste fino con interacciones generadas por los estudiantes.

## Entorno de ejecución

Nvidia RTX 3060  
CUDA 13.0  
Python 3.12.12  

*Librerias utilizadas:* [requirements.txt](./requirements.txt)

## Estructura requerida

Dentro de las variables de entorno del archivo `.env` solo es requerido tu token de HuggingFace `HF_TOKEN`.

Las carpetas `data/` y `models/` pueden contener archivos demasiado pesados, es por eso que son ignorados en git.

```
data/
    clean/
    raw/
models/
    modelo_español/
    modelo_topic/
    modelo_finetuned/
notebooks/
    1. language_training.ipynb
    2. topic_training.ipynb
    3. request_finetuning.ipynb
.env
.env.example
.gitignore
requirements.txt
README.md
```