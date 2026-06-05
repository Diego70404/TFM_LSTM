# Presentación del trabajo

| **Información** | **Detalle** |
|---|---|
| **Trabajo fin de estudio presentado por:** | **Andrés Benavides, Diego Salamanca, Yeferson Salamanca.** |
| **Tipo de trabajo:** | Tipo 2. Aplicación práctica real |
| **Director/a:** | Juan Francissco Martínez Cerda |

---

# Señales de tendencia bursátil con una red neuronal LSTM

Este proyecto explora si un tipo de modelo de inteligencia artificial llamado
**LSTM** (una red neuronal diseñada para datos ordenados en el tiempo) puede aprender a
interpretar el comportamiento de los precios de las acciones y sugerir una señal de
estilo **BUY / HOLD / SELL** (comprar / mantener / vender) para los próximos días.
Se ha desarrollado como un proyecto de **Trabajo de Fin de Máster (TFM)**.

Todo está organizado como una serie de **notebooks de Jupyter** (documentos
interactivos de Python que se ejecutan paso a paso, una celda cada vez).

---

## ⚠️ Aviso importante — léelo primero

Este es un **proyecto académico**, creado únicamente con fines de aprendizaje e
investigación.

- **NO es asesoramiento financiero** y **NO** debe usarse para tomar decisiones reales
  de inversión o de trading.
- Las señales producidas son el resultado de un modelo experimental y pueden ser
  erróneas.
- El rendimiento pasado de cualquier acción nunca es garantía de resultados futuros.

Si estás considerando invertir, consulta a un profesional financiero cualificado y
con licencia.

---

## Qué hace el proyecto

1. **Descarga** ~12 años de histórico diario de precios de 25 empresas conocidas
   (de los sectores de tecnología, salud, agricultura, energía y servicios
   financieros), más 3 indicadores de "estado de ánimo del mercado" (la volatilidad
   bursátil, el índice del dólar estadounidense y los tipos de interés a 10 años).
2. **Limpia y fusiona** todo eso en una única tabla ordenada.
3. **Transforma** los precios en características de las que el modelo puede aprender
   (tendencias recientes, momento, etc.).
4. **Entrena** el modelo LSTM para clasificar el probable movimiento a corto plazo de
   cada acción en una de cinco categorías (compra fuerte/moderada, mantener,
   venta moderada/fuerte).
5. **Analiza** lo bien que se desempeñó el modelo con datos que nunca había visto, y
   **representa** las señales sugeridas sobre el gráfico de precios real.

---

## Las 25 empresas y los indicadores de mercado

| Sector | Empresas |
| --- | --- |
| Tecnología | Apple, Microsoft, NVIDIA, Alphabet (Google), Amazon |
| Salud | Eli Lilly, UnitedHealth, Johnson & Johnson, Merck, Intuitive Surgical |
| Agricultura | Deere, Archer-Daniels-Midland, Bunge, Mosaic, CF Industries |
| Energía | Exxon Mobil, Chevron, Shell, EOG Resources, Schlumberger |
| Servicios financieros | JPMorgan, Blackstone, Goldman Sachs, Morgan Stanley, American Express |

**Indicadores de contexto de mercado:** `^VIX` (índice de volatilidad), `DX-Y.NYB`
(índice del dólar estadounidense), `^TNX` (rendimiento del bono del Tesoro a 10 años).

---

## Requisitos de software e instalación

Solo necesitas hacer esto una vez. Los pasos siguientes asumen un ordenador desde cero.

### 1. Instalar Python

Instala **Python 3.11 o más reciente** desde [python.org](https://www.python.org/downloads/).
En Windows, durante la instalación **marca la casilla "Add Python to PATH"**.

Para confirmar que funcionó, abre una terminal (en Windows: **PowerShell**; en macOS:
**Terminal**) y escribe:

```bash
python --version
```

Deberías ver algo como `Python 3.11.x` o más reciente.

### 2. Conseguir el proyecto en tu ordenador

Coloca esta carpeta del proyecto en un lugar fácil de encontrar (por ejemplo tu
carpeta de Documentos). Luego, en la terminal, entra en la carpeta del proyecto:

```bash
cd ruta/al/TFM_LSTM_v4_Spanish
```

### 3. Crear un entorno aislado (recomendado)

Esto mantiene el software del proyecto separado del resto de tu ordenador.

```bash
python -m venv .venv
```

Después **actívalo**:

- **Windows (PowerShell):**

```bash
.venv\Scripts\Activate.ps1
```

- **macOS / Linux:**

```bash
source .venv/bin/activate
```

Cuando esté activo, verás `(.venv)` al principio de la línea de la terminal.

### 4. Instalar el software necesario

Todas las librerías necesarias están listadas en `requirements.txt`. Instálalas con
un solo comando:

```bash
pip install -r requirements.txt
```

Esto instala, entre otras:

- `jupyter` / `ipykernel` — para ejecutar los notebooks
- `pandas`, `numpy` — para manejar las tablas de datos
- `yfinance` — para descargar los precios de las acciones
- `tensorflow` — el motor que ejecuta el modelo LSTM
- `scikit-learn` — para medir lo buenas que son las predicciones
- `matplotlib` — para dibujar los gráficos

### 5. Abrir los notebooks

Inicia Jupyter desde la carpeta del proyecto:

```bash
jupyter notebook
```

Se abrirá tu navegador web. Entra en la carpeta `notebooks/` y abre cualquier notebook.
Para ejecutarlo, usa el menú **Run → Run All Cells**, o ejecuta las celdas de una en una
con **Shift + Enter**.

> Consejo: También puedes abrir los notebooks directamente en editores como **VS Code** o
> **Cursor**, que tienen un botón "Run" integrado en cada celda.

---

## Sobre los datos (léelo antes de ejecutar)

Hemos **mantenido intencionadamente una copia congelada de los datos en bruto y
procesados** dentro del proyecto:

- `data/raw/` — un archivo por empresa/indicador, tal como se descargaron originalmente.
- `data/processed/` — la tabla limpia y fusionada que usa el modelo.

Este conjunto de datos congelado cubre los **últimos 12 años, desde `2014-05-30` hasta
`2026-05-29`**.

Lo mantuvimos a propósito para que **puedas reproducir exactamente los mismos resultados
mostrados en los notebooks**. Los datos financieros cambian cada día, así que si todo el
mundo volviera a descargar datos nuevos, cada uno obtendría números y gráficos
ligeramente distintos.

### ¿Qué notebooks debo ejecutar?

Tienes dos opciones, según tu objetivo:

**Opción A — Reproducir nuestros resultados (recomendada para la mayoría de usuarios)**

Ejecuta los notebooks **a partir del `03`** en adelante (`03 → 04 → 05`). Estos usan los
datos congelados ya incluidos en el proyecto, así que tus gráficos y métricas deberían
coincidir estrechamente con lo que se presenta en las salidas de los notebooks.

**Nota**: ejecutar el notebook 04 (entrenar el modelo) podría tardar hasta 30 minutos.

**Opción B — Probarlo con los datos de mercado más recientes**

Si quieres precios actualizados, ejecuta los notebooks **a partir del `01`** (`01 → 02_1 →
02_2 → 03 → 04 → 05`). El notebook `01` descargará los datos más recientes de Yahoo Finance,
lo que **sobrescribe** el conjunto de datos congelado. Tus resultados diferirán entonces de
los nuestros porque el mercado habrá evolucionado.

---

## Los notebooks, en orden

| Notebook | Qué hace |
| --- | --- |
| `01_download_data.ipynb` | Descarga ~12 años de precios diarios de todos los tickers desde Yahoo Finance. |
| `02_1_merge_data.ipynb` | Fusiona cada empresa en una única tabla y la limpia (numérica, solo días laborables, huecos rellenados). |
| `02_2_visualize_processed_data.ipynb` | Dibuja los gráficos de precios e indicadores para que puedas comprobar la coherencia de los datos. |
| `03_preprocess_data.ipynb` | Convierte los precios en características y etiquetas listas para el modelo, y divide los datos para entrenamiento/test. |
| `04_lstm_model.ipynb` | Construye y entrena el modelo LSTM, y luego lo guarda. |
| `05_test_analysis.ipynb` | Evalúa el modelo entrenado con datos no vistos y representa las señales sugeridas sobre los precios reales. |

La **primera celda** de cada notebook explica con más detalle sus entradas, salidas y pasos.

---

## Cómo se organizan las señales

El modelo clasifica el probable movimiento a corto plazo de cada acción en **cinco
categorías** (de la más alcista a la más bajista):

`BUY_1000USD` → `BUY_500USD` → `HOLD` → `SELL_50%` → `SELL_100%`

Estas etiquetas son ideas ilustrativas de dimensionamiento de posición usadas para el
estudio — **de nuevo, no son recomendaciones de inversión.**

---

## Estructura del proyecto

```
TFM_LSTM_v4_Spanish/
├── notebooks/        # Los notebooks de Jupyter paso a paso (empieza aquí)
├── metadata/         # Archivos de configuración (tickers, ajustes del modelo y del preprocesamiento)
├── data/
│   ├── raw/          # Descargas originales congeladas (un archivo por ticker)
│   ├── processed/    # Conjunto de datos congelado, limpio y fusionado
│   ├── datasets/     # Datos listos para el modelo producidos por el notebook 03
│   └── models/       # El modelo entrenado y los informes de resultados
├── src/              # Código auxiliar compartido reutilizado por los notebooks
├── requirements.txt  # La lista de software a instalar
└── README.md         # Este archivo
```

Normalmente **no** necesitas tocar `src/` ni `metadata/` — los notebooks los leen
automáticamente. Los usuarios avanzados pueden editar los ajustes en `metadata/` para
experimentar.

---

## Una nota para lectores no técnicos

Si un notebook muestra un mensaje de error en rojo, las causas más comunes son:

1. El software no se instaló (vuelve a hacer los pasos de instalación de arriba).
2. Ejecutaste una celda fuera de orden — usa **Run → Run All Cells** para ejecutarlas de
   arriba abajo.
3. Empezaste por el notebook `01` sin conexión a internet (las descargas la necesitan).

En caso de duda, reinicia y ejecuta todo desde el principio: **Kernel → Restart & Run All**.

---

*Este repositorio es un proyecto académico de Trabajo de Fin de Máster. Se comparte con
fines educativos y no ofrece ninguna garantía. No debe usarse como base para ninguna
decisión financiera o de trading.*
