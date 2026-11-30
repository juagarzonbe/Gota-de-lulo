# Simulador de la gota del lulo con clima real

Proyecto final del curso **Manejo Integrado de Enfermedades**, Facultad de Ciencias Agrarias, Universidad Nacional de Colombia, sede Bogotá.

**Autor:** Juan Diego Garzón Beltrán

## De qué se trata

La gota o tizón tardío del lulo (*Solanum quitoense*) la causa *Phytophthora infestans*. Este repositorio tiene un simulador sencillo de la epidemia y lo evalúa con datos reales de clima. La evaluación sigue la lógica de Olivoto et al. (2022), que evaluaron el paquete pliman.

El simulador usa un modelo logístico diario. La tasa de progreso depende de cuatro cosas:

- la temperatura media del día;
- la humedad relativa media;
- las horas con humedad relativa ≥ 90 %;
- el manejo.

Con eso se hacen cuatro evaluaciones:

| Paso | Pregunta | Equivalente en Olivoto et al. (2022) |
|---|---|---|
| 3 | ¿El simulador ordena el riesgo igual que un modelo de referencia (Blitecast)? | Concordancia con un método de referencia |
| 4 | ¿Cuánto cambian los resultados si cambian los parámetros supuestos? | Efecto del usuario |
| 5 | ¿Qué se pierde si solo hay clima diario y no por hora? | Efecto de la resolución de la imagen |
| 6 | ¿Cuántas aplicaciones se ahorran si se aplica según el riesgo y no por calendario? | Aplicación práctica |

## Datos

Los datos son del IDEAM y se descargaron del portal DHIME. Vienen de la estación **Zuluaga AUT [21065040]**, en Garzón (Huila): latitud 2,2525, longitud −75,5294.

- Temperatura del aire a 2 m, horaria
- Humedad relativa del aire a 2 m, horaria
- Precipitación, diaria

Se usan tres periodos con al menos 95 % de datos completos:

| Periodo | Fechas |
|---|---|
| P1 | 1 feb – 31 jul 2023 |
| P2 | 1 ene – 30 abr 2024 |
| P3 | 1 sep – 30 nov 2024 |

## Estructura

```
gota-lulo/
├── datos/
│   ├── crudos/        archivos tal como salen de DHIME (.xlsx)
│   └── limpios/       datos depurados por hora y por día (.csv)
├── R/
│   ├── funciones_modelo.R         el simulador (favorabilidad, tasa, simulación, AUDPC)
│   ├── 01_leer_limpiar.R          lectura, control de calidad y resumen diario
│   ├── 02_simular_periodos.R      epidemia en los tres periodos, con y sin manejo
│   ├── 03_comparar_blitecast.R    concordancia con Blitecast
│   ├── 04_sensibilidad.R          sensibilidad a los parámetros
│   ├── 05_horario_vs_diario.R     clima por hora frente a clima diario
│   └── 06_estrategias_manejo.R    calendario frente a aplicación según riesgo
└── resultados/        tablas (.csv) y figuras (.png)
```

## Cómo reproducirlo

1. Abrir el proyecto en RStudio. La carpeta `gota-lulo` debe ser el directorio de trabajo.
2. Instalar los paquetes una sola vez:
   ```r
   install.packages(c("readxl", "dplyr", "tidyr", "lubridate", "readr", "ggplot2", "tibble"))
   ```
3. Correr los scripts en orden, del `01` al `06`. Cada uno guarda sus tablas y figuras en `resultados/`. Los valores esperados están escritos en los comentarios de cada script.

## Resultados principales

- **Concordancia con Blitecast:** correlación de Spearman diaria de 0,92. Por semanas, ρ = 0,97 y kappa = 0,96.
- **Sensibilidad:** la susceptibilidad del material (V) es el parámetro que más mueve el AUDPC, seguida del inóculo inicial (S0) y de la tasa máxima (r0).
- **Clima diario frente a clima por hora:** la tasa diaria concuerda bien (CCC = 0,988). Aun así, el AUDPC se sobreestima en 17–23 % en los periodos más secos.
- **Manejo:** aplicar según el riesgo del simulador usó 7–11 aplicaciones en 90 días y redujo el AUDPC en 83–91 %. El calendario semanal usó 13 aplicaciones y lo redujo en 89–93 %.

## Limitaciones

- La concordancia con Blitecast es alta en parte porque los dos modelos usan las horas con HR ≥ 90 %. Muestra que el simulador ordena el riesgo de forma coherente; no es una validación en campo.
- Los parámetros del modelo son supuestos tomados de la literatura de *P. infestans*. Habría que medirlos en lulo.
- La estación está a 1270 m de altitud, por debajo de la zona típica del lulo (1600–2400 m). Sus temperaturas medias (20–22 °C) sí caen dentro del rango del cultivo.
- La regla de aplicación del simulador se evalúa con el mismo simulador. Muestra un potencial de ahorro, no un ahorro comprobado.

## Referencias

- Krause, R. A., Massie, L. B., & Hyre, R. A. (1975). Blitecast: a computerized forecast of potato late blight. *Plant Disease Reporter*, 59, 95–98.
- Olivoto, T., Andrade, S. M. P., & Del Ponte, E. M. (2022). Measuring plant disease severity in R: introducing and evaluating the pliman package. *Tropical Plant Pathology*, 47, 95–104.
