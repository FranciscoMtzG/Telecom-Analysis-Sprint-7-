# 📊 Análisis del Comportamiento de Uso de Clientes — ConnectaTel

## 🏢 Introducción
proyecto de analisis de datos en **ConnectaTel**, una empresa de telecomunicaciones con operaciones en **México y Colombia**.
Se debe de realizar un reporte para entender cómo los clientes usan realmente los servicios móviles (**llamadas y mensajes**).

El objetivo es **identificar patrones de uso**, **detectar comportamientos atípicos** y **comprender qué segmentos de clientes muestran necesidades diferenciadas**, con el fin de **optimizar la oferta comercial** y **mejorar la experiencia del usuario**.

---

## 💾 Fuentes de Datos
Se uaron tres datasets principales:

| Archivo | Descripción |
|----------|--------------|
| `plans.csv` | Catálogo de planes con precios, minutos incluidos, GB y costos por extra. |
| `users_latam.csv` | Información de clientes: edad, ciudad, fecha de registro, plan contratado. |
| `usage.csv` | Detalle del uso real: llamadas (duración) y mensajes (longitud). |

Estos datasets se complementan para analizar el comportamiento del usuario, su consumo y cómo este se relaciona con el plan contratado.

---

## 💡 Preguntas del Negocio
- ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?  
- ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?  
- ¿Cómo varía el uso según la edad y el tipo de plan contratado?  
- ¿Qué patrones pueden ayudar a diseñar mejores planes y mejorar la satisfacción del cliente?

---

## 🎯 Tareas del proyecto

|------|---------|----------------------------|
| 1️⃣ | Cargar y explorar los datasets (`plans`, `users_latam`, `usage`) | Visión clara de la estructura y tipos de columna. 
| 2️⃣ | Identificar problemas de calidad, se realizaron analisis con describe() e info() | Lista priorizada de problemas que pueden sesgar decisiones. 
| 3️⃣ | Limpieza básica sustitucion de valores Sentinela por pd.NA, Omision de valores faltantes en columnas no criticas para el analisis| Datos consistentes, se realizaron converciones de tipo de datos numericos y fecha en datetime.
| 4️⃣ | Estadísticas descriptivas | Medidas clave (media, mediana, percentiles) del comportamiento típico y extremo. Se realizaron nuevas columnas y tablas las cuales se unieron por medio de merge a los datasets originales, esto con la finalildad de mejorar el analisis  
| 5️⃣ | Visualización y detección de outliers | Histogramas, boxplots  y countplots para detectar sesgos y patrones. 
| 6️⃣ | Segmentación | Se agruparon clientes por edad y nivel de uso. 
| 7️⃣ | Insight ejecutivo | Conclusiones y recomendaciosnes comerciales. 


- Integrar y limpiar bases de datos provenientes de tres fuentes distintas.  
- Aplicar técnicas de validación, estandarización y detección de valores inconsistentes.  
- Construir un perfil estadístico del uso (llamadas y mensajes) por cliente y por segmentos demográficos.  
- Detectar **outliers** y comportamientos atípicos mediante métodos estadísticos y visuales.  
- Crear **segmentaciones de clientes** basadas en edad, país y comportamiento de uso.  
- Visualizar diferencias entre segmentos y extraer **insights comerciales** relevantes.  
- Documentar todo el proceso en un **Jupyter Notebook** reproducible.

---

## 🛠️ Herramientas Utilizadas
- **Jupyter Notebook**  
- **Python**: `pandas`, `numpy`, `seaborn`, `matplotlib`

---

## 📈 Ejemplo de Visualización
Se generaron gráficos con **Seaborn** para visualizar la distribución de los segmentos de clientes:

```python
sns.countplot(data=user_profile, y="grupo_uso", order=user_profile["grupo_uso"].value_counts().index)
plt.title("Segmentación por Uso")
plt.show()

## Recomendaciones
•	Si analizamos la parte de segmentación por Edad, mi recomendación es incrementar las promociones para planes y mejorar los planes de internet con mayor capacidad de gigas, ya que el segmento “Joven” tiene un consumo del producto bajo, este segmento mantiene comunicación por plataformas que usan acceso a internet y redes sociales las cuales también requieren el uso de internet. Dejando un poco de lado las llamadas. 
•	Facilitar métodos y cuotas de pago, para que personas del segmento “Joven” tengan mayor disponibilidad de acceso a algún servicio de telefonía y con ello incrementar ese mercado.
•	Analizando la parte de Segmentación por uso, se requiere dar mayor incentivo para planes que favorezcan el uso de internet, el mercado “uso medio” implica que la gente no hace un consumo fuerte de los productos de llamadas y mensajes de texto.

