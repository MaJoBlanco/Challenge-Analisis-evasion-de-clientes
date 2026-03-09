# Challenge Análisis de evasión de clientes

## Descripción

Este proyecto forma parte del challenge de ciencia de datos de **Telecom X**, una empresa de telecomunicaciones que enfrenta una alta tasa de cancelaciones. El objetivo es identificar los factores que llevan a la pérdida de clientes mediante técnicas de ETL y Análisis Exploratorio de Datos (EDA), sentando las bases para futuros modelos predictivos.

---

## Estructura del Proyecto

```
Challenge-Analisis-evasiion-de-clientes/
│
├── TelecomX_Analysis.ipynb   # Notebook principal con todo el análisis
├── README.md                 # Este archivo
```

---

## ⚙️ Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/telecomx-churn.git
cd telecomx-churn

# Instalar dependencias
pip install pandas numpy matplotlib seaborn

# Abrir el notebook
jupyter notebook TelecomX_Analysis.ipynb
```

---

## Proceso ETL

### Extracción
Los datos fueron obtenidos desde una API pública en formato JSON:
```python
url = 'https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/main/TelecomX_Data.json'
datos = pd.read_json(url)
```

### Transformación
| Problema | Solución |
|---|---|
| JSON con columnas anidadas | `pd.json_normalize()` |
| `Charges.Total` en formato string | `pd.to_numeric(errors='coerce')` |
| 11 nulos en `Charges.Total` | `fillna(0)` — clientes sin cobro aún |
| Valores vacíos `''` en `Churn` | `dropna()` sobre la variable objetivo |
| Variables binarias en Yes/No | Conversión a `1/0` |

### Carga
Dataset final: **7.032 registros limpios**, sin duplicados ni valores nulos.

---

## Principales Hallazgos

- **26.5%** de los clientes cancelaron el servicio (1.869 de 7.032)
- Clientes con contrato **mes a mes** tienen una tasa de evasión del **42.7%**
- El pago por **cheque electrónico** está asociado al **45.3%** de evasión
- Los **adultos mayores** evaden a una tasa del **41.7%** — el segmento más vulnerable
- Clientes con **Fibra Óptica** presentan **41.9%** de evasión
- La **antigüedad** (`tenure`) es el predictor negativo más fuerte del churn (-0.35)

---

## Fuente de Datos

- **Origen:** API GitHub — Alura LATAM Challenge
- **URL:** [TelecomX_Data.json](https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/main/TelecomX_Data.json)

---

## Autor

Desarrollado como parte del **Challenge  — Data Science LATAM** de Alura.
