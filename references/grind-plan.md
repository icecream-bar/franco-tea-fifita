# Plan de grindeo y economía (FC 26, temporada dic-2026)

Los ids/nombres son de la temporada en que se documentó. Antes de ejecutar, comprueba en el hub que existen y que sus requisitos/repeticiones coinciden (ver `app-internals.md` → modelo de datos SBC).

## Tabla de SBCs
| SBC | set id | Tipo | Requisitos | Coste recomendado | Recompensa | Repeticiones |
|---|---|---|---|---|---|---|
| Daily Bronze Upgrade | 295 | escuadra (brick) | Bronze ≥1, 1 jugador | 1 bronce (menor rating) | Large Bronze Players Pack (12 bronces U) | 3/día (refresco 24 h) |
| Daily Silver Upgrade | 293 | escuadra (brick) | Silver ≥1, 1 jugador | 1 plata | Large Silver Players Pack (12 platas U) | 3/día |
| Daily Gold Upgrade | 294 | escuadra (brick) | Silver ≥5 + Bronze ≥5, 10 jugadores | 5 platas + 5 bronces | 10x 75-82 Gold Players Pack (U) | 3/día |
| 10x 82+ Upgrade | 310 | open challenge (11 jug.) | TOTW ≥1, Team Rating ≥81, 11 jugadores | 10×83 comunes + 1 TOTW 83 (media 83.0) | 10x 82+ Gold Players Pack (U) | 3/día |
| 85+ Upgrade | 275 | one-click | score 5.000, OVR mín 45, máx 30 cartas | 6×84 comunes + 1 bronce = 5.000 | 1× 85+ Gold Player Pack (U) | 3/día (expira pronto) |
| 83+ TOTW 1-14 Upgrade | 322 | one-click | score 15.000, OVR mín 45, máx 30 cartas | 18×84 comunes + 3 bronces = 15.000 — solo oros comunes, nunca especiales/TOTW | 1× 83+ TOTW 1-14 Player Pack (U) | ilimitado |
| Winter Wildcards Crafting Upgrade | 274 | escuadra (brick) | Min Gold, 7 jugadores | 7 oros comunes U ≤82 | 5x 79+ Players Pack (U) | repetible |

## Orden diario recomendado
1. **Daily Bronze ×3** y **Daily Silver ×3**: rendimiento neto +11 cartas por envío. Alimentan al Daily Gold.
2. **Daily Gold ×3**: 15 platas + 15 bronces → 30 oros 75-82 U. Se llena a mano (Club Search §B).
3. **10x 82+ ×3**: consume 30 oros 83 comunes + 3 TOTW → 30 cartas 82+ (suele incluir TOTW 82). Es ligeramente positivo en `sbsScore`.
4. **85+ ×3**: consume 18 oros 84 comunes + 3 bronces → 3 oros 85+. Es el sumidero de los 84 comunes.
5. **Winter Wildcards Crafting en bucle**: gasta todos los oros comunes untradeables ≤82 (filtro: Untradeables Only ON, Exclude Active ON, Ignore Position ON, Gold, OVR 45-82, Sort Low to High, **Rarity Common**). Cada envío = 1 sobre 5x79+; ábrelo y recicla los 79-82 en más envíos hasta que <7 elegibles.
6. **83+ TOTW** solo si se agotan los TOTW (ver abajo).

Tras cada tanda larga, mira el contador del hub: `EA SBC Softban Limit: Hourly x/90 | Daily x/300`.

## Recetas de score (one-click)
- **85+ (5.000)**: 6×84 común (830) + 1 bronce (20) = 4.980 + 20 = **5.000 exacto** (7 cartas).
  Alternativas: 12×83 común (410×12=4.920) + 4 bronces = 5.000; 4×84 + 2×83 + 5×80 = 3.320+820+900 = 5.040.
- **83+ TOTW (15.000)**: 18×84 común (14.940) + 3 bronces (60) = **15.000**. Alternativas con oros comunes: 4×86 común (4.100×4=16.400); 1×85 común (2.100) + resto. Nunca especiales, TOTW ni jugadores importantes.
- **10x 82+**: 10×83 común (10×410=4.100) + 1 TOTW 83 (media 83.0 ≥ 81). Cualquier TOTW sirve; el TOTW fila aparece primero en la búsqueda.

## sbsScore (resumen)
48-64: 20 · 65-74: 35 · 75: 90 · 76: 100 · 77: 120 · 78: 140 · 79: 160 · 80: 180 · 81: 280 · 82: 340 · 83: 410 · 84: 830 · 85+: 2100+ (lee `item.sbsScore` real).

## Cuello de botella: TOTW (In Form)
- Cada 10x 82+ consume 1 TOTW (3/día). Los sobres 10x 82+ devuelven TOTW a veces (en la sesión: 2 TOTW 82 en 3 sobres).
- El 83+ TOTW cuesta 15.000 de score (~18×84 comunes) por 1 carta: es caro. **Úsalo solo cuando no queden TOTW baratos** y solo con oros comunes que no necesites; nunca especiales, TOTW ni jugadores importantes.
- Protege los TOTW: en el Squad Builder de WW usa **Rarity = Common**; no metas TOTW en SBCs de escuadra salvo que el SBC lo pida (10x 82+) o el usuario lo autorice.

## Reglas de parada / buenas prácticas
- Si un Build llena **menos de 7** (o falla `Requirements 2/2` / Submit sigue `disabled`): **no envíes**; deja constancia de lo que falta y qué cartas quedaron en el squad parcial. Abre los sobres pendientes y reintenta si con eso alcanza.
- Verifica siempre: `tradable === false` (si el filtro lo pide), `_rating` dentro del rango, `_rareflag === 0`, `!limitedUseType && !loans`, id/definitionId fuera de la plantilla activa.
- No vendas ni quick-sell sin permiso. No toques las cartas 84+ ni especiales al vender "fodder malo".
- **⛔ REGLA INQUEBRANTABLE: en SBC solo se meten jugadores comunes de oro, plata o bronce** (nunca especiales rf≠0/3, TOTW/In Form ni jugadores señalados como importantes). Excepción única: el usuario lo indica para un desafío importante **y, antes de tocar nada, se le entrega la LISTA COMPLETA de las cartas especiales a intercambiar (nombre, media, id, rareza y score) y se espera su confirmación explícita**. Si el SBC pide TOTW (10x 82+) o el score no alcanza con cartas comunes, **para y pide permiso**. Checklist: `_rareflag === 0`, Rarity Common en Squad Builder, nada de filas con sbcScore de TOTW (513/425/1038).
- Los sobres ganados van a Store → My Packs (no se abren solos). Abrirlos siempre con el guard de §D.
- Tiempos: ~30-35 s por ciclo WW; ~15-20 s por carta listada en el mercado. Trocea en `execute` de ~95 s.
