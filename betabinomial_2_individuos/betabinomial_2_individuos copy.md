## Escenario con solo dos individuos (sano y enfermo) y múltiples posiciones comunes en el ADN. 

En lugar de modelar grupos con variabilidad entre individuos, compararamos las distribuciones de metilación entre los dos individuos a lo largo de esas posiciones. Esto requiere distribuciones que puedan capturar las características de los datos en cada posición y herramientas estadísticas para detectar diferencias. Te proporcionaré una explicación detallada sobre las distribuciones adecuadas, cómo usar momentos para describirlas, y cómo analizar las diferencias, con ejemplos prácticos y visualizaciones.

---

### 1. Contexto y características de los datos
- **Datos**: Tienes niveles de metilación (proporciones entre 0 y 1) en varias posiciones comunes para dos individuos: sano (S) y enfermo (E). Por ejemplo, 50 posiciones con lecturas \( n \) (digamos \( n = 100 \) por posición).
- **Objetivo**: Describir las distribuciones de metilación por posición y detectar diferencias entre S y E.
- **Desafíos**:
  - Con solo dos individuos, no hay variabilidad interindividual dentro de cada "grupo", pero sí variabilidad entre posiciones.
  - Los datos pueden mostrar sobre-dispersión debido a ruido biológico o técnico.
  - Las proporciones sugieren distribuciones acotadas entre 0 y 1.

---

### 2. Distribuciones adecuadas

#### Distribución Binomial
- **Descripción**: Modela el número de sitios metilados (\( y \)) en \( n \) lecturas como éxitos independientes con probabilidad \( p \).
- **Función**: \( P(Y = y | n, p) = \binom{n}{y} p^y (1 - p)^{n - y} \)
- **Media**: \( E[Y] = n \cdot p \)
- **Varianza**: \( Var(Y) = n \cdot p \cdot (1 - p) \)
- **Aplicación**: Útil si asumes que \( p \) es constante por posición, pero subestima la variabilidad en datos reales de metilación.

#### Distribución Beta
- **Descripción**: Modela proporciones o probabilidades directamente (valores entre 0 y 1) con flexibilidad para diferentes formas.
- **Función de densidad**: \( f(p | \alpha, \beta) = \frac{p^{\alpha - 1} (1 - p)^{\beta - 1}}{B(\alpha, \beta)} \), \( 0 \leq p \leq 1 \)
- **Media**: \( E[p] = \frac{\alpha}{\alpha + \beta} \)
- **Varianza**: \( Var(p) = \frac{\alpha \beta}{(\alpha + \beta)^2 (\alpha + \beta + 1)} \)
- **Aplicación**: Describe la distribución de \( p \) (proporción de metilación) por posición, capturando variabilidad entre posiciones.

#### Distribución Beta-Binomial (extensión)
- **Descripción**: Combina Binomial y Beta, permitiendo que \( p \) varíe por posición según una Beta, ideal para sobre-dispersión.
- **Función**: \( P(Y = y | n, \alpha, \beta) = \binom{n}{y} \frac{B(y + \alpha, n - y + \beta)}{B(\alpha, \beta)} \)
- **Media**: \( E[Y] = n \cdot \frac{\alpha}{\alpha + \beta} \)
- **Varianza**: \( Var(Y) = n \cdot \frac{\alpha \beta}{(\alpha + \beta)^2} \cdot \frac{\alpha + \beta + n}{\alpha + \beta + 1} \)
- **Aplicación**: Modela el número de sitios metilados por posición, considerando variabilidad en \( p \) entre posiciones.

#### Elección recomendada
Dado que tienes múltiples posiciones y solo dos individuos, la **distribución Beta** es adecuada para modelar las proporciones de metilación (\( p \)) por posición para cada individuo. Luego, puedes usar la **Beta-Binomial** para modelar los conteos (\( y \)) si deseas analizar la variabilidad dentro de cada posición (basada en \( n \) lecturas). Compararás los parámetros (\( \alpha \), \( \beta \)) entre S y E para detectar diferencias.

---

### 3. Uso de momentos para describir las distribuciones
Los momentos te ayudan a resumir y comparar las distribuciones de metilación:
- **Primer momento (media)**: \( E[p] = \frac{\alpha}{\alpha + \beta} \). Indica el nivel promedio de metilación por posición.
- **Segundo momento central (varianza)**: \( Var(p) = \frac{\alpha \beta}{(\alpha + \beta)^2 (\alpha + \beta + 1)} \). Mide la dispersión de \( p \) entre posiciones.
- **Tercer momento central (asimetría)**: Relacionado con \( \frac{2 (\beta - \alpha) \sqrt{\alpha + \beta + 1}}{(\alpha + \beta + 2) \sqrt{\alpha \beta}} \). Indica si la distribución de \( p \) está sesgada (e.g., más cerca de 0 o 1).
- **Cuarto momento central (curtosis)**: Refleja la "pesadez" de las colas, útil para detectar valores extremos de metilación.

Comparar estos momentos entre S y E por posición te permitirá identificar diferencias en nivel, dispersión o forma.

---

### 4. Ejemplos prácticos

#### Datos simulados
Supongamos 5 posiciones comunes con \( n = 100 \) lecturas por posición. Los conteos de sitios metilados son:
- **Sano (S)**: [12, 15, 10, 20, 8]
- **Enfermo (E)**: [25, 28, 22, 30, 15]
Proporciones: \( p_S = [0.12, 0.15, 0.10, 0.20, 0.08] \), \( p_E = [0.25, 0.28, 0.22, 0.30, 0.15] \).

#### Ejemplo 1: Ajuste de la distribución Beta por posición
- **Posición 1**:
  - \( p_S = 0.12 \), \( p_E = 0.25 \).
  - Ajustamos una Beta usando el método de momentos:
    - Para S: Media = 0.12, varianza aproximada (basada en datos simulados) ≈ 0.001. Resolviendo \( \frac{\alpha}{\alpha + \beta} = 0.12 \) y \( \frac{\alpha \beta}{(\alpha + \beta)^2 (\alpha + \beta + 1)} \approx 0.001 \), estimamos \( \alpha \approx 5 \), \( \beta \approx 35 \).
    - Para E: Media = 0.25, varianza ≈ 0.0015, estimamos \( \alpha \approx 10 \), \( \beta \approx 30 \).
  - Momentos:
    - S: Media = 0.12, Varianza ≈ 0.003, Asimetría positiva (sesgo hacia 0).
    - E: Media = 0.25, Varianza ≈ 0.004, Asimetría menos pronunciada.

- **Gráfico Beta para Posición 1**:
![alt text](chart_beta_pos1.png "chart_beta_pos1")
  Este gráfico muestra que E tiene una distribución desplazada hacia proporciones más altas, con mayor varianza.

#### Ejemplo 2: Ajuste de la Beta-Binomial por posición
- **Posición 1** (usando \( n = 100 \)):
  - S: \( y = 12 \), ajustamos \( \alpha \approx 5 \), \( \beta \approx 35 \).
  - E: \( y = 25 \), ajustamos \( \alpha \approx 10 \), \( \beta \approx 30 \).
  - Gráfico Beta-Binomial:
    ![alt text](chart_betabinomial_pos1.png "chart_betabinomial_pos1")
  - Observación: La Beta-Binomial de E está desplazada hacia valores más altos (alrededor de 25), reflejando mayor metilación.

#### Ejemplo 3: Comparación entre posiciones
- Calcula los momentos por posición para S y E (e.g., media y varianza de \( p \)).
- Usa una prueba estadística (e.g., test de Kolmogorov-Smirnov o diferencia en medias de Beta) para cada posición.
- Resultado esperado: Posiciones con diferencias significativas en \( \alpha \) y \( \beta \) indican cambios epigenéticos asociados a la enfermedad.

---

### Conclusiones
- **Análisis por posición**: Con solo dos individuos, puedes mapear un "perfil de metilación" y detectar posiciones diferencialmente metiladas.
- **Visualización avanzada**: Usa mi canvas para trazar gráficos Beta-Binomial para todas las posiciones, coloreando las diferencias significativas.
- **Siguiente paso**: Si tienes datos reales, ajusta \( \alpha \) y \( \beta \) con software (e.g., R con `fitdistrplus`) y realiza pruebas estadísticas.
