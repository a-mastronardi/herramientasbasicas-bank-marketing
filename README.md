# Estudio de la suscripción a plazos fijos

**Autora:** Alfonsina Mastronardi  
**Curso:** Herramientas básicas para el Análisis de Datos, Centro de e-Learning UTN-BA  
**Cohorte:** noviembre de 2026, comisión 18637

## Descripción general

Se analizó la suscripción a plazos fijos de un banco portugués a partir de 41.188 contactos telefónicos realizados entre mayo de 2008 y noviembre de 2010. El dataset se limpió, analizó y visualizó con Python, y se elaboró un dashboard de tres páginas en Power BI.

## Objetivo

Conocer el perfil de los suscriptores a plazos fijos, comprender qué estrategia de contacto se asocia con el éxito (cantidad de llamados y resultado de campañas previas) y relacionarlo con el contexto macroeconómico, a fin de identificar los factores vinculados a la suscripción por telemarketing.

## Dataset utilizado

- **Fuente:** [Bank Marketing, UCI Machine Learning Repository](https://doi.org/10.24432/C5K306)
- **Archivo original:** [bank-additional-full.csv](data/raw/bank-additional-full.csv)
- **Archivo limpio:** [bank_marketing_limpio.csv](data/clean/bank_marketing_limpio.csv)
- **Registros:** 41.188 originales
- **Variables:** 21, de las cuales se priorizaron 7 (`age`, `job`, `campaign`, `previous`, `poutcome`, `euribor3m`, `y`)

## Pasos realizados

1. **Carga y diagnóstico.** Se revisaron tipos de datos, valores nulos, duplicados y categorías `unknown`.
2. **Limpieza.** Se eliminaron 12 registros duplicados (quedaron 41.176) y se agregó una columna `id_contacto` para identificar cada contacto. Los valores `unknown` estaban presentes en 6 variables categóricas y su eliminación habría reducido el dataset en un 26%, por lo que se conservaron como categoría explícita. Los valores extremos de edad (17 a 98 años) se consideraron plausibles y se conservaron.
3. **Análisis exploratorio.** Se describieron las variables y su relación con la suscripción mediante gráficos.
4. **Dashboard.** Se sintetizaron los resultados en Power BI.

El desarrollo completo se encuentra en el [notebook](notebooks/analisis_bank_marketing.ipynb).

## Principales resultados

- El 11,3% de los contactos terminó en suscripción.
- La tasa alcanzó el 65,1% entre quienes habían aceptado una campaña previa.
- La tasa descendió del 13,0% con un único llamado al 3,6% con diez o más.
- Estudiantes (31,4%) y jubilados (25,3%) presentaron las tasas más altas.
- El Euribor a 3 meses fue menor entre quienes suscribieron (mediana de 1,27% frente a 4,86%).

## Dashboard

Archivo [dashboard_bank_marketing.pbix](dashboard/dashboard_bank_marketing.pbix)

El tablero se organiza en tres páginas.

- **Perfil del cliente**
- **Historial de contacto**
- **Contexto económico**

## Herramientas utilizadas

- **Python** (pandas, numpy, matplotlib, seaborn)
- **Google Colab**
- **Power BI**
- **GitHub**

## Estructura del proyecto

```
├── README.md
├── data/raw/      Dataset original
├── data/clean/    Dataset limpio
├── notebooks/     Análisis en Python
└── dashboard/     Archivo de Power BI
```

## Referencias

- Moro, S., Cortez, P. y Rita, P. (2014). A data-driven approach to predict the success of bank telemarketing. *Decision Support Systems*, 62, 22-31. https://doi.org/10.1016/j.dss.2014.03.001
- Moro, S., Rita, P. y Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
- Gráficos y dashboard de elaboración propia a partir del dataset citado.

## Licencia y autoría

© 2026 Alfonsina Mastronardi. Proyecto académico bajo licencia [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/deed.es).
