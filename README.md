# Proyecto 3 — Predict Future Sales: API de predicción y web app

Producto para el equipo de negocio de 1C Company: un **API de predicción**
que estima las unidades que venderá cada par tienda-producto en noviembre de
2015 y una **web app** con el dashboard de ventas históricas y un formulario
para pedir predicciones de uno o varios pares sin escribir código.

Este repositorio es la entrega del Proyecto 3: reúne los dos repositorios
como submódulos de git.

## Entregables del Proyecto 3

| # | Entregable | Enlace |
|---|---|---|
| 1 | Repositorio del API (FastAPI) | [predict_future_sales_api](https://github.com/LuisCruz1996/predict_future_sales_api) · submódulo [`api/`](api) |
| 2 | Repositorio de la web app (Streamlit) | [predict_future_sales_webapp](https://github.com/LuisCruz1996/predict_future_sales_webapp) · submódulo [`webapp/`](webapp) |
| 3 | Capturas de evidencia | [Evidencia de funcionamiento](https://github.com/LuisCruz1996/predict_future_sales_webapp#evidencia-de-funcionamiento) en el README de la web app |

## Arquitectura

```mermaid
flowchart LR
    R["Repositorio de investigación<br/>predict_future_sales<br/>full_pipeline.pkl"]
    A["API FastAPI<br/>puerto 8000<br/>/health · /predict_one_row · /predict_multiple_rows"]
    W["Web app Streamlit<br/>puerto 8501<br/>Dashboard · Predicción"]
    R -->|"modelo .pkl e insumos exportados"| A
    R -.->|"datos agregados y feature store"| W
    W <-->|"HTTP / JSON"| A
```

- El modelo (`full_pipeline.pkl`, LightGBM con preprocesamiento) y los
  insumos exportados vienen del repositorio de investigación
  [predict_future_sales](https://github.com/LuisCruz1996/predict_future_sales)
  (fases 1 y 2), con `python -m predict_future_sales.export`.
- El API carga el modelo una sola vez al iniciar.
- La web app nunca carga el modelo: arma las variables de entrada con su
  feature store local y pide la predicción al API por HTTP/JSON. El
  Dashboard funciona aunque el API esté apagado.

## Evidencia de funcionamiento

Haz clic en una captura para abrirla en tamaño completo.

**1. Dashboard en tema oscuro**

[![Dashboard en tema oscuro](https://raw.githubusercontent.com/LuisCruz1996/predict_future_sales_webapp/main/docs/evidencias/01_dashboard.png)](https://github.com/LuisCruz1996/predict_future_sales_webapp/blob/main/docs/evidencias/01_dashboard.png)

El Dashboard carga sin filtros con los KPIs del total y la evolución mensual
con los diciembres resaltados; el indicador lateral muestra el API
disponible.

**2. Dashboard con filtros en tema claro**

[![Dashboard con filtros en tema claro](https://raw.githubusercontent.com/LuisCruz1996/predict_future_sales_webapp/main/docs/evidencias/02_dashboard_filtros.png)](https://github.com/LuisCruz1996/predict_future_sales_webapp/blob/main/docs/evidencias/02_dashboard_filtros.png)

Con categoría y subcategoría filtradas, cada KPI muestra su variación contra
el total; el menú de Streamlit permite cambiar entre tema claro y oscuro.

**3. Predicción de una combinación**

[![Modal con la predicción de un par](https://raw.githubusercontent.com/LuisCruz1996/predict_future_sales_webapp/main/docs/evidencias/03_modal_un_par.png)](https://github.com/LuisCruz1996/predict_future_sales_webapp/blob/main/docs/evidencias/03_modal_un_par.png)

La web app llama a `/predict_one_row` y el modal muestra las unidades
estimadas, la fecha y hora (dd/mm/aaaa - HH:mm:ss), el UUID y las ventas del
par en los últimos 12 meses.

**4. Predicción de varias combinaciones**

[![Modal con la predicción de varios pares](https://raw.githubusercontent.com/LuisCruz1996/predict_future_sales_webapp/main/docs/evidencias/04_modal_varios_pares.png)](https://github.com/LuisCruz1996/predict_future_sales_webapp/blob/main/docs/evidencias/04_modal_varios_pares.png)

La matriz de 4 pares se envía a `/predict_multiple_rows` y el modal muestra
una tabla con par, tienda, producto, predicción, fecha y UUID.

**5. Documentación del API (Swagger)**

[![Swagger del API](https://raw.githubusercontent.com/LuisCruz1996/predict_future_sales_webapp/main/docs/evidencias/05_swagger.png)](https://github.com/LuisCruz1996/predict_future_sales_webapp/blob/main/docs/evidencias/05_swagger.png)

Desde `/docs`, el API responde 200 a `/predict_one_row` con el UUID, la
predicción y la fecha.

**6. API no disponible**

[![Mensaje con el API apagado](https://raw.githubusercontent.com/LuisCruz1996/predict_future_sales_webapp/main/docs/evidencias/06_api_no_disponible.png)](https://github.com/LuisCruz1996/predict_future_sales_webapp/blob/main/docs/evidencias/06_api_no_disponible.png)

Con el API detenido, Predecir muestra un mensaje claro con el comando para
levantarlo y la app no se rompe (el indicador lateral se actualiza en hasta
15 s).

## Cómo clonar todo

```bash
git clone --recurse-submodules https://github.com/LuisCruz1996/predict_future_sales_proyecto3.git
cd predict_future_sales_proyecto3
```

Si ya se clonó sin submódulos:

```bash
git submodule update --init --recursive
```

## Cómo levantar el API y la web app juntos

Cada repositorio tiene su propio entorno (Python 3.11) y `requirements.txt`
con versiones fijas. La primera vez:

```bash
conda create -n env_future_sales_api -c conda-forge python=3.11 pip
conda activate env_future_sales_api
pip install -r api/requirements.txt

conda create -n env_future_sales_webapp -c conda-forge python=3.11 pip
conda activate env_future_sales_webapp
pip install -r webapp/requirements.txt
```

Después, en dos terminales:

```bash
# Terminal 1: API en http://127.0.0.1:8000 (Swagger en /docs)
cd api
conda activate env_future_sales_api
uvicorn app.main:app --port 8000

# Terminal 2: web app en http://localhost:8501
cd webapp
conda activate env_future_sales_webapp
streamlit run app.py
```

La web app busca el API en `http://127.0.0.1:8000`; para usar otra
dirección, define la variable de entorno `SALES_API_URL` antes de
`streamlit run`. Los detalles de cada parte están en los README del
[API](https://github.com/LuisCruz1996/predict_future_sales_api#readme) y de la
[web app](https://github.com/LuisCruz1996/predict_future_sales_webapp#readme).
