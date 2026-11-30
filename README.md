# practica4_llm_ia

Sesión práctica con modelos de lenguaje y redes preentrenadas.

## Cómo ejecutarlo

Hace falta Python 3.10, 3.11 o 3.12. Este entorno está creado con Python 3.10.

### En este ordenador

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name rnas-preentrenadas --display-name "Python (rnas preentrenadas)"
```

Abre el cuaderno y elige el kernel **Python (rnas preentrenadas)**. La primera ejecución descarga los modelos en `~/.cache/huggingface`. Conviene tener al menos 8 GB libres.

### En Google Colab

1. Sube el cuaderno.
2. Ejecuta las celdas en orden. La primera instala las librerías y deja el torch que ya trae Colab. No instales `requirements.txt` en Colab: sustituiría el torch con GPU.
3. Si en esa sesión ya se había importado `transformers` 5, reinicia el entorno y vuelve a ejecutar desde el principio.
4. Para generar imágenes o texto largo, elige una GPU si hay alguna libre. El resto de las tareas termina en CPU.

Los dos cuadernos comparten estos pasos:

- `rnas_preentrenadas.ipynb`
- `mpt-7b-large-language-model.ipynb`
