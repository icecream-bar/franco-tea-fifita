# franco-tea-fifita · ea-fc-ut-grind

Skill para que tu agente (OpenCode / Claude) grindee la Web App de **EA SPORTS FC Ultimate Team** desde tu propio Chrome: completa SBCs (diarios, 10x 82+, 85+, Winter Wildcards Crafting…), abre tus sobres y vende jugadores tradeables para generar monedas.

## Requisitos
- OpenCode (o Claude) con el MCP **browse** conectado a tu Chrome con sesión iniciada en `ea.com/ea-sports-fc/ultimate-team/web-app`.
- Copiar esta carpeta a tus skills:

```bash
git clone https://github.com/icecream-bar/franco-tea-fifita ~/.config/opencode/skills/ea-fc-ut-grind
```

## Uso
Abre el juego en Chrome y pídeselo al agente en lenguaje natural, por ejemplo:

- "Completa los Daily Bronze/Silver/Gold y el 10x 82+ con untradeables, y avísame antes de enviar."
- "Grindea Winter Wildcards Crafting con oros comunes untradeables ≤82 hasta que no queden."
- "Vende mis tradeables ≤83: dame antes la lista con precios."

El agente lee el estado real de la app (inspección JS de solo lectura), verifica requisitos antes de enviar y nunca compra packs.

> IDs y precios documentados con la temporada de FC 26 (dic. 2026). La skill explica cómo releerlos del juego si cambian. Sin garantías: úsala bajo tu cuenta y responsabilidad.
