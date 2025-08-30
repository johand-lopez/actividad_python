# Actividad #1: Análisis Exploratorio y Modelado de Costos de Seguros Médicos

### **realizado por:** Johan David Diaz Lopez


### **Introducción**

En este proyecto, realizaremos un **Análisis Exploratorio de Datos (EDA)** completo sobre un conjunto de datos de pólizas de seguros médicos. El objetivo principal es comprender los factores que influyen en el **costo anual del seguro (`charges`)**.

### **Contexto del Conjunto de Datos**

El conjunto de datos público `insurance.csv` contiene información sobre 1,338 pólizas de seguro individuales. Las variables incluidas son:
* `age`: Edad del asegurado en años.
* `sex`: Género biológico (`female`, `male`).
* `bmi`: Índice de Masa Corporal.
* `children`: Número de hijos a cargo.
* `smoker`: Hábito de fumar (`yes`, `no`).
* `region`: Región de residencia (`northeast`, `northwest`, `southeast`, `southwest`).
* `charges`: El costo anual del seguro en USD.

### **Objetivos del Proyecto**

Este análisis se desarrollará siguiendo una metodología estructurada que incluye:

1.  **Carga y Exploración de Datos:** Importar el dataset desde una URL, identificar su estructura y verificar la calidad de los datos (valores faltantes, duplicados, etc.).
2.  **Análisis Descriptivo (EDA):** Generar resúmenes estadísticos y visualizaciones para entender la distribución de cada variable y las relaciones entre ellas. Esto incluye histogramas, boxplots y diagramas de dispersión.
3.  **Contrastación de Hipótesis:** Aplicar pruebas estadísticas formales, como la **prueba t de Student** y el **ANOVA**, para determinar si existen diferencias significativas en los costos del seguro en función de variables categóricas como el hábito de fumar y la región de residencia.
4.  **Investigación y Práctica de Imputación:** Investigar y explicar el método recomendado para manejar valores faltantes en un dataset, aunque en este caso se confirmará que el dataset está completo.

```{tableofcontents}
```
