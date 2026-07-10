 🧹 GreenMart Retail — Limpieza y Perfilado de Datos

Proyecto de limpieza y perfilado de datos (data cleaning) sobre un dataset
ficticio de clientes y productos de un supermercado ("GreenMart"), realizado
en **Google Colab** con **Python** y **pandas**.

## Dataset

- **Archivo original:** `greenmart_customers_products.csv` — 10.400 filas,
  11 columnas (`customer_id`, `customer_name`, `age`, `city`, `product_id`,
  `product_name`, `category`, `purchase_date`, `purchase_quantity`,
  `price_per_unit`, `total_spent`).
- **Archivo limpio:** `greenmart_clean.csv` — resultado final tras aplicar el
  proceso de limpieza descrito abajo, con columnas adicionales de control
  (`sin_customer_name`, `sin_purchase_quantity`, `calculated_total`,
  `outlier`).

## Problemas de calidad detectados

- **367 filas duplicadas** exactas (3,5% del total).
- **722 registros** con nulos simultáneos en `customer_name`, `age`, `city`
  y `purchase_date`.
- **708 registros** sin `purchase_quantity` ni `total_spent`.
- **Tipos de dato incorrectos:** `purchase_date` como texto en lugar de
  fecha; `age` como decimal cuando debería ser entero.
- **Inconsistencias en texto categórico** (mayúsculas/espacios distintos
  para el mismo producto).
- **Valores atípicos (outliers):** por ejemplo `purchase_quantity` con un
  máximo de 199 unidades frente a una mediana de 3, o `total_spent` con un
  máximo de $75.475,35 muy alejado del percentil 75 ($38,70).
- **Inconsistencias aritméticas:** validación de que
  `total_spent = purchase_quantity × price_per_unit`.

## Proceso de limpieza aplicado

1. Eliminación de filas duplicadas (`drop_duplicates()`).
2. Creación de columnas indicadoras (`sin_customer_name`,
   `sin_purchase_quantity`) que marcan con `True`/`False` los registros con
   datos faltantes, en lugar de simplemente borrarlos — así se conserva la
   trazabilidad de qué se imputó o excluyó.
3. Conversión de tipos: `purchase_date` a `datetime`, `age` a entero.
4. Normalización de texto categórico (capitalización consistente).
5. Recalculo y validación de `total_spent` contra
   `purchase_quantity × price_per_unit`, marcando discrepancias.
6. Marcado de outliers en una columna booleana `outlier` en vez de
   eliminarlos directamente, para poder decidir después si excluirlos del
   análisis.

## Entregables

- `greenmart_customers_products.csv` — dataset original.
- `greenmart_clean.csv` — dataset limpio y documentado.
- `Proyecto1.docx` / `Proyecto 1.pdf` — informe con el detalle del proceso,
  capturas de pantalla del código en Colab y las decisiones tomadas en cada
  paso.

## 🚀 Mejoras a futuro

- Incluir el notebook de Google Colab (`.ipynb`) en el repositorio, no solo
  el informe exportado a PDF/Word, para que el proceso sea reproducible.
- Automatizar el pipeline de limpieza como script de Python reutilizable
  (funciones separadas por tipo de problema) en vez de celdas sueltas de
  notebook.
- Añadir un pequeño análisis exploratorio adicional (distribución de gasto
  por categoría, por ciudad, etc.) como cierre del proyecto.
- Versionar el dataset limpio con un esquema validado (por ejemplo con
  `pandera` o `pydantic`) para detectar regresiones si el dataset de origen
  cambia.
