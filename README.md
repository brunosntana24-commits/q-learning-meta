# Q-learning para trading de META

¿Puede un agente aprender cuándo entrar y salir de META y superar a una estrategia de comprar y mantener? En este proyecto académico usamos Python y Q-learning tabular para ponerlo a prueba. El objetivo no fue pronosticar el precio, sino decidir cuándo estar invertidos.

## Metodología

- **Datos:** precios de cierre ajustados de META, obtenidos de Yahoo Finance.
- **Estado del agente:** posición del precio respecto a su media móvil de 20 sesiones, RSI de 14 sesiones, volatilidad de 20 sesiones y posición actual.
- **Acciones y recompensa:** el agente decide quedar dentro o fuera de META. Si queda invertido, recibe el rendimiento de la sesión siguiente. Si cambia de posición, se descuenta un costo simulado de 0.25 %.
- **Evaluación:** entrenamos con datos de 2013 a 2020 durante 500 episodios. Después dejamos fija la política y la comparamos con comprar y mantener en el periodo 2021–2026.

## Resultados de la corrida guardada

| Métrica en validación | Q-learning | Comprar y mantener |
|---|---:|---:|
| Rendimiento acumulado | 31.04 % | 137.21 % |
| Caída máxima | −75.75 % | −76.74 % |
| Ratio de Sharpe | 0.32 | 0.56 |

El agente terminó **106.17 puntos porcentuales** por debajo de la referencia y tuvo una caída máxima similar. En esta corrida, la política no mostró una ventaja frente a comprar y mantener.

## Limitación y siguiente paso

La última recompensa del entrenamiento usa el primer cierre del periodo de validación. Para evitar esa fuga de información, el siguiente paso es excluir esa observación, volver a entrenar y repetir la comparación antes de sacar conclusiones más generales.

## Archivos

- [Notebook del proyecto](AxR_trading_META.ipynb): código, gráficas y resultados. Para ejecutarlo, descarga el archivo, ábrelo en Google Colab y corre las celdas en orden.
- [Póster del proyecto](Poster_AxR_META_Verde.pdf): resumen visual de la metodología y los resultados.

**Autores:** Bruno Santana Rodríguez y Mariano Pérez Hernández.  
Proyecto de Aprendizaje por Refuerzo en Estrategias Financieras, Universidad de Guadalajara (CUGDL). Simulación académica; no es una recomendación de inversión.
