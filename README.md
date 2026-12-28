# Proyecto: 60 herramientas de IA corporativa, investigadas y depuradas

**Said Salazar** · Investigación web, entrada de datos y limpieza de hojas de cálculo · Remoto (UTC-5)
[LinkedIn](https://www.linkedin.com/in/saidsalazar) · [giosalma@hotmail.com](mailto:giosalma@hotmail.com) · [Mi perfil](https://github.com/giosalma) · 🇬🇧 [Read in English](./README.en.md)

> **Proyecto de práctica, no de un cliente real.** La base es una investigación propia sobre productos reales. Los 24 registros "crudos" son simulados.

📥 **[Descargar el Excel](./Analisis_Herramientas_IA_Productividad_Corporativa_2026.xlsx)**

![Resumen ejecutivo del catálogo](./img/Analisis_IA_Resumen_Ejecutivo.png)

## Reto

Comparar herramientas de IA para una empresa suele acabar en una hoja con precios en distintas unidades, duplicados, enlaces rotos y datos sin fuente. Así no se puede filtrar ni sacar un promedio fiable.

## Qué hice

1. **Investigué 60 herramientas** de 9 categorías: precio, plan gratis, integraciones y certificaciones de seguridad, con enlace a la fuente.
2. **Las estructuré en 16 columnas** con listas desplegables, filtros y encabezados fijos. Cada precio indica su unidad (usuario, cuenta, capacidad o uso) y su fecha de verificación.
3. **Limpié 24 registros simulados:** 22 con errores y 2 de control. La bitácora dice qué fallaba, cómo quedó y con qué regla.
4. **Documenté** el diccionario de campos, las reglas y los datos que faltan.

## Resultado

- **Precio medio de $21.06 por usuario/mes** en las 39 herramientas que cobran por usuario. Mezclando todas las unidades saldrían $29.05, una cifra engañosa.
- **29 de 60 (48 %) son freemium** y 8 solo dan precio por cotización.
- **Las 60 documentan SOC 2**, pero 49 publican que es Type II. El tipo es lo que conviene preguntar al proveedor.
- **22 registros corregidos**, incluidos 3 duplicados y 9 precios inválidos.

## Antes y después

| Campo | Dato crudo | Dato limpio |
| :--- | :--- | :--- |
| Precio | `$ 40 usd /mes` | `40.00` |
| Precio | `1800` | `18.00` |
| Fecha | `2026/22/12` | `2026-12-22` |
| Proveedor | `aNtHrOpIc` | `Anthropic` |
| URL | `htp://grammarly.com/compliance` | `https://www.grammarly.com/compliance` |

![Bitácora de limpieza con los errores marcados por color](./img/Analisis_IA_Datos_Crudos.png)

## Qué hay en el Excel

| Pestaña | Contenido |
| :--- | :--- |
| `Resumen Ejecutivo` | 4 indicadores, 2 tablas con fórmulas, 2 gráficos y 3 hallazgos |
| `Datos Crudos y Limpieza` | 24 registros simulados y bitácora de correcciones |
| `Base de Datos` | 60 herramientas en 16 columnas |
| `Diccionario y Metodología` | Reglas por campo, listas maestras, vacíos y glosario |

**Herramientas:** Microsoft Excel (`COUNTIFS`, `AVERAGEIFS`, `SUMPRODUCT`, `SEARCH`, validación de datos, gráficos) e investigación web.

## Límites

- Los precios corresponden a la edición corporativa de entrada (22 y 23 de diciembre de 2026) y pueden variar según segmento (académico, ONG, empresa), volumen o periodicidad (mensual vs. anual); confirmar siempre en el proveedor antes de contratar.
- Las referencias antiguas de Tabnine y Akkio vienen de terceros y están señaladas en el Excel.
- La pestaña `Datos Crudos y Limpieza` (24 casos) es una muestra simulada para ilustrar las reglas de limpieza; no es el archivo de entrada de las 60 herramientas reales.

---

**¿Tienes una hoja desordenada o necesitas investigar un mercado?** Escríbeme a [giosalma@hotmail.com](mailto:giosalma@hotmail.com) y dime qué necesitas.
