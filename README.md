# ¿Dónde se pierden nuestros clientes? Análisis del embudo de conversión y validación de test A/A/B

## 📋 Contexto del proyecto

En este proyecto trabajé con los datos de una empresa emergente dedicada a la venta de productos alimenticios mediante una aplicación móvil. El objetivo fue comprender el recorrido de los usuarios dentro de la aplicación, identificar en qué etapa abandonan el proceso de compra y evaluar si un cambio en el diseño de la interfaz afecta su comportamiento.

Para responder esta última pregunta, la empresa implementó un **test A/A/B** con tres grupos de usuarios:

* **Grupo A (246):** Diseño original (fuentes antiguas)
* **Grupo A (247):** Diseño original (fuentes antiguas)
* **Grupo B (248):** Nuevo diseño (fuentes nuevas)

La existencia de dos grupos de control permite validar que la asignación de usuarios fue correcta antes de evaluar el impacto del nuevo diseño.

---

## 🎯 Objetivos del análisis

### Embudo de conversión

* Analizar el recorrido de los usuarios desde la pantalla principal hasta la compra.
* Identificar en qué etapa ocurre la mayor pérdida de usuarios.
* Calcular la conversión total del embudo.

### Validación del experimento

* Comprobar que ambos grupos de control presentan un comportamiento equivalente.
* Determinar si el cambio de tipografía genera diferencias significativas en el comportamiento de los usuarios.

---

## 🔧 Proceso de trabajo

### Preparación de los datos

Antes del análisis realicé un proceso de limpieza para asegurar que los resultados fueran confiables.

Las principales tareas fueron:

* Estandarización de nombres de columnas.
* Conversión de marcas de tiempo al formato adecuado.
* Normalización de nombres de eventos.
* Eliminación de registros duplicados para evitar sesgos en el análisis.

---

## 📊 Análisis exploratorio (EDA)

### 1. Cobertura temporal de los datos

Primero verifiqué el período cubierto por la información, la cantidad de eventos registrados y el número de usuarios únicos.

<img width="420" height="355" alt="Cobertura temporal" src="https://github.com/user-attachments/assets/e53c1c25-fec6-40ab-88b8-9368b6da39be" />

### Conclusión

El histograma muestra que los datos **no tienen una distribución uniforme durante todo el período analizado**. Entre el **25 y el 31 de julio de 2019** existe un crecimiento progresivo que indica que los registros aún no estaban completos.

Para evitar que esta situación afectara el análisis, decidí trabajar únicamente con el período comprendido entre el **1 y el 7 de agosto de 2019**, donde la captura de eventos ya es consistente.

Esta decisión eliminó **2,826 registros**, pero permitió realizar comparaciones confiables entre los tres grupos.

---

### 2. Popularidad de los eventos

Posteriormente analicé la cantidad de usuarios que participaron en cada evento para identificar el flujo general dentro de la aplicación.

<img width="1189" height="590" alt="image" src="https://github.com/user-attachments/assets/5afbb705-84a9-4f53-85a9-9a2f9a2c5cf9" />

### Conclusión

Los eventos siguen una secuencia lógica dentro del proceso de compra.

* **Main Screen Appear:** aproximadamente 2,450–2,480 usuarios.
* **Offers Screen Appear:** aproximadamente 1,530–1,545 usuarios.
* **Cart Screen Appear:** aproximadamente 1,240–1,270 usuarios.
* **Payment Screen Successful:** aproximadamente 1,160–1,202 usuarios.
* **Tutorial:** entre 280 y 840 usuarios, evento que no forma parte del flujo principal.

Además, ambos grupos de control presentan distribuciones prácticamente idénticas, lo que representa una primera evidencia de que el experimento fue correctamente particionado.

---

## 📈 Análisis del embudo de conversión

### 3. Embudo de conversión

A continuación construí el embudo utilizando la secuencia principal del recorrido de compra:

**Pantalla principal → Ofertas → Carrito → Pago**

*(Insertar gráfico del embudo)*

### Conclusión

La mayor pérdida de usuarios ocurre en el primer paso del recorrido.

* **Pantalla Principal → Ofertas:** 62% de retención (**38% de abandono**).
* **Ofertas → Carrito:** 81% de retención.
* **Carrito → Pago:** 95% de retención.

En total, **el 46.97% de los usuarios que ingresan a la aplicación llegan hasta la pantalla de pago**, lo que convierte a la transición entre la pantalla principal y la sección de ofertas en el principal punto de mejora del proceso.

---

## 🧪 Validación del test A/A/B

### 4. Pruebas estadísticas

Para validar el experimento ejecuté pruebas de hipótesis sobre cada uno de los cuatro eventos principales.

Se realizaron tres comparaciones:

* Grupo 246 vs Grupo 247 (A/A)
* Grupo 246 vs Grupo 248 (A/B)
* Grupo 247 vs Grupo 248 (A/B)

En total se realizaron **12 pruebas estadísticas**.

También revisé la distribución de usuarios entre grupos y encontré únicamente **2,231 observaciones de diferencia sobre aproximadamente 75,000 registros por grupo**, una variación cercana al **3%**, suficientemente pequeña para considerar que la asignación fue equilibrada.

---

## 📊 Resultados

### Principales métricas

* Mayor pérdida de usuarios: **38%** entre Pantalla Principal y Ofertas.
* Conversión total del embudo: **46.97%**.
* Distribución entre grupos equilibrada, sin evidencia de sesgo en la asignación.

### Resultados de las pruebas de hipótesis

Con un nivel de significancia de **α = 0.05**, ninguna de las doce pruebas mostró diferencias estadísticamente significativas.

También evalué el escenario utilizando **α = 0.10**. Sin embargo, el **p-value más pequeño obtenido fue 0.105342**, valor que continúa siendo superior al nivel de significancia.

Por lo tanto, **ninguna comparación resulta estadísticamente significativa**, incluso utilizando un criterio menos estricto.

En consecuencia, **no existe evidencia suficiente para afirmar que el cambio de fuentes modifique el comportamiento de los usuarios dentro de la aplicación**.

---

## 💡 Recomendaciones

### Cambio de diseño

El experimento indica que el cambio de tipografía **no produce un efecto estadísticamente significativo** sobre el comportamiento de los usuarios.

Desde un enfoque basado en datos, **no existe evidencia que justifique implementar el nuevo diseño únicamente por su impacto en la conversión**. Si la empresa decide mantener el cambio, deberá sustentarse en razones de negocio, identidad visual o experiencia de marca.

### Optimización del embudo

La principal oportunidad de mejora se encuentra en la transición entre la **Pantalla Principal y la pantalla de Ofertas**, donde abandona el **38% de los usuarios**.

Sería recomendable investigar aspectos como:

* Claridad de la navegación.
* Tiempo de carga.
* Visibilidad de las ofertas.
* Diseño de la pantalla inicial.
* Mensajes.

Pequeñas mejoras en esta etapa podrían generar un impacto mucho mayor que modificar únicamente la tipografía.

---

## 📁 Código y Documentación

- [Notebook completo](./notebooks/sprint12%20proyecto.ipynb)
- [Código auxiliar](./src/)
