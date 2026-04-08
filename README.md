#  Análisis de Rentabilidad - Superstore

Dashboard interactivo desarrollado en Power BI para analizar la rentabilidad de una tienda, identificando productos problemáticos, clientes clave y el impacto de los descuentos.

##  Principales Hallazgos

### 1. Productos con Margen Negativo
- **Zebra GK420t Printer**: Margen -133%. Pérdida total en cada venta
- **Wilson Jones Custom Binder Spines**: Margen -47.6%
- **Xerox WorkCentre 6505DN**: Margen -10%

### 2. Impacto de Descuentos
- Descuentos superiores al **12%** empiezan a generar pérdidas
- A partir del **40%**, la pérdida es casi segura

### 3. Segmento más Rentable
- **Consumer**: 46.8% de la ganancia total
- **Corporate**: 32.1%
- **Home Office**: 21.1%

### 4. Top Clientes
- El 0.4% de los clientes (20 de 4,910) genera el 26% de la ganancia total. El negocio NO está diversificado: es altamente dependiente de un grupo muy pequeño de clientes. 

## 💡 Recomendaciones
1. Eliminar o renegociar productos con margen negativo persistente
2. Limitar descuentos máximos al 30%
3. Programa de fidelización para Top 20 clientes
4. Enfocar marketing en segmento Consumer

## 🛠️ Tecnologías
- Power BI Desktop
- Modelo estrella (dimensiones + hechos)
- DAX (medidas, ranking, porcentajes)
