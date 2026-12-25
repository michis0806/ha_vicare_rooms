# ViCare Rooms (`vicare_rooms`)

> [!WARNING]
> **Deprecated, no longer maintained.** Use Home Assistant's built-in
> [Viessmann ViCare integration](https://www.home-assistant.io/integrations/vicare/)
> instead. **From Home Assistant 2026.12.0** it provides, per Smart RoomControl
> room: **temperature**, **humidity**, **window** (open-window detection) and
> **condensation risk**.
>
> **Not provided by the core integration** (checked against 2026.12.3 and the
> development branch on 2026-12-25):
>
> - the **Normal temperature** and **Reduced temperature** setpoint sensors. There
>   is no replacement. If your dashboards or automations need them, keep that in
>   mind before removing ViCare Rooms.
> - RoomControl devices with the model `E3_RoomControl_One_522`, which the core
>   integration skips as unsupported.
>
> ### Migration
>
> 1. Update Home Assistant to 2026.12.0 or newer.
> 2. Set up **Viessmann ViCare** under *Settings → Devices & services*, following
>    its [documentation](https://www.home-assistant.io/integrations/vicare/)
>    (it needs a Viessmann API client ID). If it is already set up, restart or
>    reload it.
> 3. Check that the devices **Room 0**, **Room 1**, … appear. The numbers are the
>    same room indices that ViCare Rooms uses.
> 4. Note the names you gave your rooms and the entity IDs you use. Then delete
>    **ViCare Rooms** under *Settings → Devices & services*, remove it in HACS and
>    restart Home Assistant. Also remove a `vicare_rooms:` entry from
>    `configuration.yaml` if you still have one.
> 5. Redo by hand, because nothing is migrated: room names and areas, entity IDs
>    in automations, scripts and dashboards (the core entities are new ones), and
>    any customisations. Recorded history is not moved by these steps.
>
> Also different: the core integration polls every 60 seconds per gateway
> (ViCare Rooms: every 5 minutes), and Viessmann limits each API client to 1,450
> calls per day.
>
> [Deutsche Fassung](#deutsch)

Home Assistant custom integration that exposes **per-room temperature, humidity
and heating setpoints** from a Viessmann **Smart RoomControl** (ViCare room control)
as proper sensor entities — one device per room.

[Deutsche Beschreibung weiter unten.](#deutsch)

## What it does

This integration was written when the official
[ViCare integration](https://www.home-assistant.io/integrations/vicare/) did not
expose the room values of a Smart RoomControl (see the notice above). It reads the `rooms.*.sensors.temperature` / `rooms.*.sensors.humidity` features
of the RoomControl device directly from the Viessmann API and creates:

- one **device per room** (linked to a "ViCare RoomControl" hub device),
- a **temperature** and a **humidity** sensor per room (localized entity names via
  device classes — works in every Home Assistant language),
- a **normal temperature** and a **reduced temperature** sensor per controlled room:
  the heating setpoints of both levels as configured in the ViCare app
  (`rooms.*.temperature.levels.{normal,reduced}.heating`). Which level is currently
  active is not exposed by the API,
- an **open window** binary sensor per room with open-window detection
  (`rooms.*.sensors.openWindow`). Detection phases usually last only a few minutes;
  with the 5-minute polling interval short phases can be missed.

Values are the room aggregates computed by the RoomControl (weighted average of the
climate sensors assigned to a room). Individual climate-sensor readings are **not
available** through the public Viessmann API.

## Requirements

- Home Assistant **2026.10.0 or newer**.
- A Viessmann account and API client for **ViCare Rooms** (see below).
- The official ViCare integration is optional. ViCare Rooms authenticates independently.
- A Viessmann gateway with a **Smart RoomControl** device.

## Installation

### HACS (custom repository)

Click the HACS badge above, or manually:

1. HACS → Integrations → ⋮ → *Custom repositories*
2. Add `https://github.com/michis0806/ha_vicare_rooms` (category: Integration)
3. Install **ViCare Rooms** and restart Home Assistant.

### Manual

Copy `custom_components/vicare_rooms/` into your `config/custom_components/` folder
and restart Home Assistant.

## Authentication

ViCare Rooms uses its **own OAuth authorization** with PKCE. It never reads tokens
or credentials from the official ViCare integration. Home Assistant stores and
refreshes the tokens for ViCare Rooms automatically; your Viessmann password is
entered only on the Viessmann sign-in page.

1. Sign in to the [Viessmann developer portal](https://app.developer.viessmann-climatesolutions.com/)
   with the account used by your ViCare app.
2. Create an API client, for example named **ViCare Rooms**, with Google reCAPTCHA
   **disabled** and this redirect URI: `https://my.home-assistant.io/redirect/oauth`.
3. Copy the **Client ID**. New clients may take up to an hour to become active.
4. Add **ViCare Rooms** in Home Assistant and enter the Client ID in the
   integration's own setup dialog. No client secret is requested. The client is
   stored automatically in Home Assistant Application Credentials.
5. Follow the redirect to Viessmann and authorize access, then select your gateway
   if more than one Smart RoomControl is found.

If you do not use the My Home Assistant integration, register your instance's
`<Home Assistant URL>/auth/external/callback` as the redirect URI instead.

### Invalid redirection URI

If Viessmann reports `Invalid redirection URI`, open the API client matching the
Client ID you entered and add exactly `https://my.home-assistant.io/redirect/oauth`
to its allowed redirect URIs, without a trailing slash. Save the client, then
restart the sign-in flow in Home Assistant. Changing the client secret cannot fix
this error. If My Home Assistant is disabled, use the instance callback described
above instead.

### Updating from 1.x

After updating and restarting, the existing entry asks you to **re-authenticate**.
Complete the steps above through that prompt, using the account that contains the
existing gateway. **Do not delete the integration or add a replacement entry.**
The existing config entry, gateway and sensor unique IDs, entity IDs, known rooms
and custom room names are preserved. Each configured gateway requires its own
sign-in. No credentials or tokens are copied from the official ViCare integration.

The legacy `vicare_rooms:` YAML key no longer creates a configured entry, because
OAuth requires an interactive login. Remove the key from `configuration.yaml`;
existing entries continue through the re-authentication prompt.

## Setup

Settings → Devices & services → *Add integration* → **ViCare Rooms**.
Installation, gateway and RoomControl are discovered automatically; if you have
several gateways with room control you can pick one (one config entry per gateway).

Configuration is performed in the UI; YAML cannot complete the OAuth login.

## Room names

The Viessmann endpoint that returns room names
(`/iot/v2/equipment/installations/{id}/rooms/map`) is **monetized** and answers
`402 PACKAGE_NOT_PAID_FOR` for regular API access. The integration tries it anyway —
if your API package includes it, real room names are used automatically.

Otherwise rooms are called "Room N" / "Raum N". Use the integration's **Configure**
dialog to assign your own name per room index (`room_0`, `room_1`, …); the room
indices match the order of the rooms in the ViCare app.

## Behavior on API outages

Values are polled every 5 minutes. If the Viessmann API fails temporarily, the last
known values are kept for up to 30 minutes before entities become `unavailable`.
Authorization failures immediately request a new sign-in instead of being hidden
by this grace period. A separate OAuth login does not guarantee a separate API
quota: account for the combined requests if the official integration is also used.

## Icon

The integration ships its own brand icon (`brand/` folder inside the integration);
Home Assistant 2026.3 or newer picks it up automatically.

## Disclaimer

This project is not affiliated with Viessmann. Use at your own risk.

---

## Deutsch

> [!WARNING]
> **Veraltet, keine Weiterentwicklung.** Bitte stattdessen die in Home Assistant
> enthaltene [ViCare-Integration](https://www.home-assistant.io/integrations/vicare/)
> verwenden. **Ab Home Assistant 2026.12.0** liefert sie je Raum des Smart
> RoomControl: **Temperatur**, **Luftfeuchtigkeit**, **Fenster** (Fenster-offen-
> Erkennung) und **Kondensationsrisiko**.
>
> **Nicht in der Core-Integration enthalten** (geprüft am 25.12.2026 gegen 2026.12.3
> und den Entwicklungsstand):
>
> - die Soll-Temperatur-Sensoren **Normaltemperatur** und **Reduzierte Temperatur**.
>   Dafür gibt es keinen Ersatz. Wer sie in Dashboards oder Automationen braucht,
>   sollte das vor dem Entfernen bedenken.
> - RoomControl-Geräte mit dem Modell `E3_RoomControl_One_522`, das die
>   Core-Integration als nicht unterstützt überspringt.
>
> ### Umstieg
>
> 1. Home Assistant auf 2026.12.0 oder neuer aktualisieren.
> 2. **Viessmann ViCare** unter *Einstellungen → Geräte & Dienste* nach der
>    [Dokumentation](https://www.home-assistant.io/integrations/vicare/) einrichten
>    (dafür ist eine Client-ID der Viessmann-API nötig). Ist sie schon eingerichtet,
>    neu starten oder neu laden.
> 3. Prüfen, ob die Raum-Geräte erscheinen (**Room 0**, **Room 1**, …; der
>    angezeigte Name kann je nach Sprache abweichen). Die Nummern sind dieselben
>    Raum-Indizes wie bei ViCare Rooms.
> 4. Eigene Raumnamen und verwendete Entity-IDs notieren. Dann **ViCare Rooms** unter
>    *Einstellungen → Geräte & Dienste* löschen, in HACS entfernen und Home Assistant
>    neu starten. Einen noch vorhandenen Eintrag `vicare_rooms:` aus
>    `configuration.yaml` entfernen.
> 5. Von Hand neu anpassen, da nichts migriert wird: Raumnamen und Bereiche,
>    Entity-IDs in Automationen, Skripten und Dashboards (die Core-Entitäten sind
>    neu) sowie eigene Anpassungen. Der aufgezeichnete Verlauf wird dabei nicht
>    übernommen.
>
> Außerdem anders: Die Core-Integration fragt alle 60 Sekunden je Gateway ab
> (ViCare Rooms: alle 5 Minuten), und Viessmann begrenzt jeden API-Client auf
> 1.450 Aufrufe pro Tag.

Home-Assistant-Integration, die die **Raumtemperaturen und -luftfeuchten** eines
Viessmann **Smart RoomControl** als Sensoren bereitstellt — ein Gerät pro Raum.
Sie entstand, als die offizielle ViCare-Integration diese Werte noch nicht anbot
(siehe Hinweis oben).

Zusätzlich gibt es je geregeltem Raum die in der ViCare-App eingestellten
Soll-Temperaturen als Sensoren **Normaltemperatur** und **Reduzierte Temperatur**.
Welches Niveau gerade aktiv ist, liefert die API nicht. Außerdem meldet ein
Binärsensor **Fenster offen** die Fenster-offen-Erkennung der Raumsteuerung. Die
Phasen dauern meist nur wenige Minuten; bei 5 Minuten Abfrageintervall können kurze
Phasen fehlen.

- Benötigt **Home Assistant 2026.10.0 oder neuer** und eine **eigene OAuth-Anmeldung**
  bei Viessmann. Die offizielle ViCare-Integration ist optional.
- Im [Viessmann-Entwicklerportal](https://app.developer.viessmann-climatesolutions.com/)
  einen API-Client für ViCare Rooms anlegen: Google reCAPTCHA deaktivieren und
  `https://my.home-assistant.io/redirect/oauth` als Redirect-URI eintragen.
  Bei der Einrichtung wird nur die Client-ID abgefragt, kein Client-Secret.
  Neue Clients benötigen ggf. bis zu einer Stunde.
- Installation über HACS (Custom Repository) oder manuell nach
  `config/custom_components/`, danach Neustart.
- Einrichtung über *Integration hinzufügen* → **ViCare Rooms**, anschließend bei
  Viessmann anmelden. Das Gateway wird danach automatisch erkannt bzw. ausgewählt.
- **Update von 1.x:** Die vorhandene Integration fordert zur erneuten Anmeldung auf.
  Diese mit dem bisherigen Viessmann-Konto abschließen, ohne die Integration zu
  löschen. Sensor-IDs, Geräte und Raumnamen bleiben erhalten. Pro Gateway ist
  eine Anmeldung nötig. Den bisherigen YAML-Eintrag `vicare_rooms:` entfernen.
- Tokens werden von Home Assistant automatisch erneuert; bei widerrufener Freigabe
  erscheint eine Aufforderung zur erneuten Anmeldung. Die API-Limits weiterhin
  gemeinsam mit den Abfragen anderer ViCare-Integrationen berücksichtigen.
- **Raumnamen:** Der Namens-Endpunkt der Viessmann-API ist kostenpflichtig
  (HTTP 402 ohne gebuchtes Paket). Namen lassen sich stattdessen im
  **Konfigurieren**-Dialog der Integration je Raum-Index vergeben.
- Bei API-Störungen werden die letzten Werte bis zu 30 Minuten weitergereicht.

Die Werte sind die vom RoomControl gebildeten **Raum-Aggregate** (gewichteter
Mittelwert der zugeordneten Klimasensoren). Einzelwerte der Klimasensoren gibt die
öffentliche Viessmann-API nicht her.

## Development checks

Use Python 3.14 and an isolated virtual environment:

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-test.txt
python -m pytest --asyncio-mode=auto tests
```

Tests use a temporary Home Assistant configuration and a local HTTP server;
no real Viessmann account or production Home Assistant instance is accessed.
GitHub Actions also runs hassfest and the HACS validator.
