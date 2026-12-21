# Flujos SBC paso a paso

Coordenadas de ejemplo para viewport **1792×976**. Recalcula rects con `getBoundingClientRect()` antes de cada click real (los elementos se mueven con el scroll/las transiciones).

## §0 — Abrir un SBC desde el hub
1. (Si hace falta) click real en la pestaña SBC (48, 334) → wait 3000 → `ctrl()` debe ser `UTSBCHubViewController`.
2. Localiza el tile por `.tileTitle` exacto:
   ```js
   const t = [...document.querySelectorAll('.ut-sbc-set-tile-view')]
     .find(x => ((x.querySelector('.tileTitle')||{}).textContent||'').trim() === '<NOMBRE EXACTO>');
   t.scrollIntoView({block:'center', behavior:'instant'});
   ```
3. wait 900 → recalcula rect → `browse.click({tab, x: centroX, y: centroY})` → wait 3200.
4. Cierra el popover de EasySBC (DOM click) → wait 1000 → `ctrl()` = `UTSBCSquadSplitViewController`.

## §A — Squad Builder con filtros (Winter Wildcards Crafting, Daily Bronze/Silver)
Panel `.ut-squad-builder-view`. **Se resetea a defaults cada vez que se abre** (toggles OFF, Sort High→Low, OVR 45-99).

1. `browse.click({tab, selector: 'role=button[name="Use Squad Builder"]'})` → wait 1900.
2. **Toggles** (por texto, no por coordenada):
   ```js
   [...document.querySelectorAll('.ut-squad-builder-view .ut-toggle-cell-view')].map(r => ({
     lbl: (r.querySelector('.ut-toggle-cell-view--label')||{}).textContent.trim(),
     on: !!r.querySelector('.ut-toggle-control.toggled'),
     x: centroX(r), y: centroY(r)
   }))
   ```
   ON: `Untradeables Only`, `Exclude Active Squad Players`, `Ignore Position`. OFF: `Use Concept Players` (y `Replace Players`, que solo aparece si la escuadra ya tiene jugadores — déjalo OFF). Click real en el centro de la fila si hay que cambiarla, wait 450.
3. **OVR max**: inputs `'.ut-squad-builder-view .ut-item-search-view-ovr-range-container input.ut-number-input-control'` (nth=0 mín, nth=1 máx):
   `browse.fill({tab, selector: '... >> nth=1', value:'82'})` + `browse.press({tab, key:'Tab'})` + wait 500.
4. **Sort**: `.ut-squad-builder-view .ut-drop-down-control` → `scrollIntoView({block:'center'})` → wait 500 → click centro → wait 800 → `li` con texto exacto `Rating Low to High` → click → wait 700.
5. **Rarity = Common** (para no quemar TOTW rf3): fila `.ut-squad-builder-view .ut-search-filter-control` cuyo innerText incluya `Rarity` → `scrollIntoView({block:'center'})` → wait 500 → si su texto no incluye `Common`: click centro → wait 900 → `li` con textContent exacto `Common` → `scrollIntoView({block:'center'})` → wait 400 → click centro → wait 900 → la fila muestra `Common`.
   (La fila Quality queda en `Gold` por defecto; para Bronce/Plata ver nota Daily abajo.)
6. **Build**: `browse.click({tab, selector: '.ut-squad-builder-view >> role=button[name="Build"]'})` → wait 3100. El panel se cierra y rellena slots 4-10 (7 abiertos) y Work Area 11-22 (12, no se consume).
7. **Verificar** (eval):
   ```js
   const c = window._appMain.getRootViewController().presentationController.presentedViewController.currentController.currentController;
   const sq = c.leftController._squad;
   const slots = sq._players.slice(4,11).map(p => p._item && p._item.id ? {n:p._item._staticData.name, r:p._item._rating, t:p._item.tradable, rf:p._item._rareflag} : null);
   const ok7 = slots.every(s => s && s.t === false && s.r <= 82 && s.rf === 0);
   // + document.body.innerText.includes('2/2') y botón .ut-squad-tab-button-control.actionTab sin clase 'disabled'
   ```
8. **Submit**: `browse.click({tab, selector: '.ut-squad-tab-button-control.actionTab'})` → wait 700 → poll 500ms hasta `UTSBCHubViewController` → `services.SBC.repository.getSetById(<id>).timesCompleted` subió.
9. Si Build llenó **<7**: NO enviar. Puedes dejarlo parcial o hacer Clear Squad: botón `Clear Squad` → modal `.view-modal-container` → `browse.click({tab, selector: '.view-modal-container button.btn-standard.primary'})` → wait 1200.

**Daily Bronze / Daily Silver**: igual pero en el paso 5 cambia **Quality** (fila con `img[src*="/level/"]`): click fila → wait 900 → `row.querySelector('ul.inline-list')` con `li`: Any (oculto, no clickeable), Bronze(1), Silver(2), Gold(3), Special(4), Holographic(5), Not Holographic(6). Pon `ul.scrollTop = idx*48 - 60`, wait 350, recalcula el rect del LI, comprueba `document.elementFromPoint(cx,cy)` que es el LI, click → wait 900 → verifica que el `img` cambió (`/bronze.png`, `/silver.png`). Para bronce/plata suele usarse `Untradeables Only` OFF (se gastan los del club de menor rating con Sort Low to High), `Exclude Active` ON, `Ignore Position` ON.

**Daily Gold** (5 Silver + 5 Bronze, 10 jugadores): el Squad Builder no respeta la mezcla → llénalo a mano con §B (5 platas + 5 bronces).

## §B — Llenado manual por Club Search (10x 82+, Daily Gold, cualquier SBC con media)
1. Asegúrate de que el panel derecho es `UTSlotDetailsViewController`; si es Club Search, click en el chevron `'<'` del panel derecho (≈ 1386, 201) → wait 1500 (repite hasta 4 veces).
2. Click real en el centro del slot (`.ut-squad-slot-view`, slice(0,11); recalcula rects) → wait 1600 → panel `Player Details` con botón **Add Player**.
3. Botón con innerText `/Add Player/i` y `rect.x > 1200` (centro ≈ 1537, 515) → click → wait 2100 → panel Club Search (`.ut-club-search-filters-view`).
4. **Los toggles se resetean OFF en cada panel nuevo.** Contenedor scroll `.ut-pinned-list` (clientHeight 450): con scrollTop=0 están `Untradeables Only` (1537,418), `Tradeables Only` (454), `Exclude Active Squad Players` (490). Activarlos por texto (label `.ut-toggle-cell-view--label`) y verificar `.ut-toggle-control.toggled`.
   Los demás filtros (Quality, OVR…) sí persisten entre slots; Position se ajusta al puesto del slot.
5. **Quality**: fila `.ut-search-filter-control` con `img[src*="/level/"]`. Con `pinnedList.scrollTop = pinnedList.scrollHeight`, wait 400 → click centro fila (≈ 1537, 454) → wait 900 → `ul.inline-list` de la fila (mismo truco de scroll/índices del §A) → verificar `img` (`/gold.png`, `/silver.png`, `/bronze.png`).
6. **OVR**: `.ut-club-search-filters-view input[type=tel]` nth=0 mín, nth=1 máx → `browse.fill` + Tab.
7. **Search**: botón visible con innerText exacto `Search` y x>1300 (≈ 1617, 863) → click → wait 3000 → `UTSelectItemFromClubViewController`; filas `.listFUTItem.has-action` visibles (alto ≈124). El texto de la fila incluye el `sbsScore` antes de `0/33` (p.ej. `... 82 410 0/33` = 83 común; 513 = 83 TOTW; 830 = 84 común). Filas visibles con centro y ≈ 443/583/723/863 (x = 1537).
8. Click en la fila deseada → wait 2400 → `UTSwapComparePlayersViewController` → click `role=button[name="Swap Player"]` (≈ 1537, 500) → wait 2500 → carta añadida; vuelve a Club Search (mismo panel, filtros persisten).
9. Siguiente slot: chevron `'<'` (1386, 201) → wait ~1500 → click en el nuevo slot…

> ⛔ En Club Search manual, si el resultado trae un TOTW primero (`sbsScore` 513/425/1038) **no lo elijas** sin confirmación del usuario: elige la fila común (p. ej. 410/830).

Notas: no se puede meter dos copias del mismo jugador en una escuadra; el resultado suele salir ordenado por `sbsScore` descendente (los TOTW primero); el input de nombre (`input[placeholder="Type Player Name"]`) no filtra de forma fiable.

## §C — SBC one-click (Work Area): 85+, 83+ TOTW

> ⛔ **Antes de seleccionar cualquier carta:** solo oros comunes untradeables (`item._rareflag === 0`). Nunca metas TOTW/especiales (rf≠0/3) ni jugadores importantes sin confirmación explícita del usuario (ver SKILL.md, regla 5).
`UTOneClickSBCWorkAreaSplitViewController`. Left: `c.leftController.view` (`_grid`, `_autoSelectButton`, `_reviewButton`, `_filterButton`, `_deselectButton`, `_tabBar`, `_header`) y `c.leftController.viewModel`:
- `_selectedItemIds` (Set), `_itemScoreMap` (Map id→sbsScore), `_sortDirection` ('asc'/'desc'), `_activeTab` ('club'/'storage'), `_pageSize` 30.
- `vm.getSelectedScore()`, `vm.getSelectedCount()`, `vm.getSelectionLimit()` (30), `vm._currentState()` → `{items, currentPage, serverOffset, retrievedAll}`.
- `g = c.leftController.view._grid`; `g._items` = `[{item, isInSquad, isSelected}]`; cada tile: `g._itemTileViews[i].eventElement` (saca su rect centro). 7 columnas (x ≈ 414,530,647,763,879,996,1112; filas y ≈ 387,531,675,819,963).
- **Paginación**: `g._eNextPage()` / `g._ePreviousPage()` → wait ~1200 ms. (No uses `vm.nextPage()`: no refresca la vista.)
- **Sort & Filter**: click real en `view._filterButton.eventElement` (≈ 900, 286) → sheet `Sort & Filter` (header `.ut-sheet-view-header`): dropdown Sort By (≈ 896, 759) → `Ascending order` / `Descending order` → botón `Submit` (≈ 1048, 928) → wait 2500. Con `Descending order` salen las de mayor score primero.
- **Selección**: click real en el centro de cada tile → wait 700 → comprueba `vm.getSelectedScore()`.
- **Enviar**: click en `Review Selection` (≈ 1369, 812; a veces requiere 2 clicks) → wait 2800 → `UTOneClickSBCReviewSplitViewController` → click `Confirm Submission` (≈ 1424, 855) → wait 2500 → modal `.view-modal-container` → `browse.click({tab, selector: '.view-modal-container button.btn-standard.primary'})` → wait 3500 → hub.
- Filtro típico al elegir cartas: `!x.isSelected && !x.isInSquad && !loan(item) && item.tradable === false && item._rareflag === 0`.

Recetas: ver `grind-plan.md` (85+ = 6×84 común + 1 bronce; 83+ TOTW = 18×84 común + 3 bronces).

## §D — Abrir sobres propios (Store → Packs → My Packs)
1. Click real Store (48, 517) → wait 2800 → `UTStoreHubViewController` → click tile `Packs` (≈ 718, 280, clase con `packs-tile`) → wait 3200 → `UTStorePackViewController`.
2. Bucle seguro:
   - Comprueba en `document.body.innerText` que existe `My Packs`; busca elementos hoja con texto exacto `Quick Open` cuyo rect esté **dentro del viewport** (y>150, y<940). Si no hay → **para**.
   - Click real en su centro → wait 2500 → poll 500 ms hasta `UTUnassignedItemsSplitViewController` (máx ~10 s; si no llega, wait 1200 y reintenta una vez).
   - Click selector `.futgenie-organise-unassigned-btn` (≈ 1090, 327) → wait 1200 → poll hasta `UTStorePackViewController` → wait 1400 → repetir.
3. Cuando My Packs desaparece, la vista pasa a mostrar ofertas de pago ("Global Limits", etc.): **no clickees ningún Quick Open con precio**. Si se abre un modal de compra: `Cancel` (≈ 676, 554).
4. Volver: click real pestaña SBC (48, 334) → wait 3000 → hub.

## §E — Bucle Winter Wildcards Crafting (patrón de grind)
- SBC repetible: 7 jugadores, Min Gold, recompensa 5x 79+ Players Pack (Untradeable). Da igual la posición (Ignore Position).
- Ciclo: desde hub abrir tile (o continuar si ya estás en `UTSBCSquadSplitViewController`) → Use Squad Builder → §A con OVR 45-82, Sort Low to High, Rarity Common, Untradeables Only ON, Exclude Active ON, Ignore Position ON → Build → verificar 7/7 + `2/2` + Submit habilitado → Submit → poll hub → repetir.
- Si Build llena <7 → no enviar; abrir los sobres ganados (§D) y volver a intentar con lo que salga (los 79-82 se reciclan; los 83+ no entran en el filtro).
- Cada envío consume 7 cartas y devuelve 1 sobre (5 cartas 79+, ~mayoría 79-82): el bucle converge solo; para cuando <7 elegibles y no queden sobres.
- Respeta cortes de tiempo: ~3 ciclos por `execute` (deadline interno ~95 s) para no cortar a mitad.
