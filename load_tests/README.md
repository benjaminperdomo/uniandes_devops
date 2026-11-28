# Pruebas de carga — entrega 4

Pruebas de carga con Locust contra la API desplegada en AWS Fargate, a través del
balanceador `http://blacklist-alb-252943503.us-east-2.elb.amazonaws.com`. Sirven
para generar tráfico y analizar en New Relic (`blacklist-api-prod`) el tiempo de
respuesta, la base de datos, el Apdex, los errores y las alertas.

## Resultados (27 de noviembre de 2026)

Las tres corridas se ejecutaron el 27/11/2026 (hora de Colombia, UTC−5):

| Corrida | Ventana | Solicitudes | Fallos | Media | p95 |
|---|---|---:|---:|---:|---:|
| normal | 12:22:24 – 12:30:25 | 959 | 0 | 125,29 ms | 150 ms |
| stress | 12:35:41 – 12:50:42 | 22.501 | 0 | 129,73 ms | 180 ms |
| errors | 12:53:27 – 13:02:28 | 2.143 | 827 intencionales | 117,77 ms | 130 ms |

- **Estrés:** llegó a 100 usuarios concurrentes y unas 47 solicitudes por segundo
  sin fallos ni saturación sostenida. No se determinó la capacidad máxima.
- **Errores:** los 827 fallos son los esperados: 492 respuestas 400 (JSON inválido)
  y 335 respuestas 401 (sin token). No hubo fallos inesperados.
- **Tiempos:** Locust mide desde el cliente, así que incluye la red. En New Relic,
  el tiempo medido en el servidor fue de unos 8 ms en promedio.
- **New Relic:** los 401 se registran como error (`NoAuthorizationError`); los 400
  no, porque la aplicación los devuelve como respuesta normal. La condición
  *Tasa de errores alta* se activó a las 13:00 (advertencia) y a las 13:02 (crítico),
  y se cerró sola a las 13:08.
- Un intento previo con un token mal formado (12:32) se excluyó de los resultados.

## Escenarios

| Escenario | Duración | Usuarios concurrentes por etapa |
|---|---:|---|
| normal | 8 min | 2 (1 min), 5 (6 min), 2 (1 min) |
| stress | 15 min | 5 (1 min), 10 (2 min), 25 (2 min), 50 (2 min), 100 (6 min), 5 (2 min) |
| errors | 9 min | 5 (1 min normal), 10 (6 min errores), 5 (2 min recuperación) |

Entre tareas hay una pausa aleatoria de 1–3 segundos; usuarios concurrentes no
equivale a solicitudes por segundo. Las respuestas lentas reducen el ritmo
efectivo. No se sube de 100 usuarios automáticamente.

Normal y estrés: 90 % de las tareas consulta `GET /blacklists/<email>` (BD) y 10 %
consulta `/health`. Cada usuario crea al iniciar una fila sintética mediante
`POST /blacklists` y luego comprueba su contenido. Las escrituras de preparación
quedan identificadas como `SETUP` en las estadísticas; se deben excluir al analizar
el tramo estable. En una ejecución completa se crean aproximadamente 5, 100 y 10
filas respectivamente. No hay endpoint DELETE: los datos permanecen en la BD y
se identifican por `blocked_reason = Synthetic Locust entrega4 <run_id>` y
correos `load-<uuid>@example.com`.

Errores: durante los seis minutos centrales, 30 % de las tareas envía JSON inválido
(400), 20 % omite el token (401), 40 % consulta la BD correctamente y 10 % consulta
salud. No se modifica la aplicación, no se apaga RDS y no se provocan errores 500.
Los errores esperados aparecen como fallos de Locust con prefijo
`INTENTIONAL_HTTP_`; `run.json` separa fallos esperados e inesperados.

## Instalación (Python 3.11 o superior)

Desde esta carpeta:

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

El token debe ser un JWT válido firmado con la clave del ambiente objetivo.
La API no expone un login HTTP. No guardar JWT ni claves en Git, capturas o CSV.

## Revisar el plan sin enviar tráfico

```sh
python run.py normal --host http://blacklist-alb-252943503.us-east-2.elb.amazonaws.com
python run.py stress --host http://blacklist-alb-252943503.us-east-2.elb.amazonaws.com
python run.py errors --host http://blacklist-alb-252943503.us-east-2.elb.amazonaws.com
```

El host no está fijado en el script; se pasa en cada ejecución.

## Ejecución

En zsh, introducir el JWT sin mostrarlo ni guardarlo en el historial:

```sh
read -rs 'BLACKLIST_TOKEN?JWT del ambiente: '
export BLACKLIST_TOKEN
printf '\n'
python run.py normal --host http://blacklist-alb-252943503.us-east-2.elb.amazonaws.com --execute
```

Abrir http://127.0.0.1:8089 y pulsar **Start**. Si no se configuró `BLACKLIST_TOKEN`,
introducir el JWT en el campo protegido **Blacklist token** de la interfaz antes de
Start; no pasarlo como argumento de la línea de comandos. El perfil controla los
usuarios, el ritmo de ingreso y el final automático. `--execute` abre la interfaz
pero no inicia la carga por sí solo. No usar autostart, headless ni workers
distribuidos.

Una corrida por lanzamiento. Al terminar, guardar capturas y pulsar Ctrl+C para
cerrar Locust y generar el HTML. Repetir con `stress` y `errors`, dejando entre
corridas al menos 5 minutos para que se recuperen las métricas y las alertas.
Al finalizar todas: `unset BLACKLIST_TOKEN`.

Ante una degradación que afecte a otros usuarios del ambiente, detener con **Stop**;
Ctrl+C termina el proceso. No continuar a estrés si la corrida normal falla en
autenticación o preparación. El script detiene la corrida si una petición normal
devuelve 401/422 o si falla la creación de su dato de prueba: es un problema de
preparación, no de capacidad.

## Evidencia y análisis

Resultados: `results/<fechaUTC>-<escenario>/` (ignorada por Git): CSV de
estadísticas, historial, fallos, excepciones, `report.html` al cerrar y `run.json`
con inicio/fin UTC, host, etapas, run_id y contadores. No contiene el JWT ni
cuerpos de respuesta.

Para cada corrida:

1. Antes de Start: captura del escenario y el host, sin token visible.
2. En el tramo estable o de máxima carga: capturas **Statistics**, **Charts** y
   **Failures** de Locust con usuarios, RPS, p95/p99 y tasa de fallos.
3. Al finalizar: estadísticas y archivos exportados antes de cerrar.
4. En New Relic, seleccionar el inicio y el fin UTC de `run.json` (la interfaz
   muestra las horas en UTC): resumen de APM, Transactions, Databases, Apdex,
   Errors y dashboard.
5. Si se abre un incidente, capturar la condición, el umbral, la hora de apertura
   y cierre y el correo recibido.

## Validación offline (no hace llamadas HTTP)

```sh
python -m unittest -v test_offline.py
python -m locust -f locustfile.py --list
```

Prueba límites y finalización de etapas, host, bloqueo de arranque accidental,
validación de respuestas y separación de errores intencionales.

Referencia oficial: https://docs.locust.io/en/stable/configuration.html
API: https://docs.locust.io/en/stable/api.html
