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