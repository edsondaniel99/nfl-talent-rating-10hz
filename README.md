#  NFL Perimeter Talent Rating (0–100): Biomecánica a 10 Hz y Equidad Posicional

> **Auditoría biomecánica y modelado supervisado *zero-leakage* para corregir el sesgo ofensivo en la evaluación de prospectos de perímetro (WR, CB, SS, FS).**

---

##  El Problema de Negocio (Storytelling)
La evaluación tradicional del NFL Combine enfrenta dos fallos estructurales en las posiciones de perímetro ($N = 175$: 82 WR, 50 CB, 24 SS, 19 FS):
1. **Evasión de pruebas de agilidad:** El **76.0%** de los prospectos omitió el *3-Cone Drill* y el **69.7%** evitó el *Short Shuttle*, dejando vacíos críticos en la medición de cambio de dirección.
2. **Sesgo posicional del benchmark oficial:** El índice tradicional (`ngs_final_score`) sobre-representa a los receptores ofensivos (WR) en el Top 25% (**66.7% WR vs. 33.3% DB**), frente a una distribución muestral real de **46.9% WR / 53.1% DB**.

##  La Solución: Extracción Cinemática a 10 Hz
Procesamos **145,560 fotogramas** de rastreo en ejercicios específicos (`SKILL_DRILLS_WR` y `SKILL_DRILLS_DB`) mediante **Polars** para extraer métricas biomecánicas objetivas sin depender de pruebas opcionales:
* **Velocidad y Aceleración P95** (`vel_p95_skill`, `acel_max_skill`)
* **Capacidad de Desaceleración** (`frenado_max_skill`)
* **Reactividad Neuromuscular** (`jerk_max_skill`, derivada de la aceleración)
* **Eficiencia en Cambio de Dirección** (`velocidad_en_giro` cuando el ángulo supera los 15°)

---

##  Hallazgos Clave y Rigor Científico

### 1. Techo Predictivo Lineal y Compresión hacia la Media
Bajo un esquema estricto **Zero-Leakage** (*Train* $N=140$ / *Test Ciego* $N=35$, con imputación y estandarización encapsuladas dentro de cada *fold*), el rendimiento en temporada regular (`Target Z`, calculado sobre **98,438 jugadas válidas**) presenta un alto ruido ambiental:
* Tanto los modelos supervisados ($r \in [-0.059, 0.044]$) como el benchmark oficial de la NFL ($r = 0.110$) muestran baja correlación lineal directa en *Test*.
* Sin embargo, los regresores regularizados reducen el error absoluto medio (**MAE Test: 0.864–0.931** vs. **1.167** de NGS) al evitar predicciones extremas injustificadas (`Pred_Std`: 0.208–0.490 vs. 1.047 de NGS).

### 2. Corrección de Equidad Posicional (Bootstrap $N = 5,000$)
Al auditar el **Top 25%** mediante Bootstrap estratificado pareado, el **NFL Talent Rating (0–100)**:
* Iguala o supera la tasa de acierto (*Lift*) del índice oficial en todos los cortes de rendimiento (`Target Z > +0.25, +0.50, +0.75`).
* **Restaura el balance táctico:** Distribuye el Top 25% en **54.5% WR y 45.5% DB**, alineándose con la proporción real del talento disponible y rescatando 8 *steals* tardíos mientras alerta sobre 4 *busts* proyectados en rondas altas.

---

##  Stack Tecnológico y Gobernanza de Datos
* **Procesamiento Masivo:** `Polars` (ejecución *lazy* para series temporales a 10 Hz).
* **Modelado Zero-Leakage:** `scikit-learn` (`Pipeline`, `ColumnTransformer`, `TransformedTargetRegressor` y transformadores personalizados `PositionalTargetTransformer` y `PositionalMedianRobustScaler`).
* **Inferencia Estadística:** `SciPy` y remuestreo Bootstrap estratificado pareado ($5,000$ iteraciones).
* **Auditoría Automatizada:** Módulo de verificación de contratos de datos (5/5 *assertions* aprobados: 0% solapamiento *Train/Test*, 0 valores nulos residuales, $\mu_{\text{train}} = 0.0000$, $\sigma_{\text{train}} = 1.0000$ y escala acotada en $[30.0, 99.0]$).

---

## 📂 Entregables y Datos Procesados
* **Notebook Principal:** [notebooks/NFL_Talent_Rating_0_100.ipynb](notebooks/NFL_Talent_Rating_0_100.ipynb)
* **Matriz Final de Scouting ($N = 175$):** [data/processed/NFL_Talent_Rating_0_100_Final.csv](data/processed/NFL_Talent_Rating_0_100_Final.csv)
* **Visualizaciones (300 DPI):** Disponibles en la carpeta [reports/figures/](reports/figures/)

## 🚀 Cómo Reproducir este Proyecto
1. Clona este repositorio:
   ```bash
   git clone https://github.com/edsondaniel99/nfl-talent-rating-10hz.git
   cd nfl-talent-rating-10hz
   ```
2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Coloca los CSV originales (`players.csv`, `games.csv`, `combine_tracking.csv`, `combine_results.csv`, `player_play.csv`) en `data/` y ejecuta `notebooks/NFL_Talent_Rating_0_100.ipynb`.
