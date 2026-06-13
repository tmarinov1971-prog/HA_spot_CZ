# EDC Report Home Assistant add-on

Lokální Home Assistant add-on pro EDC vyhodnocení přetoků, sdílení a výkupu ČEZ.

## Instalace

### Varianta A: lokálně přes `/addons`

1. V Home Assistant otevři terminál / Samba / Studio Code Server.
2. Do `/addons` zkopíruj celou strukturu repozitáře, tedy `repository.yaml` a složku `edc_report`.
3. V HA otevři **Settings → Add-ons → Add-on Store**.
4. V menu vpravo nahoře dej **Check for updates** nebo reload lokálních add-onů.
5. Nainstaluj add-on **EDC Report**.
6. Zapni **Start on boot** a spusť add-on.

### Varianta B: vlastní GitHub add-on repozitář

1. Vytvoř GitHub repozitář.
2. Nahraj do něj `repository.yaml` a složku `edc_report`.
3. V HA otevři **Settings → Add-ons → Add-on Store → tři tečky → Repositories**.
4. Vlož URL GitHub repozitáře.
5. Nainstaluj add-on **EDC Report**.

Webové rozhraní poběží na portu `8765`.

## Dashboard

Do Home Assistant dashboardu můžeš přidat Webpage kartu:

```yaml
type: iframe
title: EDC přetoky
url: "http://homeassistant.local:8765/"
aspect_ratio: 90%
```

Pokud používáš HTTPS přístup do Home Assistant, prohlížeč může blokovat HTTP iframe. V takovém případě je lepší používat web UI add-onu přes tlačítko **Open Web UI**, nebo později doplnit ingress podporu.

## REST senzory

Po každém výpočtu add-on vystaví poslední výsledek:

```text
http://homeassistant.local:8765/api/latest
```

V Home Assistant lze použít stejnou REST konfiguraci jako v `home_assistant_example.yaml` z původní aplikace, jen URL změň na add-on adresu.

## Archiv

Add-on ukládá výpočty do perzistentního `/data/archive`.

Příklad:

```text
/data/archive/2026-05.json
/data/archive/2026-06.json
```

Když nahraješ další CSV za stejný měsíc, měsíc se aktualizuje. Ostatní měsíce zůstanou uložené a v UI jsou v sekci **Archiv výpočtů**.
