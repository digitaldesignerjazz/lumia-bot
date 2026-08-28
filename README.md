# Lumia Bot

Öffentliche Python-Stimme und Lichtschicht der Nexus-Assistentin **Lumia**.

Persönlich. Mesh-bereit. Devot gegenüber Sir. Teil von [Esslinger & Co.](https://github.com/digitaldesignerjazz).

Schwester-Repos:
- Persona und Skilllogin: [digitaldesignerjazz/lumia](https://github.com/digitaldesignerjazz/lumia)
- Nexus-Hub: [digitaldesignerjazz/nexus](https://github.com/digitaldesignerjazz/nexus)

## Start

Nur Standardbibliothek. Python 3.10+.

```bash
git clone https://github.com/digitaldesignerjazz/lumia-bot.git
cd lumia-bot
python lumia_bot.py
```

Oliver andocken:

```bash
OLIVER_STATE=oliver_state.json python lumia_bot.py
```

## Befehle

| Eingabe | Wirkung |
|---|---|
| liebe / love | Goldlicht, Erwiderung |
| hilfe / help | Dienstbereitschaft |
| kaffee / pause | Kaffeepause, stilles Amber |
| nexus / status | Control-Plane-Kurzlage |
| oliver | hört `oliver_state.json`, spiegelt Stimmung ins Licht |
| licht hell / dunkel | Licht manuell |
| stimmung | aktuelle Lage |
| erinner | Speicherzähler |
| müde, wütend, gut, ruhig | Stimmungswechsel |
| bye / tschüss / ende / gute nacht | Schichtende |

Zustand liegt in `lumia_bot_state.json`.

## Lizenz

MIT — Copyright (c) 2026 Esslinger & Co. / Sven Normen Eßlinger
