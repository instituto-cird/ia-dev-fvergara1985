# AI_USAGE.md · Registro de uso de IA

> Este archivo documenta el **origen** del trabajo: qué hizo la IA, qué hizo la persona y cómo se verificó. Se completa en cada laboratorio. En las revisiones y en la defensa final se puede preguntar por cualquier entrada. El formato es un criterio del programa.

## Cuándo registrar

**Se registra cuando hubo una decisión, no cuando hubo un autocompletado.**

Se registra si:
- El pedido se reescribió tres veces o más hasta obtener el resultado
- La salida no funcionó al primer intento y hubo que depurarla
- Se aceptó un diseño que la persona no había pensado antes
- Se **rechazó** una sugerencia (por seguridad, rendimiento o corrección)
- La IA **inventó** algo (librería, función, dato) y se detectó
- Un agente modificó varios archivos o ejecutó comandos
- Se usó IA para diagnosticar un error

No hace falta registrar el autocompletado de un `import`, de un nombre de variable o de un bloque que la persona iba a escribir de todos modos.

> **Regla práctica:** si dentro de tres meses no se va a recordar por qué el código quedó así, se registra.

## Niveles de autonomía

Se usan los cinco niveles de Feng, McDonald y Zhang (2025), definidos por el rol de la persona frente al agente: **1 operador** (la persona planifica y ejecuta; la IA sugiere a pedido) · **2 colaborador** (trabajo compartido; la persona puede tomar el control) · **3 consultor** (el agente planifica y ejecuta; la persona orienta en momentos clave) · **4 aprobador** (el agente trabaja solo; la persona destraba bloqueos y aprueba acciones importantes) · **5 observador** (la persona solo revisa el registro o detiene al agente).

Fuente: Feng, K. J. K., McDonald, D. W. y Zhang, A. X. (2025). *Levels of Autonomy for AI Agents*. arXiv:2506.12469. Preprint sin revisión por pares.

---

## Entradas

### Entrada 000 · Lab 0 · Onboarding

| Campo | Detalle |
|---|---|
| Fecha | 2026-11-10 |
| Herramienta | ChatGPT |
| Nivel de autonomía | 1 operador |
| Para qué se usó | Comprender la instalación del entorno y el flujo de trabajo del Lab 0. |
| Qué hizo la IA | Explicó cómo instalar uv en Windows, configurar las extensiones y el intérprete en VS Code, interpretar las verificaciones y crear la rama del laboratorio.  |
| Qué hubo que corregir o rehacer | La búsqueda inicial de Ruff se realizó en el panel de búsqueda de archivos. Se corrigió usando el panel de Extensiones. También fue necesario habilitar la confianza en la carpeta para activar Python. |
| Cómo se verificó | Ejecuté las 37 pruebas con resultado satisfactorio y verify_setup.sh con 27 verificaciones aprobadas, 0 errores y 1 advertencia opcional por Docker. Revisé los cambios del README con git diff. |
| Qué decisión fue propia |  Elegí construir un sistema comercial y ejecuté personalmente los comandos y los cambios del README.  |
| Commit o PR |  https://github.com/instituto-cird/ia-dev-fvergara1985/pull/1 |

### Entrada 002 · Lab 1 · Corridas y decisión

| Campo | Detalle |
|---|---|
| Fecha | 2026-11-27 |
| Herramienta | ChatGPT / Codex |
| Nivel de autonomía | 3 consultor |
| Para qué se usó | Comprender la ejecución del kit, repetir la evaluación de los 20 reclamos y preparar una decisión basada en una ronda completa. |
| Qué hizo la IA | Explicó cómo copiar el kit y cargar la clave según la terminal utilizada. Respaldó los resultados anteriores en logs/ y ejecutó una repetición con guardado por reclamo y esperas mayores ante errores 429. Completó 20 casos nuevos del chico y 11 del grande. Tras la elección de la persona, verificó la primera ronda completa y redactó lab1/DECISION.md a partir de sus tres CSV, resumen y gráfico. |
| Qué hubo que corregir o rehacer | La conexión desde el entorno restringido requirió autorización de red. El proveedor chico presentó saturación intermitente. OpenRouter agotó la cuota diaria y la repetición quedó con nueve casos del grande pendientes. La auditoría detectó CVE-2026-126360 en opentelemetry-api 1.45.1; se actualizó únicamente ese paquete a 1.45.2 en uv.lock, según la consigna. Tras sincronizar se restauró el extra ui que estaba instalado. |
| Cómo se verificó | Se comprobaron los 20 identificadores de cada CSV de la ronda elegida, sus etiquetas, los cálculos de la cascada y los tres puntos del gráfico. La tabla elegida contiene chico 19/20, grande 20/20 y cascada 20/20. Se identificó un único desacuerdo de categoría, R12, y una diferencia de confianza en R19. Aprobaron uv lock --check, Ruff, mypy y Bandit. Pytest obtuvo 46 passed, 3 skipped y 100 % de cobertura. La auditoría final informó que no encontró vulnerabilidades conocidas. |
| Qué decisión fue propia | La persona solicitó repetir las corridas completas y luego eligió utilizar la primera ronda completa para terminar la entrega, al agotarse la cuota de OpenRouter. |
| Commit o PR | Pendiente de preparar el commit y abrir el pull request del Lab 1. |

<!-- Copiar el bloque de la entrada para cada nueva (001, 002…) -->

---

## Resumen por laboratorio

Al cerrar cada laboratorio se completa una fila. Al final del programa, cada participante tiene sus propios números de **autonomía** y **retrabajo**, dos métricas que aparecen en descripciones de puestos de equipos que trabajan con agentes (revisadas por el programa en 2026, uso interno).

| Lab | Entradas | Nivel más usado | Parte hecha por el agente (aprox. %) | Parte que hubo que rehacer (aprox. %) |
|---|---|---|---|---|
| Lab 0 | | | | |
| Lab 1 | | | | |
| Lab 2 | | | | |
| Lab 3 | | | | |
| Lab 4 | | | | |
