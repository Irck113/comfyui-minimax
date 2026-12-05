# Modificación: comfyui-minimax para videos largos (MiniMax H3)

Fork todavía no publicado. Trabajo local en `~/workspace/comfyui-minimax-longvideo/`, base Hearmeman24/comfyui-minimax @ `8f9a943`. Ricardo aprobó seguir el 2026-12-04.

## Qué cambió (hecho y verificado 2026-12-04)

- **Dockerfile:** añadido `https://github.com/ooizj/ComfyUI-H3-Long-Video.git` al loop RUN que clona custom nodes en `/ComfyUI/custom_nodes`, sin tocar los 6 packs existentes. Verificado: el pack no trae `requirements.txt` ni `install.py` (solo `pyproject.toml`), y no hay H3 Motion Context en la imagen que desinstalar.
- **Workflows nuevos** bajo `workflows/MiniMax H3/Long Video/`:
  - `H3 Long Video - Ref Prompt Builder.json` — oficial de ooizj (GitHub `example_workflows`, commit `514b983`), 6 nodos, 11 links. Fuente: `https://github.com/ooizj/ComfyUI-H3-Long-Video` (mismo archivo que en el zip v1.2 de Civitai 2993319).
  - `H3 Long Video - Simple.json` — DERIVADO del grafo oficial del Builder (mismos nodos menos el Builder, prompt como widget de texto, total 30 s / segmento 15 s), 5 nodos, 8 links. El archivo oficial de Civitai v1.1 exige login para descargarse y no se pudo bajar sin cuenta; este derivado está marcado como tal en el catálogo y se puede reemplazar por el oficial tal cual.
  - Ajuste en ambos: los valores internos del subgrafo "H3 Model Loader" referenciaban dos archivos que no existen (`MiniMax_H3_fl2va_pruned_int8_convrot.safetensors`, `Qwen3vl-32b-minimax-h3_int8_convrot.safetensors`); se alinearon a los modelos que el workflow realmente selecciona (Ref2VA int8 y Qwen3-VL NVFP4 AWQ). No cambia el comportamiento en ejecución (las entradas del subgrafo ya los sobreescribían).
- **`catalog.json`:** una entrada por workflow nuevo (`minimax-h3-long-video-ref-prompt-builder`, `minimax-h3-long-video-simple`), con `publishedAt` 2026-12-04T20:25:13Z, difficulty, inputs/outputs, notes y settings. Total: 20 workflows publicados.
- **`src/models_registry.json`:** añadido `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` (URL directa de Hugging Face `Comfy-Org/MiniMax-H3`, subdir `text_encoders`; verificado que existe). Era el único modelo del workflow Builder que faltaba en el registro.
- **`.github/workflows/build.yml`:** construye la imagen y la publica en GHCR como `ghcr.io/irck113/comfyui-minimax-longvideo:latest` (+ tag con sha). Sin secretos: las llaves se ponen al desplegar en RunPod, nunca en el repo ni en la imagen.

## Verificación (2026-12-04)

- Validador de catálogo del repo (el mismo de CI, `catalog-contract.mjs`): **"Validated 20 published workflows", exit 0**. Control negativo: sin una entrada, falla con exit 1 ("every workflow JSON must have exactly one catalogue entry").
- Validador de modelos (`validate_models.py`): **8 errores y 6 advertencias, exactamente los mismos que en el base 8f9a943 sin tocar** (grupos de intercambio Qwen/Boogu en `template.json`, preexistentes). Los workflows nuevos aportan 0 errores y 0 advertencias.
- Estructura de ambos workflows: todos los links resuelven, sin links colgando. API key del Prompt API vacía en los archivos.
- Sin secretos en ningún archivo nuevo o modificado (solo menciones en comentarios).

## Pendiente: H3 Kitchen FL2VA Video Extender (Civitai 3051372, v1.1)

NO incluido, por dos motivos verificados:
1. La descarga en Civitai exige estar logueado; los espejos (CivArchive, comfy.icu) remiten al mismo endpoint con login. Lo descarga Ricardo en 1 clic estando logueado: `https://civitai.com/models/3051372/h3-kitchen-or-fl2va-video-extender` (archivo `H3_Kitchen_v1.1.json`) y se suelta en `workflows/MiniMax H3/Long Video/`, añadiendo su entrada en `catalog.json` (el validador lo exige).
2. La v1.1 pide nodos que NO están en esta imagen: Crystools, Easy Use y Art Venture (además de rgthree, KJNodes y VideoHelperSuite, que sí están). Si se quiere hornear, hay que añadir esos 3 packs al Dockerfile y verificar el workflow antes.

## Tamaños — corrección de Ricardo (2026-12-04)

- Referencia: **disco de 80 GB** (contenedor o volumen). Los modelos caben en 80 GB: Ricardo ya rentó un volumen de 80 GB y funciona.
- Las estimaciones anteriores (~110 GB y 10–30 min de primer arranque, y 220 GB de disco) eran altas y quedan descartadas; no usarlas como referencia.
- Con `HF_TOKEN` (llave de Hugging Face) puesto en el template, la descarga de modelos es rápida.
- Ojo: en la ruta sin volumen, modelos y salidas comparten esos 80 GB; saca las salidas del pod para no llenarlo.
- Nota: 80 GB es la referencia para el set de vídeo H3 en int8 que usa Ricardo. Los descargables opcionales de imagen (MiniMax H3 Image, P-H3, Viggle) van aparte y suman.

## Trade-off sin network volume

- No se paga renta de volumen.
- A cambio, los modelos se re-descargan en cada arranque: el pod no persiste nada fuera del disco del contenedor.
- Workflows y plugins van horneados en la imagen, así que al entrar ya están.

## Cómo se publica (cuando se apruebe el fork)

1. Fork en GitHub a Irck113 y subir este trabajo (rama, no master directo).
2. Activar Actions; `build.yml` construye y publica en GHCR.
3. Crear el template en RunPod apuntando a `ghcr.io/irck113/comfyui-minimax-longvideo:latest`.

## Pasos que faltan (fuera de mi alcance)

- Fork en GitHub + activar Actions + subir la rama.
- Crear el template en RunPod: imagen `ghcr.io/irck113/comfyui-minimax-longvideo:latest`, **sin network volume**, container disk **80 GB**, `download_minimax_h3=true`, `HF_TOKEN` puesto.
- Probar un pod: verificar que H3 Long Video aparece en los workflows y que un clip corto corre.
- Descargar H3 Kitchen v1.1 desde Civitai estando logueado (ver arriba).
