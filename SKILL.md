---
name: ea-fc-ut-grind
description: Grind SBCs and generate coins in the EA SPORTS FC Ultimate Team Web App by driving the user's real Chrome tab with the browse tools. Use whenever the user mentions EA FC / FC 26 / FUT / Ultimate Team web app (ea.com/ea-sports-fc/ultimate-team/web-app), asks to complete or repeat SBCs (Daily Bronze/Silver/Gold, 10x 82+, 85+, 83+ TOTW, Winter Wildcards Crafting, etc.), squad builder, opening packs, fodder, "grindear", "generar income", selling or listing tradeable players on the transfer market. Also trigger for Spanish phrasing like "completa el SBC", "vende mis tradeables", "abre los sobres", "grindea", "haz el SBC con este filtro".
---

# EA FC Ultimate Team Grind (SBC + mercado)

Playbook para operar el club desde el navegador real del usuario (Chrome + extensión browse): completar SBCs de grindeo con filtros, abrir sobres propios sin riesgo, y vender cartas tradeables para generar monedas.

> ⛔ **REGLA INQUEBRANTABLE DEL FODDER:** en ningún SBC se meten cartas especiales (TOTW/In Form, promo, cualquier `_rareflag` ≠ 0) ni jugadores importantes; **solo cartas comunes de oro, plata o bronce**. Excepción única: que el usuario lo indique para un desafío importante; **aun así, antes de tocar nada avisa con la LISTA COMPLETA de las cartas especiales que vas a intercambiar (nombre, media, id, rareza y score) y espera su confirmación explícita** (incluye SBCs que pidan TOTW como el 10x 82+: párate y pregunta). Ante la duda, no lo metas: pregunta.

## Cuándo usarla
- El usuario pide completar SBCs (diarios, upgrades, Winter Wildcards Crafting, TOTW…) con reglas concretas (solo untradeables, media máxima, excluir plantilla activa, ignorar posición…).
- El usuario pide grindear / abrir sobres / reciclar fodder / generar income / vender jugadores tradeables.
- El usuario está en la Web App de EA FC Ultimate Team (Chrome) y quiere manejar el club.

## Reglas de oro (seguridad)
1. **Nunca pagues nada.** Si aparece un modal de compra ("Get Pack — … for X FUT Coins? Ok SPACE / Cancel ESC"), pulsa **Cancel** (≈ 676, 554).
2. **"Quick Open" solo dentro de My Packs propios.** Si en la vista de Packs ya no aparece "My Packs" (o el botón Quick Open va con precio), para: lo que sigue son ofertas de pago de la tienda.
3. **Verifica con el estado JS antes de enviar un SBC** (eval world `'main'`): requisitos en verde, botón Submit habilitado, y cartas correctas (untradeable si toca, rating, que no sean de la plantilla activa).
4. **Protege los TOTW y la plantilla activa.** En el Squad Builder pon **Rarity = Common** (evita rf3/TOTW), **Exclude Active Squad Players = ON** y **Untradeables Only** según el caso. No toques el Work Area (no se consume, pero puede ser del usuario).
5. **⛔ REGLA INQUEBRANTABLE — fodder solo de cartas comunes (oro, plata o bronce).** En ningún SBC se meten cartas especiales (TOTW/In Form, promo, cualquier `_rareflag` ≠ 0) ni jugadores que el usuario marque como importantes. Única excepción: que el usuario lo pida explícitamente para un desafío importante; **aun así, antes de seleccionar o enviar nada, entrégale la LISTA COMPLETA de las cartas especiales que vas a intercambiar (nombre, media, id, `_rareflag`/rareza y `sbsScore`) y espera su confirmación explícita**. Aplica a todos los flujos (Squad Builder, Club Search manual y one-click) y **también cuando el propio SBC pida TOTW** (p. ej. 10x 82+): si el requisito exige un TOTW, **para y pide confirmación** antes de añadirlo.
   - **Checklist obligatorio antes de seleccionar/enviar:** cada carta debe cumplir `_rareflag === 0` (común oro/plata/bronce) en el estado JS. En el Squad Builder pon siempre **Rarity = Common**; en Club Search manual no elijas filas con sbcScore de TOTW (p. ej. 513, 425, 1038) ni nombres TOTW; en one-click filtra `item._rareflag === 0`. Si el score no alcanza con cartas comunes, **pide permiso**; no lo "resuelvas" metiendo especiales.
   - Incidente que originó la regla: se gastaron 4 especiales (Maddison 86, Giroud 86, Héctor Bellerín 85, Adeyemi 85) en un 83+ TOTW antes de que la regla existiera. No debe repetirse.
6. **Antes de vender (o de tocar algo caro) propón la lista y precios al usuario y espera su OK.**
7. En `execute` no hay `setTimeout` global: usa `tools.browse.wait_for({tab, ms})` o `await new Promise(r => setTimeout(r, ms))` dentro de un eval.

## Cómo pilotar la app
- Herramientas: `tools.browse.eval({tab, world:'main', expression})`, `tools.browse.click({tab, x, y})` o `{tab, selector}`, `tools.browse.press`, `tools.browse.wait_for`, `tools.browse.navigate`.
- Los clics DOM (`el.click()`) **no** valen para tiles, tabs ni listas (la app usa eventos reales) → `tools.browse.click` con el centro del rect. Única excepción conocida: cerrar el popover de EasySBC (`.easysbc-popover__iconButton`) sí funciona con DOM click.
- Recalcula siempre los centros con `getBoundingClientRect()`: las coordenadas de abajo son de un viewport 1792×976.
- Vista actual: `c = window._appMain.getRootViewController().presentationController.presentedViewController.currentController.currentController`; `c.constructor.name`.
- Datos: `window.repositories.Item.club.items._collection`, `.storage._collection`, `.transfer._collection`, `.unassigned._collection`; `window.repositories.Store.myPacks._collection`; `services.SBC.repository.getSetById(id)`.
- Abrir un SBC: pestaña SBC (48, 334) → tile `.ut-sbc-set-tile-view` cuyo `.tileTitle` sea el nombre exacto → `scrollIntoView({block:'center'})` → wait 900 → click centro → wait 3200 → cerrar popover EasySBC → wait 1000.
- Si la vista queda en blanco o rota: `browse.navigate({tab, action:'reload', timeout:60000})`, wait ~20 s (el login se resuelve solo a Home) y vuelve a la pestaña SBC.

## Los 3 flujos SBC
1. **Squad Builder con filtros** (Winter Wildcards Crafting, Daily Bronze/Silver): panel `.ut-squad-builder-view`; activa toggles por texto, OVR máx., Sort "Rating Low to High", Rarity "Common"; Build; verifica 7/7 y 2/2; Submit.
2. **Llenado manual por Club Search** (10x 82+ o cualquier SBC con media/mezcla de calidades): click slot → Add Player → filtros (Quality, OVR, toggles) → Search → fila → Swap Player.
3. **SBC one-click (Work Area)** (85+, 83+ TOTW): `viewModel`, paginación `g._eNextPage()`, selección por score → Review Selection → Confirm Submission → modal.

Detalle paso a paso con selectores y coordenadas: **`references/sbc-flows.md`**.

## Ciclo de grindeo diario (orden recomendado)
1. **Daily Bronze ×3** (1 bronce → sobre de 12 bronces) y **Daily Silver ×3** (1 plata → sobre de 12 platas).
2. **Daily Gold ×3** (5 platas + 5 bronces → sobre de 10 oros 75-82). Se llena a mano (§B): el Squad Builder no respeta la mezcla.
3. **10x 82+ ×3** (11 jugadores, media ≥81, ≥1 TOTW → sobre de 10× 82+): receta 10×83 comunes + 1 TOTW 83.
4. **85+ ×3** (5.000 score → 1 oro 85+): receta 6×84 comunes + 1 bronce = 5.000 exacto.
5. **Winter Wildcards Crafting en bucle** con todos los oros comunes untradeables ≤82 (Rarity Common, OVR 45-82, Sort Low to High): cada envío da un 5x79+ pack; ábrelos y recicla los 79-82 hasta que no llegue para 7.
6. **83+ TOTW 1-14 Upgrade**: cuello de botella = TOTW. Cuesta 15.000 score (p. ej. 18×84 comunes + 3 bronces; solo cartas comunes untradeables, nunca especiales ni TOTW salvo indicación expresa del usuario y con su confirmación). Úsalo solo cuando se agoten los TOTW y el usuario lo pida.

Economía, tabla de SBCs, tabla de `sbsScore`, recetas y reglas de parada: **`references/grind-plan.md`**.

## Abrir sobres (Store → Packs → My Packs)
Store (48, 517) → tile Packs (≈ 718, 280) → `UTStorePackViewController` ('My Packs'). Mientras exista texto `My Packs` y un botón **Quick Open** visible: click en su centro → wait ~2.5 s → `UTUnassignedItemsSplitViewController` → click selector `.futgenie-organise-unassigned-btn` → wait → vuelve a Packs → repetir. Cuando desaparezca My Packs, **para**. Detalle: **`references/sbc-flows.md` §D**.

## Vender tradeables (mercado)
Lee `window.repositories.Item.transfer._collection` (pila 5): `_rating`, `_rareflag`, `_staticData.name`, `_marketAverage`, `discardValue`, `_itemPriceLimits.minimum`, `_auction._tradeState` ('inactive' sin listar, 'expired', 'active', 'closed'/vendida). Propón precios usando `_marketAverage` redondeado a 50 (puja = mínimo/permitido; BIN = media), presenta la lista completa y espera OK. Luego lista fila a fila en la UI (panel `.ut-quick-list-panel-view`), relista las 'expired' con **Re-list Item**, y las de bronce/raras con **List on Transfer Market**. Detalle: **`references/market-selling.md`**.

## Referencias
- `references/app-internals.md` — controladores, repos, campos de item, `sbsScore`, helpers JS.
- `references/sbc-flows.md` — flujos paso a paso (Squad Builder, Club Search manual, one-click, sobres).
- `references/market-selling.md` — leer la lista de transferibles, poner precios, listar, relistar expiradas.
- `references/grind-plan.md` — economía, tabla de SBCs, recetas de score, cuello de botella TOTW.
