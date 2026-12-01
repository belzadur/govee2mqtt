# Eigene Fassung (belzadur)

Zweig `belzadur` = wez/govee2mqtt Version 2026.03.25-ab9deb66 plus nur
[wez/govee2mqtt#720](https://github.com/wez/govee2mqtt/pull/720) (Nathan Guenther):
die Bruecke meldet ihre Verfuegbarkeit jede Minute erneut "online". Ohne das bleiben nach
einem HA-Neustart alle Govee-Entitaeten `unavailable`, wenn das einmalige "online" ankommt,
bevor HA das Thema wieder abonniert hat (wez/govee2mqtt #110, #227, #572).

Dazu eine eigene Aenderung (ab App-Version `-b2`, 01.11.2026): feste Werte, die die Bruecke nur
einmal nach der Anmeldung schickt (`GlobalFixedDiagnostic`, heute nur `Version`), gehen mit
Retain an den Broker (`HassClient::publish_retained`). Sonst gingen sie beim selben Wettlauf
verloren, und `sensor.govee_to_mqtt_version` bliebe bis zum naechsten Neustart der Bruecke `unknown`.

Ab `-b3` (01.11.2026): `addon/config.yaml` nennt den Konfigurationsordner `app_config` statt `addon_config`
(Supervisor seit 2026.07, sonst Warnung „legacy map type“). Gleicher Ordner, nur der neue Name
(Supervisor 2026.10.5, `supervisor/docker/app.py`).

Ab `-b4` (23.11.2026): Bei der Deckenlampe H60A6 geht "Aus" ueber die Platform API (Cloud) statt
ueber LAN. Firmware 1.00.48 startet die Lampe bei einem LAN-"turn off" neu, danach geht sie von selbst
wieder an (wez/govee2mqtt#747). Danach nur eine LAN-Statusabfrage, damit HA "aus" sieht. Alles andere
(Ein, Helligkeit, Farbe) bleibt LAN. `lan_turn_off_reboots_device` in `src/service/state.rs`; wieder
entfernen, sobald Govee die Firmware repariert.

Ab `-b5` (01.12.2026): Lampen ohne LAN-Weg (nur Cloud, z. B. Ambilight H605C) bekommen bei "Ein" mit
Helligkeit oder Farbe zuerst ausdruecklich den Einschaltbefehl. wez schickt ihn dann nicht und verlaesst sich
darauf, dass die Lampe die Helligkeit als "ein" versteht; am 01.12.2026 tat die H605C das nicht (Cloud
"success", Lampe blieb aus). `needs_explicit_power_on` in `src/service/hass.rs`. LAN-Lampen (Schlaflicht H60A6)
unveraendert.

Zweig `main` bleibt der unveraenderte Stand von wez.

App-Quelle in HA: `https://github.com/belzadur/govee2mqtt#belzadur`.
Abbild: `ghcr.io/belzadur/govee2mqtt-addon:<version>`, gebaut von
`.github/workflows/belzadur-addon.yml`. Neue Version = `version` in `addon/config.yaml` erhoehen.
