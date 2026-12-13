# Valle de Azapa: paquete turístico

Todo el contrato (rutas, campos, puertos, capacidades) vive en `config.json`: **no lo edites**.

## Cómo se corre

    python3 iniciar.py     # levanta todo y lo reinicia si algo se cae
    python3 prueba.py      # verificador automático; escribe salida.txt

## Archivos que debes completar (busca `TODO`)

- `bloqueo.py`, `servicio.py` (los 3 servicios son el mismo programa)
- `orquestador.py`, `gateway.py`
- `lamport.py` (módulo extra: Relojes lógicos de Lamport)

Al terminar, **agrega al final de este README** los integrantes del grupo, el reparto de tareas y la comparación teórica pedida en el enunciado técnico.

Los demás archivos ya vienen resueltos y no se modifican (`mini.py`, `almacen.py`, `cfg.py`, `wscliente.py`, `pantalla.py`, `cliente.py`, `iniciar.py`, `prueba.py`).

## Servicios

| id | puerto | ruta base | BD | capacidad |
|---|---|---|---|---|
| guia | 4101 | /guias | sql | 3 |
| vehiculo | 4102 | /vehiculos | kv | 4 |
| alojamiento | 4103 | /alojamientos | sql | 3 |

---

## Grupo A3 · Sección A

| Integrante | Usuario de GitHub |
|---|---|
| Israel Andrés Tebes Pomatanta | Isr4el2704 |
| Alex Marcelo Muñoz Butron | Adsmi12 |
| Cristóbal Ignacio Hernández Gutiérrez | Tobaltguino |

Resultado de `prueba.py`: **20 de 20 verificaciones** (ver `salida.txt`).

## Reparto de tareas

Cada integrante trabajó en su propia rama y la unió a `main` con un pull request. Después, los tres revisamos el proyecto completo para poder explicarlo en la defensa.

| Integrante | Rama | Archivos y funciones | Verificaciones |
|---|---|---|---|
| Cristóbal Hernández | `feature/bloqueo-y-servicios` | `bloqueo.py` (`con_bloqueos`) y `servicio.py` (`reservar`, `liberar`, `emitir`, `notificar`) | 05, 06, 07, 08, 09 |
| Alex Muñoz | `feature/saga-y-recuperacion` | `orquestador.py`: `llamar_paso`, `correr_saga` y `recuperar` | 04, 10, 11, 12, 13, 14, 16 |
| Israel Tebes | `feature/gateway-y-lamport` | `lamport.py` (`tick`, `recibir`, `valor`), `gateway.py` (`clave_valida`, `cuerpo_valido`, `reenviar`) y en `orquestador.py`: `registrar`, `difundir` y `al_conectar` | 01, 02, 03, 15, E1–E4 |

## Decisiones de implementación

**Servicios y bloqueos (`servicio.py`, `bloqueo.py`)**
- Cada operación queda guardada en el almacén del servicio con su estado (`RESERVADO`, `LIBERADO`, `RECHAZADO`, `EMITIDO` o `NOTIFICADO`). Si llega repetida, se responde lo mismo que la primera vez sin volver a tocar los cupos. Eso es la idempotencia por `id_reserva`.
- Todo el ciclo de leer cupos, validar y guardar corre dentro de `con_bloqueos`, con una clave por operación (`op:<id>`) y una por recurso (`rec:<nombre>`). Así dos peticiones nunca leen el mismo cupo a la vez.
- `con_bloqueos` quita las claves repetidas y las **ordena** antes de tomarlas. Como todas las peticiones piden los candados en el mismo orden, dos reservas cruzadas (`[x, y]` y `[y, x]`) no pueden quedar esperándose entre sí. Los candados se sueltan en un `finally`, aunque la función falle.
- Si `cancelar` llega antes que `reservar`, la operación se anota como `LIBERADO`, y la reserva tardía se rechaza con `409 op_liberada`.

**Saga (`orquestador.py`)**
- Los pasos se ejecutan **en orden**: guía, vehículo, alojamiento, confirmar y avisar. Cada llamada tiene un timeout de 2 s y se clasifica como `OK`, `RECHAZO` o `SIN_RESPUESTA`.
- Si falla una reserva o el pivote, se compensa en orden inverso lo que estaba `OK`. Si el fallo fue `SIN_RESPUESTA`, también se compensa ese mismo paso, porque no se sabe si alcanzó a ejecutarse. Cada compensación se reintenta hasta 30 veces, con 0,3 s de espera.
- El aviso al turista (último paso) se reintenta hasta 5 veces. Si no se logra, la saga termina `COMPLETADA_SIN_NOTIFICAR`, porque después del pivote ya no se deshace nada.
- Si las 30 compensaciones de un paso fallan, la saga queda `EN_CURSO` y se informa por consola. Como sigue abierta en la bitácora, `recuperar()` la retoma al reiniciar el orquestador.

**Bitácora, recuperación y WebSocket**
- `registrar()` asigna un `seq` creciente, agrega la marca de Lamport y escribe el evento como una línea JSON con `flush()` y `os.fsync()`. Así queda en disco aunque el proceso muera justo después. Todo ocurre dentro de `CERROJO`, de modo que los eventos se numeran, se guardan y se envían en el mismo orden.
- Al arrancar, `recuperar()` relee la bitácora, reconstruye cada saga y relanza las que quedaron `EN_CURSO`, sin repetir pasos que ya estaban `OK`. Si la última línea quedó cortada por una caída, la descarta. También adelanta el reloj de Lamport al último valor anotado, para que nunca retroceda después de un reinicio.
- `al_conectar()` envía primero el estado actual. Si la pantalla viene con `?desde=N`, le reenvía solo los eventos con `seq > N`, sin huecos ni repetidos.

**Gateway (`gateway.py`)**
- Responde 401 si falta la clave `X-Clave` o es incorrecta, 400 si el cuerpo no tiene `turista` y una lista de exactamente 3 recursos (textos no vacíos), y 502 si el orquestador no responde. Cada respuesta indica la `instancia` que atendió.

**Módulo extra: reloj de Lamport (`lamport.py`)**
- `tick()` suma 1 (evento local o envío), `recibir(v)` aplica `max(propio, v) + 1` y `valor()` lee sin avanzar. Las tres funciones usan un candado, porque varias sagas usan el mismo reloj desde hilos distintos.
- El orquestador marca cada evento de la bitácora y cada mensaje que envía, y los servicios responden con un reloj mayor al recibido. Así queda un orden lógico entre procesos aunque sus relojes físicos estén desfasados.

## Comparación teórica: saga vs 2PC y CAP

**¿Por qué una saga y no un commit en dos fases (2PC)?**
En 2PC, un coordinador pide a todos los participantes que se preparen y **mantengan bloqueados** sus recursos hasta que él decida confirmar o abortar. Esto da atomicidad fuerte, pero tiene costos que no encajan con este sistema:
- Cada servicio es dueño de su propio almacén (SQLite o clave-valor) y no expone una fase de "preparar". Para usar 2PC habría que compartir transacciones entre bases de datos distintas.
- Mientras se espera la decisión, los cupos quedan bloqueados. Si el coordinador se cae a mitad de camino, los participantes quedan **bloqueados sin saber qué hacer** hasta que vuelva. Con cupos tan escasos (3 guías y 3 alojamientos), eso deja a otros turistas sin poder reservar.
- 2PC necesita que todos respondan a tiempo. Un servicio lento o caído detiene toda la operación.

La saga cambia esa atomicidad por transacciones locales cortas: cada servicio confirma su reserva de inmediato y suelta sus bloqueos. Si un paso posterior falla, se ejecuta una **compensación** (`cancelar`) que deshace lo hecho. A cambio, el sistema pasa por estados intermedios visibles (un guía reservado sin vehículo todavía) y hay que diseñar con cuidado la idempotencia, las compensaciones y el paso pivote, después del cual ya no se deshace nada. La bitácora con `fsync` cumple el papel del registro del coordinador: permite retomar la saga si el orquestador se cae, sin dejar a los servicios bloqueados.

**¿Qué pasa en términos de CAP si se corta la red entre el orquestador y un servicio?**
Un corte de red es una **partición** (la P de CAP), y ahí el sistema debe elegir entre consistencia y disponibilidad. Este sistema prioriza la **disponibilidad** y acepta **consistencia eventual**:
- El orquestador no se queda esperando: después de 2 s clasifica la llamada como `SIN_RESPUESTA` y compensa. El gateway y el orquestador siguen atendiendo otras solicitudes, así que el sistema sigue disponible.
- Durante el corte, los datos pueden quedar momentáneamente inconsistentes: el servicio aislado podría haber reservado un cupo que el orquestador ya considera fallido. Por eso el paso sin respuesta también se compensa, y las compensaciones se reintentan.
- Cuando la red vuelve, los reintentos de `cancelar` llegan y el cupo se devuelve. La idempotencia hace que repetir un `cancelar` no tenga efecto extra. Si el `cancelar` llega antes que una reserva retrasada, la marca `LIBERADO` hace que esa reserva se rechace. Así el sistema converge a un estado correcto: no hay cupos colgados ni se gastan de más.
- Si la partición dura más que los 30 reintentos, la saga queda `EN_CURSO` en la bitácora y se completa cuando el orquestador se reinicia. La consistencia se recupera, pero no de forma inmediata.

En resumen: frente a una partición, el sistema elige **AP**. Sigue respondiendo y garantiza que el estado **termina** siendo consistente gracias a las compensaciones, los reintentos y la idempotencia. 2PC, en cambio, elegiría **CP**: mantendría la consistencia, pero se quedaría bloqueado hasta que la red volviera.
