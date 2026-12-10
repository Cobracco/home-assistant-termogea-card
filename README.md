# Termogea Zone Grid Card

Custom card Lovelace per Home Assistant dedicata a Termogea.

## Funzionalita

- griglia zone con stile Termogea
- temperatura corrente e target
- umidita (se esposta negli attributi climate)
- aumento/diminuzione setpoint
- apertura `more-info` al tap sulla tile
- pulsante **IN USO / ESCLUSA** per includere o escludere la zona dall'impianto
- **velocita della ventola** sulle zone servite da un fancoil (vedi sotto)
- **simbolo della porta aperta** sulle zone con un sensore porta (vedi sotto)

### Il pulsante della ventola

Compare **solo sulle zone servite da un fancoil**: sono quelle la cui entita
`climate` espone `fan_modes`. Le zone radianti non lo hanno, e la card non lo
indovina dal nome ne' dalle capacita' della zona &mdash; l'integrazione mappa il
registro della ventola solo dove la centralina conferma che una ventola c'e'.

Un tocco passa alla velocita' successiva, e dall'ultima si torna ad automatico:
`AUTO -> 1 -> 2 -> 3 -> AUTO`. E' lo stesso giro del pannello della centralina,
e le etichette sono quelle scritte li': `1`, `2`, `3`, non i nomi interni di
Home Assistant (`low`, `medium`, `high`).

**La velocita' scelta torna automatica da sola dopo un'ora**, perche' e' cosi'
che si comporta l'integrazione: una velocita' fissa e' quasi sempre una scelta
per il momento, e dimenticarla accesa vuol dire tenere il fancoil al massimo per
giorni. Finche' la ventola non e' su automatico il pulsante e' **rosso**, lo
stesso colore che in questa card significa gia' "stato scelto a mano, non quello
di riposo". L'ora esatta del rientro sta nel titolo del pulsante e
nell'attributo `fan_override_until` dell'entita'.

Il pulsante ha la stessa larghezza in tutti e quattro gli stati: `AUTO` e' piu'
largo di `1`, e senza una misura fissa la riga dei comandi si sposterebbe
proprio mentre la si sta toccando.

### Zona ferma per la porta aperta

Quando l'integrazione spegne una zona perche' la porta e' rimasta aperta un
minuto (`policy_reason: door_open`), la zona e' **grigia** come una zona esclusa
e al posto del target mostra **Esclusa · porta aperta**. Alla chiusura della
porta torna normale da sola: il pulsante IN USO / ESCLUSA non cambia.

Le zone spente per altri motivi (nessuno in casa, impianto spento) restano
arancioni con il loro target; grigie sono solo quelle escluse con il pulsante e
quelle ferme per la porta.

### Il simbolo della porta aperta

Sulle zone a cui l'integrazione (dalla 0.2.16) ha collegato un sensore porta,
accanto alla fiamma e all'omino compare una **porta aperta** (`mdi:door-open`):

- **contorno chiaro** appena la porta si apre: la zona e' ancora accesa, si
  spegne se la porta resta aperta un minuto;
- **rosso pieno** quando la zona e' spenta per la porta (`policy_reason:
  door_open`), finche' la porta non si chiude.

La card legge l'attributo `door_open` dell'entita' `climate`; con
un'integrazione piu' vecchia l'attributo non c'e' e il simbolo non compare.

### Il pulsante IN USO / ESCLUSA

Non e' l'interruttore del riscaldamento: include o esclude la zona dalla
configurazione Termogea. Una zona **ESCLUSA** resta spenta anche se qualcuno la
accende dal termostato, perche' a ogni ciclo la policy la rimette a riposo, e
torna a funzionare solo quando la si rimette **IN USO**.

Per questo l'esclusione chiede conferma, mentre il reinserimento e' immediato.
Per cambiare la temperatura adesso si usano i tasti `-` e `+`.

Prima questo pulsante mostrava `ON` / `OFF` accanto ai tasti della temperatura e
veniva scambiato per l'accensione della zona: chi lo toccava si ritrovava la
stanza fredda senza capirne il motivo.

## Installazione con HACS

1. Vai in **HACS -> Frontend -> Menu (⋮) -> Custom repositories**.
2. Aggiungi questa repository con categoria **Dashboard**:
   - `https://github.com/Cobracco/home-assistant-termogea-card`
3. Installa **Termogea Zone Grid Card**.
4. Riavvia Home Assistant.
5. Fai hard refresh del browser (`Ctrl/Cmd+Shift+R`).

## Configurazione Lovelace

```yaml
type: custom:termogea-zone-grid-card
title: Termogea
title_icon: mdi:air-conditioner
global_power_entity: switch.termogea_power
```

Se hai problemi di cache risorse, usa la variante:

```yaml
type: custom:termogea-zone-grid-card-v2
title: Termogea
title_icon: mdi:air-conditioner
```

Se la plancia mostra ancora codice vecchio, usa la variante v3:

```yaml
type: custom:termogea-zone-grid-card-v3
title: Termogea
title_icon: mdi:air-conditioner
```

Con entita esplicite:

```yaml
type: custom:termogea-zone-grid-card
title: Zone piano terra
entities:
  - entity: climate.termogea_zona_1_climate
    name: Hobby
  - entity: climate.termogea_zona_2_climate
```

## Note

- Se non specifichi `entities`, la card prende automaticamente tutte le entita `climate.termogea_*`.
- `global_power_entity` (opzionale): switch master ON/OFF globale mostrato in alto sulla card.
- Se non specifichi `entities`, la card rileva automaticamente le climate Termogea:
  - prefisso `climate.termogea_*`
  - oppure attributo `zone_id` presente (compatibile con entity_id rinominati, es. `climate.hobby`)
- Se nessuna climate Termogea viene rilevata, fallback automatico su tutte le `climate.*`.
- L'umidita viene mostrata se disponibile nell'attributo `current_humidity` della climate.
- Se `current_humidity` non e valorizzato sulla climate, la card prova fallback sul sensore umidita della stessa `zone_id`.
- Se una zona non ha umidita disponibile, la card non mostra il campo `UR`.
- Colore tile:
  - arancione base
  - verde quando la policy zona e abilitata e `presence_detected` e attivo
- Quando `presence_detected` e attivo, compare una icona persona sulla card zona.
- Il toggle ON/OFF usa solo modalita HVAC realmente supportate dalla zona.
- Il pulsante ventola compare solo se l'entita espone `fan_modes`, ed e disattivato quando l'entita non e disponibile. L'ordine del ciclo e quello dichiarato dall'entita stessa, non uno fisso nella card.
- Se non vedi aggiornamenti, controlla in **Impostazioni -> Dashboard -> Risorse** che non ci siano duplicati tra `/local/...` e `/hacsfiles/home-assistant-termogea-card/...`.
