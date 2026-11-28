# Lab 1 · Decisión

## 1. Tabla de resultados

| Configuración | Aciertos | Inválidas | Tokens | Segundos | Costo estimado (USD) |
|---|---|---|---|---|---|
| cascada-armada | 20/20 | 0 | 18909 | 350.6 | 0.0 |
| nube-chico | 19/20 | 0 | 15833 | 202.7 | 0.0 |
| nube-grande | 20/20 | 0 | 5912 | 303.4 | 0.0 |

La tabla reproduce [el resumen de la ronda completa](resultados/resumen.md).
Cada configuración contiene los mismos 20 reclamos, de R01 a R20.
Se usaron `liquid/lfm-3-1.7b:free` y
`nvidia/nemotron-3-ultra-550b-a55b:free`, con las instrucciones del kit,
temperatura 0 y una pausa de ocho segundos entre llamadas.

La cascada se reconstruyó con `cascada --desde-resultados`. Para cada
reclamo toma la respuesta del chico cuando la categoría es válida y su
confianza es alta. En los demás casos utiliza la respuesta guardada del
grande y suma los recursos de ambos modelos.

Los precios de entrada y salida están configurados en cero. El costo
estimado es USD 0 en las tres configuraciones. Para comparar consumo
se utilizan tokens. Estimar el costo con modelos pagos requeriría sus
respectivas tarifas.

Los segundos son la suma de los tiempos registrados por el kit para las
solicitudes. Incluyen los reintentos y sus esperas dentro de la solicitud.
Las pausas de ocho segundos entre llamadas quedan fuera de esa medición.
El tiempo de la cascada es una reconstrucción a partir de las dos corridas.

Esta entrega utiliza la primera ronda completa. Un intento posterior de
repetición se interrumpió por la cuota diaria de OpenRouter y quedó
guardado localmente en `logs/`. Se eligió la ronda completa para el análisis.

## 2. Gráfico

![Aciertos contra gasto](resultados/grafico.svg)

Nube-grande obtuvo 20/20 aciertos con 5912 tokens, frente a 19/20 y
15833 tokens de nube-chico, por lo que se ubica más arriba y a la izquierda
en el gráfico. Frente a la cascada, alcanzó los mismos 20/20 aciertos con
menos tokens, 5912 frente a 18909, y menos tiempo registrado, 303.4 frente
a 350.6 segundos. El chico fue el más rápido, con 202.7 segundos, aunque
tuvo un error y consumió más tokens que el grande.

## 3. Casos importantes

### R12 · Desacuerdo de categoría

El cliente devolvió un producto defectuoso y el comercio afirma que ya
procesó la devolución, pero el dinero todavía no aparece.

| Configuración | Categoría | Confianza |
|---|---|---|
| nube-chico | error_tecnico | baja |
| nube-grande | reembolso_pendiente | alta |
| cascada-armada | reembolso_pendiente | alta |

La etiqueta esperada es `reembolso_pendiente`: el reclamo trata sobre el
dinero de una devolución que todavía no se acredita. El grande coincide
con esa etiqueta. La cascada escala por la confianza baja del chico y
corrige este caso.

### R19 · Diferencia de confianza y escalamiento

El cliente pregunta si puede solicitar un reembolso cuando el comercio
cerró y no responde.

| Configuración | Categoría | Confianza |
|---|---|---|
| nube-chico | consulta | baja |
| nube-grande | consulta | alta |
| cascada-armada | consulta | alta |

Ambos modelos coinciden con la etiqueta `consulta`. El texto pregunta
por la posibilidad de pedir un reembolso, sin afirmar que haya una
devolución ya procesada y pendiente de acreditación. La diferencia de
confianza provoca que la cascada consulte al grande, aunque el chico ya
había acertado.

Solo R12 presentó un desacuerdo de categoría en estos 20 reclamos.
R19 ilustra una diferencia de confianza. Los datos de esta ronda aportan
un único caso para el criterio que solicita dos desacuerdos de categoría.

## 4. Regla de ruteo de modelos

| Tarea | Modelo o configuración | Por qué se elige | Riesgo y privacidad | Cuándo escalar |
|---|---|---|---|---|
| Clasificar reclamos similares a los evaluados | nube-grande | Logró 20/20 aciertos con 5912 tokens, el menor consumo observado. | La prueba usa datos ficticios. Para reclamos reales se requiere verificar la política de datos y el proveedor autorizado. | Ante formato inválido, confianza baja o señales contradictorias, derivar a revisión humana. |
| Clasificación preliminar cuando se prioriza rapidez | nube-chico | Registró 202.7 segundos frente a 303.4 del grande, con 19/20 aciertos. | Existe riesgo de clasificación incorrecta, observado en R12. Se requiere una verificación posterior antes de tomar acciones sensibles. | Ante formato inválido o confianza baja, consultar al grande. |
| Revisión de reclamos ambiguos | Revisión humana | R17 y R20 conservaron confianza baja incluso con el grande. | Una clasificación puede influir en la atención de una sospecha de fraude o de un cobro duplicado. Se deben limitar los datos compartidos. | Revisar el contexto y los registros autorizados antes de actuar sobre cuentas o pagos. |

Para este conjunto se elige `nube-grande` como configuración inicial.
Logró la misma cantidad de aciertos que la cascada con menor consumo
y tiempo. La cascada escaló 9/20 casos y corrigió uno. Los otros ocho
escalamientos correspondieron a respuestas del chico ya correctas.

La decisión se limita a esta muestra y a estas ejecuciones. Para adoptar
una configuración en producción haría falta evaluarla con más reclamos
etiquetados por personas y repetir las mediciones de tiempo y consumo.

## 5. Lo que el chequeo no verifica

En esta ronda se observaron cero errores con confianza alta. El único
error fue R12 en el chico, que declaró confianza baja. Este resultado
describe los casos medidos y aporta evidencia limitada sobre el riesgo
de que un modelo se equivoque con confianza alta en otros reclamos.

El chequeo valida la categoría permitida y la confianza declarada.
La corrección semántica se evalúa después contra las etiquetas del CSV.
Los nueve escalamientos para corregir un solo error muestran que la
confianza baja también aparece en respuestas correctas.

Un chequeo mejor combinaría validación de formato con una evaluación
independiente, medida previamente contra etiquetas humanas. Se deberían
medir tanto los errores que deja pasar como los escalamientos
innecesarios. Los casos sensibles o ambiguos podrían requerir revisión
humana y consulta de registros autorizados.

La cascada armada supone que cada modelo respondería igual que en su
corrida guardada. Una ejecución nueva puede producir respuestas y
tiempos diferentes.
