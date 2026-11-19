# Diario de trading (PAPER — dinero simulado)

Cuenta simulada: **$5,000.00** iniciales. Pérdida máxima por operación: $50. Una operación por día como máximo.
Nada aquí es dinero real ni consejo financiero. No hay bróker conectado.

## Reglas de decisión (las aplica Claude)

1. Si la bolsa (NYSE) está cerrada, no se hace nada.
2. Escaneo de rupturas del rango de apertura (primeros 15 min) a partir de las ~10:15 ET.
3. Solo cuentan rupturas que **siguen** por encima del máximo del rango al momento de revisar.
4. Plan: stop en el punto medio del rango, objetivo 2R, cerrar a las 15:55 ET sí o sí.
5. Máquina del Tiempo (10,000 simulaciones, seed 19). Se entra **solo si**: objetivo-primero > stop-primero,
   R promedio > 0 y R promedio del historial > 0.
6. Tamaño con `/trader-budget` y chequeo con `/trader-risk`. Sin PASS, no hay operación.
7. A las 16:05 ET se registra el resultado (stop, objetivo o cierre a las 15:55).

## Registro

| fecha | acción | ticker | entrada | stop | objetivo | acciones | resultado | saldo |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-11-19 | NO OPERAR | BX | 118.44 | 116.19 | 122.94 | 0 | — | $5,000.00 |

### 2026-11-19 (jueves)
- Escaneo 10:59 ET: 5,927 acciones, 678 usables, 99 de 200 revisadas rompieron su rango.
- A las 11:04 casi todas las rupturas habían fracasado (AMD rompió en $554.47, iba en $488.48).
  De 8 candidatas grandes, solo BX seguía arriba del rango.
- Máquina del Tiempo BX: objetivo primero 0.2 %, stop primero 14.2 %, ninguno 85.6 %. R promedio -0.086.
  Historial: 32 veces, 5 objetivo, 14 stop. **Veredicto: no operar.**
