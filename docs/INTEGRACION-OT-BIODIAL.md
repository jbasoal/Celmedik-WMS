# Integración Celmedik WMS ↔ OT-Biodial: Descuento automático de MP

**Autor:** jbasoal (con Claude Code)
**Fecha:** 2026-12-22
**Estado:** ✅ Implementado en Celmedik-WMS, pendiente de testing y deploy. Bloqueo de edición en OT-Biodial desplegado (commit `6462ec0` lado OT-Biodial).

## Resumen de implementación (2026-12-22)

**Archivos modificados en Celmedik-WMS:**
- `index.html` — UI del bloque de descuento + bloque de reversión en anulación + helpers JS para integración.

**Decisiones finales aplicadas:**
- Descuento FIJO según `formulas/{sku}.items[i].cantidad` en Kg. Factor ×2 por línea cuando `qty > 1000`.
- FEFO con partición entre lotes, solo stock `Aprobado` en bodega `Bodega Biodial Principal`.
- Movimientos en OT-Biodial: `tipo:"ConsumoOT"`, `otTipo:"ConcentradoCelmedikWMS"`, `origen:"Celmedik-WMS"`.
- Correlativo propio: `CMK-YYYY-NNNNNN` con `transaction` sobre `usuarios/{rootUid}/otBiodial/contadores/CMK/{año}`.
- Reversión: reusa los lotes guardados en `mpDescontadas.consumos` (no recalcula FEFO), escribe `tipo:"AjusteInventario"` con `otTipo:"ReversionConcentradoCelmedikWMS"` en OT-Biodial.
- Atomicidad: multi-path update `db.ref().update(updates)` que incluye entrada Celmedik + N ConsumoOT. Si falla una parte, no se escribe nada.

**Campos nuevos en movimientos de Celmedik (solo entradas de concentrado con descuento):**
```
mpDescontadas: {
  cmkNumero, factor, formulaDescripcion, bodegaOT,
  consumos: [{ otKey, skuMP, loteMP, cantidad, unidad, bodega, ubicacion, vence }]
}
```

> **Simplificaciones respecto al borrador inicial:**
> - No hay migración de datos. Las fórmulas, insumos y movimientos de OT-Biodial ya viven en el mismo proyecto Firebase que Celmedik, en `usuarios/{rootUid}/otBiodial/*`.
> - El esquema `ot_*` propuesto originalmente se descarta. Se reusa la estructura existente de OT-Biodial.
> - El descuento de MP es **fijo por fórmula**, no proporcional a litros ni a unidades producidas. La fórmula se interpreta como "consumo por lote de producción"; si la entrada supera 1000 unidades, el descuento se duplica.
> - El tipo de movimiento en OT-Biodial reusa `ConsumoOT` con `otTipo:"ConcentradoCelmedikWMS"`.

---

## 1. Objetivo de negocio

Cuando se registra una **Entrada** en la bodega `CELMEDIK BIODIAL` de Celmedik WMS, y la entrada incluye SKUs de la familia **Concentrados** (A-001..A-010, B-001), el sistema debe descontar automáticamente las materias primas (MP) correspondientes del stock que vive en la aplicación **OT-Biodial**, según la fórmula de cada SKU.

### Reglas acordadas con el usuario (2026-12-22)

- Aplica solo cuando `producto.tipo === 'Concentrado'` (o equivalente: `CONCENTRADO_SKUS.has(sku)`).
- Aplica solo cuando la bodega destino es exactamente `CELMEDIK BIODIAL`.
- El operador decide con un botón **"¿Requiere descuento de MP?"** (Sí/No) por cada entrada.
- El descuento de MP sigue **FEFO** con partición (si un lote no alcanza, se consume completo y se pasa al siguiente lote).
- **Regla del doble**: si la cantidad ingresada en **una línea** es mayor a **1000 unidades**, el descuento de esa línea es el **doble** de lo que indica la fórmula (regla por línea individual, no por total del documento).
- Si el stock de MP no alcanza (ni siquiera sumando todos los lotes disponibles), se muestra alerta y **se bloquea la operación completa** (no se crea la entrada en Celmedik).
- El botón solo se muestra a usuarios que pueden ver la bodega `CELMEDIK BIODIAL` (perfiles sin restricción de bodega + `Operario Santiago`).
- En OT-Biodial, los movimientos generados se registran como `Salida` y se linkean con el **SKULOTE** del producto concentrado (SKU + lote) para trazabilidad.
- Al anular una entrada en Celmedik, debe aparecer un botón **"Reversar materias primas"** que reingrese la cantidad consumida a los **mismos lotes exactos** de MP.

---

## 2. Arquitectura: ¿por qué Firebase único?

El descuento de MP tiene que ser **atómico** con la creación de la entrada. Si la MP no alcanza, no debe crearse ni la entrada en Celmedik ni el movimiento en OT-Biodial. Y si se crea la entrada, el stock de MP debe quedar actualizado con certeza.

Con dos proyectos Firebase separados esto requiere:
- Cloud Function en OT-Biodial que exponga un endpoint HTTP.
- Celmedik llama por HTTP, maneja timeouts, reintentos, idempotencia.
- Si falla el HTTP después de escribir en Celmedik → estado inconsistente.
- Trazabilidad por lote partida en dos proyectos.

Con **un solo proyecto Firebase** (`celmedik-inventario`) con colecciones prefijadas `ot_*`:
- Todo cabe en una única `runTransaction` de Firestore. Atomicidad real.
- Trazabilidad por lote: con una sola query se arma el árbol completo (lote concentrado → lotes MP consumidos).
- OT-Biodial sigue siendo una app separada con su propio deploy, pero lee/escribe sobre colecciones `ot_*` del proyecto `celmedik-inventario`.

**Decisión**: unificar bajo el proyecto Firebase `celmedik-inventario`, manteniendo los repos git separados.

---

## 3. Esquema propuesto en Firestore (proyecto `celmedik-inventario`)

> ⚠️ **Los nombres de campo marcados con `[TBD]` quedan pendientes de la respuesta de la sesión de OT-Biodial.** Se completan cuando llegue el reporte de estructura actual.

### 3.1 `ot_materiasPrimas/{skuMP}`
Catálogo de MP. Un documento por SKU de materia prima.

```
{
  sku: "MP-001",
  nombre: "...",
  unidadMedida: "kg" | "g" | "L" | "ml" | "unidad",
  [campos adicionales TBD según esquema actual de OT-Biodial]
}
```

### 3.2 `ot_stockMP/{skuMP}__{lote}`
Stock de MP por lote. Clave compuesta `sku__lote` para búsqueda directa.

```
{
  sku: "MP-001",
  lote: "L-2026-0001",
  cantidad: 15.5,           // en unidad de medida del skuMP
  fechaVencimiento: "2027-06-30",  // ISO date
  fechaIngreso: "2026-10-15",
  ubicacion: "...",
  [TBD]
}
```

**Índice requerido**: `(sku, fechaVencimiento ASC)` para consultas FEFO.

### 3.3 `ot_formulas/{skuConcentrado}`
Fórmula del concentrado. Cuánta MP se consume por **unidad producida** del SKU concentrado.

```
{
  sku: "A-001",
  nombre: "...",
  materias: [
    { skuMP: "MP-001", cantidadPorUnidad: 0.025, unidad: "kg" },
    { skuMP: "MP-002", cantidadPorUnidad: 0.100, unidad: "g" }
  ],
  version: 1,
  vigenteDesde: "2026-01-01"
}
```

Fuente inicial: `Formulas de concentrados.xlsx` (importación por script).

### 3.4 `ot_movimientos/{movId}`
Movimientos de MP. Siempre se escriben desde la lógica de descuento o anulación.

```
{
  tipo: "Salida" | "Entrada",
  motivo: "Consumo-Concentrado" | "Anulación-Concentrado" | ...,
  fecha: "2026-12-22T10:30:00.000Z",
  usuario: "jbasoal@gmail.com",

  // Línea de MP afectada
  skuMP: "MP-001",
  loteMP: "L-2026-0001",
  cantidad: 2.5,
  unidad: "kg",

  // Trazabilidad con Celmedik (clave para la integración)
  celmedikMovId: "ENT-2026-XXXXX",
  celmedikSku: "A-001",
  celmedikLote: "04270826",
  celmedikSkuLote: "A-001__04270826",  // SKULOTE para query inversa
  celmedikEntradaDocId: "DOC-...",
  celmedikBodega: "CELMEDIK BIODIAL",

  // Para anulación
  anulado: false,
  anuladoPorMovId: null,
  reversionDe: null
}
```

**Índices requeridos**:
- `(celmedikSkuLote)` para consulta "¿qué MP consumió este lote de concentrado?".
- `(celmedikMovId)` para consulta "¿qué MP descontó esta entrada?".
- `(skuMP, fecha DESC)` para historial estándar.

### 3.5 Campo adicional en Celmedik `movimientos/{movId}`
Al guardar una entrada de concentrado con descuento de MP, agregar al movimiento de Celmedik:

```
{
  ... (campos existentes),
  mpDescontadas: [
    {
      itemIndex: 0,                // índice del ítem dentro del documento
      skuConcentrado: "A-001",
      loteConcentrado: "04270826",
      qtyLineaConcentrado: 1200,
      doubleRule: true,            // true si qty > 1000
      consumos: [
        {
          skuMP: "MP-001",
          loteMP: "L-2026-0001",
          cantidad: 2.5,
          otMovId: "ot-mov-abc123"
        },
        { ... }
      ]
    }
  ],
  mpDescontadasVersion: 1
}
```

Este campo es el que lee la anulación para hacer la reversión precisa a los mismos lotes.

---

## 4. Plan de migración de datos

> ⚠️ Esta sección se completa con cifras concretas cuando llegue el reporte de volumen de la sesión de OT-Biodial.

### 4.1 Pre-requisitos
1. Backup completo de la base actual de OT-Biodial (export JSON de Firestore/RTDB).
2. Confirmar que el stock de MP está por lote con `fechaVencimiento`. Si no, agregar el campo durante la migración (ingresar manualmente o inferir).
3. Mapeo de nombres de colecciones actuales → nuevas (`materias_primas` → `ot_materiasPrimas`, etc.).

### 4.2 Pasos de migración
1. Exportar datos actuales de OT-Biodial.
2. Transformar al esquema `ot_*` (script `scripts/migrar-ot-biodial.js`).
3. Importar al proyecto `celmedik-inventario` bajo las colecciones `ot_*`.
4. Validar conteos y sumas (unit tests de migración).
5. Actualizar `firebase.json` y código de OT-Biodial para apuntar al mismo `projectId`.
6. Actualizar reglas Firestore de Celmedik para que perfiles autorizados puedan leer/escribir `ot_*`.
7. Importar fórmulas desde `Formulas de concentrados.xlsx` (`scripts/import-formulas-concentrados.js`).
8. Deploy coordinado de ambas apps.
9. Prueba end-to-end en entorno de QA antes de habilitar en producción.

### 4.3 Rollback
- La base original de OT-Biodial no se toca durante la migración (se exporta y transforma, no se mueve).
- Si algo sale mal, se revierte el `projectId` en OT-Biodial y se queda como estaba.

---

## 5. Lógica de descuento (pseudo-código)

```
function calcularDescuentoMP(items, formulas):
  requeridos = {}  // skuMP → cantidad total requerida
  for item in items:
    if item.sku no está en CONCENTRADO_SKUS: continue
    formula = formulas[item.sku]
    if not formula: throw "Sin fórmula para " + item.sku
    factor = (item.qty > 1000) ? 2 : 1
    for mp in formula.materias:
      requeridos[mp.skuMP] += mp.cantidadPorUnidad * item.qty * factor
  return requeridos

function planDescuentoFEFO(requeridos, stockMP):
  plan = []  // [{skuMP, loteMP, cantidad}]
  faltantes = []
  for skuMP, cantidadReq in requeridos:
    lotes = stockMP[skuMP].ordenadosPor(fechaVencimiento ASC)
    pendiente = cantidadReq
    for lote in lotes:
      if pendiente <= 0: break
      toma = min(lote.cantidad, pendiente)
      plan.push({skuMP, loteMP: lote.lote, cantidad: toma})
      pendiente -= toma
    if pendiente > 0:
      faltantes.push({skuMP, faltante: pendiente})
  return {plan, faltantes}

// En la transacción Firestore:
tx.run(() => {
  requeridos = calcularDescuentoMP(items, formulas)
  stockActual = tx.read(todos los ot_stockMP relevantes)
  {plan, faltantes} = planDescuentoFEFO(requeridos, stockActual)
  if faltantes.length > 0:
    throw AlertaStockInsuficiente(faltantes)
  tx.write(movimiento Celmedik con mpDescontadas)
  for consumo in plan:
    tx.decrement(ot_stockMP, consumo.cantidad)
    tx.write(ot_movimientos, salida con trazabilidad)
})
```

### 5.1 Lógica de reversión (anulación)

```
function reversarMP(celmedikMov):
  mpDescontadas = celmedikMov.mpDescontadas
  if not mpDescontadas: return  // entrada no tenía descuento
  tx.run(() => {
    for descuento in mpDescontadas:
      for consumo in descuento.consumos:
        tx.increment(ot_stockMP[consumo.skuMP + '__' + consumo.loteMP], consumo.cantidad)
        tx.write(ot_movimientos, entrada tipo "Anulación-Concentrado" con reversionDe = consumo.otMovId)
        tx.update(ot_movimientos[consumo.otMovId], anulado=true)
    tx.update(celmedikMov, mpReversada=true)
  })
```

---

## 6. Bosquejo UI en Celmedik (wireframe)

### 6.1 En el modal de movimiento (Entrada + CELMEDIK BIODIAL + al menos un ítem concentrado)

Bajo la lista de ítems del documento, aparece un nuevo bloque:

```
┌───────────────────────────────────────────────────────────────┐
│ 🧪 Descuento de Materias Primas                               │
│                                                                │
│ Esta entrada contiene concentrados. ¿Descontar MP de OT-Biodial?│
│                                                                │
│   ( ) No, solo registrar la entrada                           │
│   (•) Sí, descontar automáticamente por FEFO                  │
│                                                                │
│ ─── Vista previa del descuento ───                            │
│                                                                │
│ Línea 1: A-001  Lote 04270826  Cant: 1200  ⚠️ >1000 → ×2      │
│   • MP-001 (Sustancia X): requiere 60.0 kg                    │
│       → Lote L-2026-0001 (vence 2027-03-15): 50.0 kg          │
│       → Lote L-2026-0002 (vence 2027-06-20): 10.0 kg          │
│   • MP-002 (Sustancia Y): requiere 2.4 g                      │
│       → Lote L-2026-0007 (vence 2028-01-10): 2.4 g            │
│                                                                │
│ Línea 2: A-003  Lote 04300927  Cant: 500                      │
│   • MP-001 (Sustancia X): requiere 12.5 kg                    │
│       → Lote L-2026-0002 (vence 2027-06-20): 12.5 kg          │
│                                                                │
│ ─── Resumen total a descontar ───                             │
│   MP-001: 72.5 kg  (de 3 lotes, FEFO)                         │
│   MP-002:  2.4 g   (de 1 lote)                                │
│                                                                │
│ ✓ Stock suficiente                                            │
└───────────────────────────────────────────────────────────────┘
```

### 6.2 Caso de stock insuficiente

```
┌───────────────────────────────────────────────────────────────┐
│ ❌ Stock de materias primas insuficiente                      │
│                                                                │
│ No se puede crear esta entrada. Falta stock de:               │
│                                                                │
│   • MP-001 (Sustancia X): requiere 72.5 kg, disponible 60.0 kg│
│     Faltan 12.5 kg                                            │
│                                                                │
│ Ingresa stock de MP en OT-Biodial antes de reintentar, o      │
│ reduce la cantidad en las líneas afectadas.                   │
│                                                                │
│         [ Cerrar ]                                            │
└───────────────────────────────────────────────────────────────┘
```

Botón "Guardar entrada" queda **deshabilitado** mientras haya faltantes.

### 6.3 En el modal de anulación de entrada

Si la entrada que se está anulando tiene `mpDescontadas`:

```
┌───────────────────────────────────────────────────────────────┐
│ Anular entrada ENT-2026-01245                                 │
│                                                                │
│ Esta entrada descontó materias primas de OT-Biodial.          │
│                                                                │
│   ☑ Reversar materias primas (reingresar a los mismos lotes)  │
│                                                                │
│ Detalle de la reversión:                                      │
│   • MP-001 Lote L-2026-0001: +50.0 kg                         │
│   • MP-001 Lote L-2026-0002: +22.5 kg                         │
│   • MP-002 Lote L-2026-0007: + 2.4 g                          │
│                                                                │
│ Motivo de anulación: [________________________________]       │
│                                                                │
│         [ Cancelar ]  [ Anular con reversión MP ]             │
└───────────────────────────────────────────────────────────────┘
```

Si el usuario desmarca "Reversar materias primas", el botón cambia a "Anular sin reversar MP" y se pide confirmación extra (solo para Maestro).

---

## 7. Qué toca cada sesión

**Sesión Celmedik-WMS (esta):**
- Fase 0: documentar plan ✅ (este documento).
- Fase 0.b: script `scripts/migrar-ot-biodial.js` (una vez llegue el esquema actual).
- Fase 0.c: script `scripts/import-formulas-concentrados.js`.
- Fase 2: botón y lógica en `index.html` (modal de movimiento, guardado transaccional).
- Fase 4: botón "Reversar MP" en el flujo de `abrirAnularEntrada()`.

**Sesión OT-Biodial (la otra):**
- Validación 4 dígitos en fecha de vencimiento (ya pedida).
- Módulo "Ajuste de movimientos" para perfil Maestro (ya pedida).
- Fase 3: vista de trazabilidad en OT-Biodial que muestre los movs. con `celmedikMovId`.
- Ajuste de código de OT-Biodial para apuntar al nuevo `projectId` cuando se migre.

---

## 8. Riesgos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Migración de datos borra o duplica registros | Backup previo; script idempotente; dry-run antes de ejecutar. |
| Reglas Firestore de Celmedik no cubren `ot_*` | Revisión y update explícito antes del deploy conjunto. |
| Transacción Firestore supera el límite de documentos (500) | Agrupar escrituras; si una entrada toca >500 lotes, dividir en sub-transacciones o rechazar. |
| Doble descuento por re-envío del formulario | Reusar el bloqueo de doble submit existente (ya aplicado en `fix/anulacion` commit `218a542`). |
| Fórmula cambia después de registrar una entrada | Guardar `formulaVersion` usada en `mpDescontadas` para reversión fiel. |
| Usuario sin permisos sobre `ot_*` | Verificación cliente + reglas Firestore; mensaje claro si se rechaza. |

---

## 9. Pendientes antes de escribir código de producción

- [ ] Recibir reporte de la sesión de OT-Biodial (estructura actual, volumen, fórmulas).
- [ ] Completar `[TBD]` en el esquema `ot_*`.
- [ ] Usuario aprueba el plan de migración.
- [ ] Ejecutar migración en entorno de QA (crear uno si no existe).
- [ ] Validar E2E en QA.
- [ ] Aprobar deploy a producción.
