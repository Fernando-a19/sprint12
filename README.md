# ¿Dónde se pierden nuestros clientes? Análisis del embudo y test A/A/B del nuevo diseño UX

## 📋 Contexto del Proyecto

Trabajamos en una empresa emergente que vende productos alimenticios. El objetivo es investigar el comportamiento de los usuarios en la aplicación para identificar oportunidades de mejora.

El equipo de diseño quiere cambiar las fuentes de la aplicación, pero la gerencia tiene dudas sobre si esto afectará negativamente la experiencia del usuario. Para tomar una decisión basada en datos, decidimos ejecutar un **test A/A/B** que compara:
- **Grupo A (Control 1):** Fuentes antiguas
- **Grupo A (Control 2):** Fuentes antiguas  
- **Grupo B (Prueba):** Fuentes nuevas

## 🎯 Preguntas a Responder

1. **¿Cuál es el embudo de conversión?**
   - ¿Cómo los usuarios avanzan desde la pantalla inicial hasta completar la compra?
   - ¿En qué etapas se pierden más usuarios?
   - ¿Cuántos usuarios realmente llegan a la etapa de pago?

2. **¿El cambio de fuentes afecta el comportamiento?**
   - ¿Hay diferencias significativas entre el Grupo B (nuevas fuentes) y los Grupos A (fuentes antiguas)?
   - ¿Los dos Grupos de Control son comparables? (validación del test)

## 🔧 Mi Proceso

**Preparación de datos:**
- Estandaricé columnas, convertí timestamps y normalicé eventos
- Eliminé duplicados para garantizar un análisis limpio sin sesgos

**Análisis exploratorio (EDA):**
- Validé cantidad de eventos, usuarios únicos y período de cobertura
- Identifiqué que los datos más antiguos tenían inconsistencias, filtré al período completo (2019-08-01 a 2019-08-07)

<img width="420" height="355" alt="Cobertura temporal" src="https://github.com/user-attachments/assets/e53c1c25-fec6-40ab-88b8-9368b6da39be" />

- Perdí 2,826 registros pero mantuve validez comparativa entre grupos

**Análisis del embudo:**
- Cuantifiqué la secuencia lógica: Pantalla Principal → Ofertas → Carrito → Pago
- Identifiqué que el tutorial era independiente del flujo principal
- Medí proporción de usuarios por evento y caída entre etapas

<img width="440" height="420" alt="Embudo conversión" src="https://github.com/user-attachments/assets/a2afdbc3-f9e0-4433-a4d3-5403e8d80a15" />

**Validación del test A/A/B:**
- Validé comparabilidad entre grupos (A vs A vs B)

<img width="430" height="420" alt="Comparación grupos" src="https://github.com/user-attachments/assets/82a70c52-2e27-433e-a7dc-cd2e7fa83e62" />

- Realicé 12 pruebas de hipótesis (4 eventos × 3 comparaciones)
- Usé α = 0.05 y α = 0.1 para evaluar significancia

## 📊 Resultados

### Métricas principales del embudo:
- **Mayor caída identificada:** 38% entre la etapa A y B  
- **Tasa de conversión final:** 46.97% completó todo el recorrido  
- **Diferencia entre grupos:** Solo 2,231 observaciones de variación sobre ~75,000 usuarios (sin sesgo)

### Conclusión de pruebas estadísticas:

Se realizaron pruebas de hipótesis para cada evento en cada comparación entre grupos. Considerando 4 eventos y 3 comparaciones (246–247, 247–248 y 246–248), se ejecutaron un total de **12 pruebas estadísticas**.

Con un nivel de significancia de **α = 0.05**, no se detectaron diferencias estadísticamente significativas entre los grupos en ninguno de los eventos analizados.

Un nivel de significancia de **α = 0.1** implicaría aceptar una probabilidad del 10% de cometer un error tipo I (falso positivo). No obstante, el **p-value más bajo obtenido fue 0.105342**, valor superior tanto a 0.05 como a 0.1. Por lo tanto, incluso al aumentar el nivel de significancia, ninguna prueba resultaría significativa.

**En consecuencia:** No existe evidencia estadística suficiente para afirmar que el cambio de fuentes genere un efecto significativo en el comportamiento de los usuarios.

## 💡 Recomendaciones

1. **Sobre el cambio de fuentes:** El nuevo diseño no mostró impacto estadísticamente significativo. Se recomienda revertir el cambio por ahora, a menos que existan otras razones de negocio que justifiquen mantenerlo.

2. **Enfoque en optimización:** La mayor oportunidad está en la etapa A→B donde se pierden el 38% de los usuarios. Se sugiere investigar qué causas generan esta caída y ejecutar mejoras específicas en esa etapa.

## 📁 Código y Documentación

- [Notebook completo](./notebooks/sprint12%20proyecto.ipynb)
- [Código auxiliar](./src/)

---

**Stack:** Python • Pandas • NumPy • Matplotlib • SciPy (pruebas estadísticas)
