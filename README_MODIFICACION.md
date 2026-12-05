# Modificación: comfyui-minimax para videos largos (MiniMax H3)

## Añadido 2026-12-05: RefPacks OBVPM Timeline + TEMPLATE_URL del fork

Ricardo quiere el fork como template completo, para que al desplegar ya tenga todo. Añadido en local, SIN subir a GitHub todavía (la subida se hará por SSH desde su PC, como la vez anterior). Ojo: el tarball `comfyui-minimax-longvideo.tar.gz` de la ronda anterior está desactualizado (no trae este workflow ni el cambio de `start_script.sh`); hay que regenerarlo antes de subir.

### Workflow nuevo

- `workflows/MiniMax H3/Long Video/MiniMax H3 - RefPacks OBVPM Timeline.json` — oficial de TheBeast-Spec/minimax-h3-refpacks-obvpm-comfyui, commit `385e039` (2026-12-02), archivo `workflows/MiniMax_H3_RefPacks_OBVPM_Timeline.json`, 122 nodos + 8 subgrafos, 125 links, todos resuelven. Es SOLO un workflow, sin código de nodos propio. Entrada de catálogo `minimax-h3-refpacks-obvpm-timeline`, difficulty Advanced. Total: 21 workflows publicados.

### Nodos nuevos en el Dockerfile (6, todos verificados por API de GitHub, HTTP 200)

- `https://github.com/BExplains/ComfyUI-RefPacks.git` (RefPacks 1.2.0; tiene `requirements.txt`: solo `safetensors>=0.4.3`, ya en la base; sin `install.py`)
- `https://github.com/BExplains/ComfyUI-MiniMax-H3-RefPacks.git` (1.1.2; igual: solo `safetensors>=0.4.3`, sin `install.py`)
- `https://github.com/chanon/comfyui-obvpm.git` (OBVPM 0.2.17; sin `requirements.txt` ni `install.py`)
- `https://github.com/chanon/comfyui-obvpm-timeline.git` (OBVPM Timeline 0.1.4; sin `requirements.txt` ni `install.py`)
- `https://github.com/larryvrh/ComfyUI-MiniMax-H3-Turbo.git` (MiniMax-H3-Turbo 1.2.3, opcional; sin `requirements.txt` ni `install.py`)
- `https://github.com/LBH-123-AI/Comfyui_Minimax_h3_latent_Upscaler.git` (latent upscaler; sin `requirements.txt` ni `install.py`)
- KJNodes, rgthree-comfy y ComfyUI-Spectrum-MiniMax-H3 YA estaban en el Dockerfile y NO se duplicaron. Los packs opcionales igual hay que instalarlos para que el grafo abra (lo avisa el README del workflow).

### Modelos nuevos en `src/models_registry.json` (5, URLs verificadas, HTTP 302 a CDN)

- `minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors` → `lightx2v/Minimax-h3-Turbo`, subdir `loras`
- `minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors` → `lightx2v/Minimax-h3-Turbo`, subdir `loras` (el preset `lightx2v` por defecto)
- `minimax_h3_turbo_v4_step600_ema_pruned_comfyui.safetensors` → `Halpak/MiniMax-H3-Turbo-Lora-ComfyUI`, subdir `loras` (preset `larryvrh`)
- `minimax_h3_video_vae_int8_convrot.safetensors` → `Comfy-Org/MiniMax-H3` (`vae/`), subdir `vae`
- `taomate_h3_3step_comfy.safetensors` → `Robert1212star/TaoMate-H3-3Step-ComfyUI`, subdir `loras` (preset `taomate 3 steps`; conversión no oficial del LoRA de TaoLiveAIGC, 2.48 GB)
- Ya estaban en el registro y NO se añadieron: `taeh3.safetensors`, `minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors`, `minimax_h3_video_vae_fp16.safetensors`, y todo el set base H3 (Ref2VA int8, Qwen3-VL NVFP4 AWQ, audio VAE).

### CAMBIO CRÍTICO: `src/start_script.sh` apunta al fork

- `TEMPLATE_URL` cambió de `https://github.com/Hearmeman24/comfyui-minimax.git` a `https://github.com/Irck113/comfyui-minimax.git`, con comentario en el archivo.
- Por qué: al arrancar el pod, ese script re-sincroniza el repo del template (`fetch` + hard reset a `origin/master`). Si apuntara a Hearmeman, borraría en cada arranque los workflows del fork (Long Video y RefPacks OBVPM Timeline) y los reemplazaría por los de upstream. Sin este cambio el template no serviría aunque la imagen se construyera desde el fork.
- No se tocó nada más de ese archivo.

### Verificación (2026-12-05)

- Validador de catálogo del CI (`catalog-contract.mjs`, ref `eabb1ce`, el que usa `.github/workflows/catalog-check.yml`): **"Validated 21 published workflows", exit 0**. Nota: el comando de validación local de `AGENTS.md` (paquete fijado en `066a327`) rechaza `body`/`settings`, campos que ya trae la base en 8f9a943 (16 entradas), así que ese pin está desactualizado; la versión del CI es la que vale.
- Validador de modelos (`tools/validate_models.py`): **pasa limpio, 36 entradas, 0 avisos** (medido hoy; la ronda anterior anotó 8 errores y 6 advertencias preexistentes en `template.json`, que hoy no aparecen).
- Workflow nuevo: JSON válido, 125 links resuelven, sin secretos en ningún archivo nuevo o modificado.
- `subir-long-video.sh`: ahora copia TODA la carpeta `workflows/MiniMax H3/Long Video/` (no solo los 2 archivos de antes) y además `src/start_script.sh`. Sintaxis verificada con `bash -n`.

### Riesgos abiertos (2026-12-05)

- **ComfyUI 0.47.0 vs 0.45.0:** el workflow se construyó en ComfyUI 0.47.0 (soporte H3 y subgrafos anidados) y la imagen base es 0.45.0. Puede que falten nodos o comportamientos de subgrafos; solo se sabrá al abrir el grafo en un pod.
- **Grafo limpio sin probar:** el autor avisa que el grafo limpio se revisó nodo a nodo contra el original, pero NO se ha corrido como generación fresca después de limpiar. Primera prueba: un clip corto con el preset `lightx2v` y un RefPack hecho a mano (el workflow no corre sin al menos un pack).
- Los 5 modelos nuevos suman descarga en el primer arranque (los dos turbo LoRA de lightx2v, el v4 de Halpak, el VAE int8 y el taomate de 2.48 GB); el taomate y el preset `larryvrh` son opcionales y no se usan con el preset por defecto.

## Estado anterior (2026-12-04)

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

## Cómo se publica (estado 2026-12-04 ~18:05)

1. Fork en GitHub a Irck113: **HECHO por Ricardo** (verificado: lectura de README.md en Irck113/comfyui-minimax funciona).
2. Rama `long-video`: **CREADA** desde master en `8f9a943a5e9a9632446eb4840a5e5d1bfb166533` (verificado: es el único branch además de master, y los blobs remotos de Dockerfile, catalog.json y src/models_registry.json coinciden con la base local; el workflow nuevo no existe aún en remoto: sin divergencias).
3. **SUBIDA BLOQUEADA — 403 en los dos caminos de escritura:**
   - `github push-files` (snapshot de los 7 archivos): `failed to create tree: POST https://api.github.com/repos/Irck113/comfyui-minimax/git/trees: 403 Resource not accessible by integration`.
   - `create_or_update_file` (contenidos, probado con `.github/workflows/build.yml`): `PUT https://api.github.com/repos/Irck113/comfyui-minimax/contents/.github/workflows/build.yml: 403 Resource not accessible by integration`.
   - La rama quedó intacta en `8f9a943` (verificado por list_commits después del fallo); no hay commit nuevo ni registro de sync que avanzar. La creación de la rama sí funcionó, así que la app ve el repo, pero no puede escribir archivos: **revisar en GitHub que el fork Irck113/comfyui-minimax esté seleccionado en la instalación de la App "Meta Muse AI"** (la tarjeta "Select repositories" del chat) y que la instalación tenga permiso de escritura de contenidos. Sin eso, la subida solo puede hacerla Ricardo a mano (paso 4).
4. Alternativa sin mí: clonar su fork, descomprimir `comfyui-minimax-longvideo.tar.gz` (copia completa del árbol, sin `.git`, 291 KB, en `~/workspace/`) encima del clon, y luego `git checkout -b long-video && git add -A && git commit -m "Add H3 Long Video workflows and GHCR build" && git push -u origin long-video`. Ojo: la rama `long-video` ya existe remota en `8f9a943`, así que basta con `git checkout long-video` en vez de crearla.
5. **Build: `build.yml` solo corre en push a `master` (más `workflow_dispatch` manual).** Un push a `long-video` NO dispara el build solo. Tras subir la rama hay que fusionarla a master (con aprobación de Ricardo) o disparar el workflow a mano sobre `long-video`. Activar Actions; `build.yml` construye y publica en GHCR.
6. Crear el template en RunPod apuntando a `ghcr.io/irck113/comfyui-minimax-longvideo:latest`.

### Subida manual (pasos exactos, porque el fork automático falló)

Error exacto del intento de fork con el conector GitHub (2026-12-04):
`failed to fork repository: POST https://api.github.com/repos/hearmeman24/comfyui-minimax/forks: 403 Resource not accessible by integration`.
El token de la integración no puede hacer fork (igual que antes con `create_repository`). Ese paso ya lo hizo Ricardo a mano.

## Pasos que faltan (fuera de mi alcance)

- Revisar que el fork esté seleccionado en la instalación de la App "Meta Muse AI" con permiso de escritura (la subida dio 403 en los dos caminos); o subir la rama a mano con el tarball (ver arriba).
- Tras subir la rama: fusionar a master con aprobación de Ricardo, o disparar el build a mano (`workflow_dispatch` sobre `long-video`); el push a `long-video` solo no dispara el build.
- Crear el template en RunPod: imagen `ghcr.io/irck113/comfyui-minimax-longvideo:latest`, **sin network volume**, container disk **80 GB**, `download_minimax_h3=true`, `HF_TOKEN` puesto.
- Probar un pod: verificar que H3 Long Video aparece en los workflows y que un clip corto corre.
- Descargar H3 Kitchen v1.1 desde Civitai estando logueado (ver arriba).
