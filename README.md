1. Descripción General del Proyecto

Este proyecto tiene como objetivo aplicar de manera integrada los conceptos fundamentales de inferencia estadística mediante el análisis de un estudio simulado sobre la relación entre horas de sueño y rendimiento académico en estudiantes universitarios.

Se desarrolla un proceso completo que incluye:

Formulación del problema bajo método científico

Modelación probabilística

Aplicación de distribuciones

Verificación empírica del Teorema del Límite Central

Estimación mediante intervalos de confianza

Contrastación de hipótesis

Evaluación del tamaño del efecto

El análisis se realiza mediante simulación controlada, garantizando reproducibilidad.

2. Problema de Investigación

Se plantea la siguiente pregunta:

¿Existe evidencia estadística de que dormir menos de 6 horas afecta negativamente el rendimiento académico?

3. Hipótesis

Hipótesis nula (H₀):
No existe diferencia significativa entre los promedios académicos de estudiantes que duermen menos de 6 horas y aquellos que duermen 6 horas o más.

Hipótesis alternativa (H₁):
El promedio académico de los estudiantes que duermen menos de 6 horas es inferior al de aquellos que duermen 6 horas o más.

4. Diseño Metodológico
4.1 Tipo de estudio

Estudio cuantitativo de simulación bajo muestreo aleatorio simple.

4.2 Tamaño muestral

Se simulan 120 estudiantes universitarios:

60 estudiantes con menos de 6 horas de sueño

60 estudiantes con 6 horas o más de sueño

4.3 Reproducibilidad

Se utiliza:
np.random.seed(42)

para garantizar resultados reproducibles.

5. Modelación Probabilística

Las variables analizadas son cuantitativas continuas:

Horas de sueño

Promedio académico

Se modelan mediante distribución normal debido a:

Naturaleza continua

Ausencia de conteos discretos

Fundamentación en el Teorema del Límite Central

Se calculan probabilidades empíricas y teóricas utilizando:

Intersección

Unión

Complemento

Función de distribución acumulada (CDF)
6. Teorema del Límite Central (TLC)

Se genera una distribución muestral de la media mediante:

1000 remuestreos

Tamaño muestral n = 30

Muestreo con reemplazo

Se verifica empíricamente que:

La distribución de la media es aproximadamente normal

Se analiza además el comportamiento para n = 10, 30 y 60, confirmando la reducción progresiva del error estándar.

7. Intervalos de Confianza

Se calculan intervalos de confianza para:

Media grupo < 6 horas

Media grupo ≥ 6 horas

Diferencia de medias

Niveles de confianza evaluados:

90%

95%

99%

Se observa ausencia de superposición entre intervalos, lo que sugiere diferencia estadísticamente significativa.

8. Test de Hipótesis

Se aplica prueba t para muestras independientes:

Nivel de significancia α = 0.05

Valor p < 0.05

Se rechaza H₀

Se confirma diferencia estadística entre grupos.

8. Test de Hipótesis

Se aplica prueba t para muestras independientes:

Nivel de significancia α = 0.05

Valor p < 0.05

Se rechaza H₀

Se confirma diferencia estadística entre grupos.
10. Conclusión General

Los resultados obtenidos entregan evidencia estadística sólida de que los estudiantes que duermen menos de 6 horas presentan, en promedio, un menor rendimiento académico.

El estudio integra coherentemente:

Modelación probabilística

Distribución muestral

Inferencia

Contraste de hipótesis

Demostrando dominio conceptual y aplicación técnica de la inferencia estadística.

11. Reproducibilidad

El proyecto es completamente reproducible ejecutando el notebook desde el inicio.

No se requiere archivo externo, ya que el dataset es generado mediante simulación controlada.

12. Herramientas Utilizadas

Python

NumPy

Pandas

Matplotlib

Seaborn

SciPy