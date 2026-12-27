# Consultas PromQL con interpretación

Se analizó el tráfico del servicio de cálculo de factoriales mediante tres consultas en la pestaña **Query** de Prometheus. Las capturas corresponden a pruebas realizadas en distintos momentos. En las dos últimas consultas, cada punto de la gráfica resume los cinco minutos anteriores.

## 1. Total de peticiones recibidas

```promql
factorial_requests_total
```

El contador aumenta en una unidad cada vez que se recibe una petición en `/factorial`, incluidas las que terminan en error. Su valor representa el total acumulado desde el inicio del proceso.

En la vista **Table** se obtuvo un valor inicial de **1**, que coincide con la primera petición de prueba.

![Primera consulta en la vista Table con una petición registrada](imagenes-promql/image2.png)

Tras enviar más peticiones, se consultó la misma métrica en la vista **Graph**. El contador pasó de **1 a 7**, por lo que se recibieron **6 peticiones adicionales** durante el intervalo visible.

![Gráfica del contador con incrementos de 1 a 2, 3, 4 y 7](imagenes-promql/image13.png)

El último salto, de 4 a 7, agrupa tres peticiones. Prometheus recogía las métricas cada cinco segundos, de modo que varias solicitudes podían quedar registradas en un mismo escalón.

## 2. Latencia media por petición en milisegundos

```promql
1000 * rate(factorial_request_latency_seconds_sum[5m])
     / rate(factorial_request_latency_seconds_count[5m])
```

La serie `_sum` acumula el tiempo de procesamiento en segundos y la serie `_count` cuenta las peticiones medidas. La función `rate` estima el incremento medio por segundo de cada serie durante los últimos cinco minutos. Al dividir ambas tasas se obtiene el tiempo medio por petición en segundos. El factor 1000 lo convierte a milisegundos.

![Descenso de la latencia media hasta el valor señalado a las 20:33:12 UTC](imagenes-promql/image4.png)

Tras un descenso pronunciado, la media se estabilizó en torno a **0,139 ms por petición** a las 20:33:12 UTC. Se midió el tiempo de procesamiento dentro de la aplicación. El tiempo de comunicación entre el navegador y el servidor queda fuera de esta medición.

## 3. Tasa media de peticiones por minuto (R2)

```promql
rate(factorial_requests_total[5m]) * 60
```

Se utilizó el mismo contador de la primera consulta para estimar la intensidad del tráfico. La función `rate` calcula cuántas peticiones se recibieron de media por segundo durante los últimos cinco minutos. Al multiplicar por 60 se expresa esa media en peticiones por minuto.

![Aumento de la tasa desde cero hasta cerca de once peticiones por minuto](imagenes-promql/image12.png)

Tras enviar varias solicitudes seguidas, la tasa pasó de 0 a **10,99 peticiones por minuto** a las 20:15:05 UTC. El valor se mantuvo cerca de 11 durante el resto de la gráfica. Aunque se interrumpa el envío, las solicitudes recientes siguen contando hasta que salen de la ventana de cinco minutos. Por eso la tasa puede mantenerse estable durante una pausa.
