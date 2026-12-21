# Vender tradeables en el mercado (generar income)

Objetivo: convertir fodder tradeable de bajo valor en monedas sin regalar nada. Regla de mánager: **vender lo que el mercado paga bien (79-83 comunes, TOTW) y usar en SBC solo el fodder de descarte (75-78)**; 84+ y especiales se quedan para SBCs (o se venden solo si el usuario lo confirma).

## 1. Leer la lista de transferibles (pila 5)
```js
const coll = Object.values(window.repositories.Item.transfer._collection).filter(i => i.type === 'player');
// por carta:
// { id, _rating, _rareflag, _staticData.name, tradable:true,
//   _marketAverage, discardValue, _itemPriceLimits:{minimum, maximum},
//   _auction:{ _tradeState:'inactive'|'expired'|'active'|'closed'|..., startingBid, buyNowPrice, currentBid, expires } }
```
- `_auction` tiene referencias circulares: **nunca lo serialices directo**, extrae solo escalares (`String(st)`, números).
- La pila 5 es la "Lista de transferibles"; las cartas `inactive` aún no están puestas a la venta.
- El usuario puede pedir un corte: p.ej. "solo lo que tenga media máxima 83" → filtra `_rating <= 83` (incluye lo no listado y lo expirado; no toques las de 84+).

## 2. Proponer precios (ANTES de vender)
1. Agrupa por media y estado.
2. Para cada carta: puja inicial = precio mínimo permitido (`_itemPriceLimits.minimum`, o el que ponga el panel por defecto); BIN = `_marketAverage` redondeado a 50 (si la media es el mínimo, sube 50). Descuenta ~5 % de impuesto para el neto (`round(BIN*0.95)`).
3. **Presenta al usuario la lista completa con precios y espera su OK** ("Antes de vender dame la lista completa y el precio que vas a poner").
4. Ajustes reales observados en el campo de precio (FC 26):
   - 83: Start por defecto 650 (BIN mínimo real 700); 82: Start 650; 81/80/79: Start 600; bronce 64: Start 150.
   - El BIN debe ser > Start: si escribes 650 con Start 650, el campo lo cambia a 700. Si escribes 1150, lo redondea a 1200. **Lee siempre los valores reales de los inputs y lista con esos**; luego reporta los ajustes.
   - Máximo permitido: 10.000 (100.000 en cartas top).

## 3. Listar una carta `inactive` (flujo verificado)
1. Localiza la fila en `.listFUTItem` (72 filas, sin virtualización; alto ~140 px) con texto normalizado:
   ```js
   const tx = r.innerText.replace(/\s+/g,' ').trim(); // ¡innerText trae \n!
   // inactiva: tx.startsWith('82 ') && tx.includes('Tapsoba') && !tx.includes('Start Price:')
   ```
   (Las activas llevan `Start Price:`; las expiradas llevan `Expired`.)
2. `row.scrollIntoView({block:'center', behavior:'instant'})` → wait 500 → recalcula rect → click real en el centro (x ≈ 763) → wait 1800 → panel derecho `UTItemDetailsViewController`.
3. Panel `.ut-quick-list-panel-view`: si los inputs están colapsados (ancho 0), click en el accordian (≈ 1369, 455) → wait 1000. Inputs `input.ut-number-input-control`: [0] Start (≈ 1369, 555), [1] Buy Now (≈ 1369, 638).
4. **Editar** (browse.fill falla en estos inputs): click real en Buy Now → `browse.press({tab, key:'ControlOrMeta+A'})` → `browse.type({tab, text:'700', delay:35})` → wait 350 → `browse.press({tab, key:'Tab'})` → wait 450 → verifica valores reales.
5. Click real en el botón con innerText exacto `List for Transfer` (≈ 1369, 875; si está fuera de viewport, `scrollIntoView({block:'center'})` y recalcula) → wait 2500.
6. Verifica en repo: `_auction._tradeState === 'active'` y `startingBid`/`buyNowPrice` correctos.
7. **Duplicados** (dos cartas con mismo nombre y media, p.ej. dos De Ketelaere): la fila clickeada puede ser la otra copia. Vuelve a comprobar el repo por id y repite para lo que siga `inactive` (basta con saltar ids ya `active`).

## 4. Relistar una carta `expired`
1. Selecciona la fila con texto normalizado que incluya el nombre+media y `Expired` (mismo click real).
2. Botón **`Re-list Item`** (≈ 1369, 553) → wait 1500 → editor inline en el panel derecho:
   - inputs: [0] Start (≈ 1369, 652), [1] Buy Now (≈ 1369, 736), [2] % (≈ 1481, 835);
   - botones `-10%`, `+5%`, `+10%`, `Set to cheapest` (≈ 1369, 789) y `List for Transfer` (al principio puede estar cortado abajo: `scrollIntoView({block:'center'})` sobre el botón y recalcula centro, ≈ 1369, 544).
3. Edita Buy Now igual que en §3.4 → verifica → click `List for Transfer` → wait 2500 → verifica `active/sb/bn`.
4. No relistes expiradas que no te hayan pedido.

## 5. Cartas que no abren el quick-list (bronce / raras)
Algunas filas `inactive` (p. ej. bronces) no muestran `.ut-quick-list-panel-view`: en su lugar hay un botón **`List on Transfer Market`** (≈ 1369, 553) → click → wait 1500 → inputs [0] Start (≈ 1369, 671), [1] BN (≈ 1369, 754) (default p.ej. '5,000') → edita BN → `List for Transfer`.
Si el mínimo del campo supera lo que quieres, mejor `Quick Sell` (discardValue) y dilo al usuario.

## 6. Después de listar
- Sección **Sold Items**: muestra `Sold For: 700  Net Profit: +665` (neto tras 5 %). Puedes pulsar `Clear Sold` para sacarlas de la lista.
- Las vendidas pasan a `_tradeState: 'closed'` y salen de la pila 5 al limpiar.
- Reporta al usuario: cuántas listadas, precios reales (y ajustes forzados por el campo), total BIN activo, neto estimado (`×0.95`), vendidas y qué quedó sin tocar.
- Ritmo: ~8-10 cartas por `execute` (deadline interno ~95 s). Verifica siempre `_auction` tras cada listado.
