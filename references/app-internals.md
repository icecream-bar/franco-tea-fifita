# App internals (EA FC Ultimate Team Web App)

Todo lo de aquí se obtuvo sondeando la app real con `tools.browse.eval({tab, world:'main', expression})`. Los nombres de clases y campos pueden cambiar con parches; si algo falla, vuelve a explorar con los helpers.

## Helpers base

```js
// En execute:
const tab = <id>;
const E = async (expr) => (await tools.browse.eval({tab, world:'main', expression: expr})).value;
const w = (ms) => tools.browse.wait_for({tab, ms});

// Vista actual:
const ctrl = async () => E(`(() => { try { return window._appMain.getRootViewController().presentationController.presentedViewController.currentController.currentController.constructor.name; } catch(e) { return 'ERR:'+e; } })()`);

// Controlador:
// c = window._appMain.getRootViewController().presentationController.presentedViewController.currentController.currentController
```

> Truco: dentro de `eval` world `'main'` sí existe `setTimeout` (usa `await new Promise(r => setTimeout(r, ms))`). Evita nombrar variables `top`, `name`, etc. en expresión global (choques con `window`). Para devolver objetos con referencias circulares (p.ej. `_auction`), extrae solo campos escalares.

## Vistas / controladores observados
| Pantalla | Clase |
|---|---|
| Home | `UTHH` / hub principal (login se resuelve solo) |
| Hub SBC | `UTSBCHubViewController` |
| Detalle SBC (escuadra) | `UTSBCSquadSplitViewController` → `leftController` = `UTSBCSquadOverviewViewController` (`_squad` = UTSquadEntity), `rightController` = slot / challenge details |
| Slot vacío | `UTSlotDetailsViewController` (botón Add Player) |
| Búsqueda en club | `UTClubSearchFiltersViewController` (panel `.ut-club-search-filters-view`) |
| Resultados búsqueda | `UTSelectItemFromClubViewController` (`.listFUTItem.has-action`) |
| Comparar / swap | `UTSwapComparePlayersViewController` (botón `Swap Player`) |
| SBC one-click | `UTOneClickSBCWorkAreaSplitViewController` (left: `view` + `viewModel`) |
| Revisión one-click | `UTOneClickSBCReviewSplitViewController` (Confirm Submission) |
| Store hub | `UTStoreHubViewController` |
| Packs (My Packs) | `UTStorePackViewController` |
| Unassigned | `UTUnassignedItemsSplitViewController` |
| Lista transferibles | `UTTransferListSplitViewController` (left `UTTransferListViewController`, right `UTItemDetailsViewController`) |

## Repositorios
```js
window.repositories.Item.club.items._collection      // jugadores en club (mapa id→item)
window.repositories.Item.storage._collection          // SBC Storage (pila 10)
window.repositories.Item.transfer._collection         // lista de transferibles (pila 5)
window.repositories.Item.unassigned._collection       // unassigned
window.repositories.Store.myPacks._collection         // sobres (puede estar desactualizado)
services.SBC.repository.getSetById(<id>)              // set SBC (timesCompleted, repeats, etc.)
```
`_collection` NO es array: usa `Object.values(...)`.

### Campos de item relevantes
| Campo | Notas |
|---|---|
| `type` | `'player'`, etc. filtrar por `'player'` |
| `_rating` / `_staticData.name` | media y nombre |
| `_rareflag` | 0 = oro común; 3 = oro raro/TOTW; otros = especiales promocionales |
| `tradable` | bool |
| `utasPile` | 5 = transfer, 7 = club, 10 = SBC Storage, 11 = (otra) |
| `sbsScore` | puntos que aporta en SBCs one-click |
| `limitedUseType`, `loans` | cedido = `limitedUseType > 0 || loans > 0` |
| `preferredPosition`, `subtype` | posición |
| `id`, `definitionId` | instancia y definición (mismo jugador) |
| `timestamp` | unix seg de adquisición (útil para "cartas de hoy") |
| `_marketAverage`, `discardValue`, `_itemPriceLimits` | mercado (ver market-selling.md) |
| `_auction._tradeState` | inactive / expired / active / closed |

### Plantilla activa (KNOWN_ACTIVE)
La plantilla activa es el squad con `_isActive: true` dentro de `window.repositories.Squad.squads._collection` (colección por usuario; en la sesión original la clave externa era el id de usuario y dentro había un mapa de squads). Sus jugadores se pueden leer de su estructura de `_players`/`_collection` (explora `Object.keys(squad)`).

Heurística para excluir "jugadores de plantilla activa" en SBCs, sin hardcodear ids: recoge los `item.id` de la plantilla activa y también sus `definitionId` (porque puede haber otra copia del mismo jugador en club/storage). Al verificar: `!activeIds.has(item.id) && !activeDefs.has(item.definitionId)`.

```js
// Ejemplo: bolsa de elegibles WW (oro común, untradeable, no cedido, 75-82, no plantilla activa)
const coll = (p) => Object.values(p && p._collection ? p._collection : {}).filter(i => i && i.type === 'player');
const all = [...coll(window.repositories.Item.club.items), ...coll(window.repositories.Item.storage)];
const actDefs = new Set(/* definitionId de los items de plantilla activa */);
const elig = all.filter(i => i._rareflag === 0 && !i.tradable && !((i.limitedUseType||0) > 0 || (i.loans||0) > 0)
  && i._rating >= 75 && i._rating <= 82 && !activeIds.has(i.id) && !actDefs.has(i.definitionId));
```

## SBC sets: modelo de datos
En el hub (`UTSBCHubViewController`):
```js
c._viewmodel.sets._collection  // mapa id→set (46 sets): id, name, timesCompleted, repeats, repeatabilityMode, refreshInterval, endTime, description
const set = services.SBC.repository.getSetById(id);
// challenges:
await new Promise(res => services.SBC.requestChallengesForSet(set).observe(null, (a,b) => res(b||a)));
// resp.data.challenges[0]: id, name, type (BRICK_CHALLENGE | OPEN_CHALLENGE | ONE_CLICK_CHALLENGE), formation, repeatable,
//   eligibilityRequirements [{count, kvPairs:{_collection:{KEY:[val]}}, scope}], scoreRequirement, submittedScore, timesCompleted, status
```
`SBCEligibilityKey` (global): 2=PLAYER_COUNT, 3=PLAYER_QUALITY, 17=PLAYER_LEVEL (1 Bronze, 2 Silver, 3 Gold), 18=PLAYER_RARITY ([3] = Team of the Week), 19=TEAM_RATING, 26=PLAYER_MIN_OVR, 40/41 = OVR mínimo / atributo (one-click).

## sbsScore (puntos por carta en one-click, observado FC 26)
| Media | Común (rf0) | Nota |
|---|---|---|
| 48-64 (bronce) | 20 | |
| 65-74 (plata) | 35 | |
| 75 / 76 / 77 / 78 / 79 | 90 / 100 / 120 / 140 / 160 | |
| 80 | 180 (rf3 225) | |
| 81 | 280 (rf3 350) | |
| 82 | 340 (rf3 425) | |
| 83 | 410 (rf3 513) | |
| 84 | 830 (rf3 1038) | |
| 85 | 2100+ | especiales varían |
| 86 | 4100+ | |
| 87 | 5500+ | |
| 88 | 8300+ | |
| 89 | 11000+ | |
| 90 | 14000+ | |
| 91 | 19000+ | rf3 23750 |

Las cartas especiales varían: lee siempre `item.sbsScore` real de cada carta.

## Navegación / tab bar (viewport 1792×976)
Home (48,151) · FUTGenie (48,212) · Squads (48,273) · **SBC (48,334)** · Evolutions (48,395) · Transfers (48,456) · **Store (48,517)** · Club (48,578) · Settings (48,936).

## Recuperación
- Si una vista queda en blanco o aparece `---`: `browse.navigate({tab, action:'reload', timeout:60000})` → wait ~20 s (login se resuelve a Home) → click real en pestaña SBC (48,334).
- EasySBC mete un popover al abrir un SBC: cerrar con `document.querySelector('.easysbc-popover__iconButton').click()` (DOM click) → wait ~1000.
- `Escape` desde el detalle de un SBC vuelve al hub (espera ~1.5-2 s). No lo uses dentro del Squad Builder si no quieres cerrar el panel.
