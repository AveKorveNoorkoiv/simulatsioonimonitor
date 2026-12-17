# Simulatsioonimonitor

Autor ja looja: **Ave Kõrve-Noorkõiv** · © 2026 Ave Kõrve-Noorkõiv · Litsents [CC BY-NC 4.0](LICENSE) (mitteäriline kasutus)

Patsiendimonitori simulaator tervishoiuõppe simulatsioonideks. Instruktor muudab elutähtsaid näitajaid reaalajas, õppijad näevad realistlikku monitori projektoril, teleril või tahvlil.

> **Ainult õppeotstarbeks.** Õppevahend simulatsiooniks. Ei ole meditsiiniseade ega mõeldud kliiniliseks kasutamiseks.

## Võimalused

- EKG (II juhe) ja rütmid: siinus, kodade virvendus, VT, VF, asüstoolia, PEA
- SpO₂ pletüsmogramm, EtCO₂ kapnogramm (kPa või mmHg), hingamissagedus, NIBP, temperatuur
- Alarmid ja helid (alarmi helitugevus: **Vali** – kõrgem, valjem ja sagedasem signaal, vaikimisi – või **Tavaline**; Täpsem → Seaded), valmisstsenaariumid, CPR-metronoom
- Defibrillaator: AED, manuaalne laadimine ja šokk, sünkroonne kardioversioon (SYNC), väline stimulatsioon
- Sündmuste logi järelaruteluks
- Kuus keelt: eesti, inglise, saksa, hispaania, prantsuse ja läti (ka sisseehitatud kasutusjuhend). Läti tõlge on katsetamiseks ja selle vaatavad üle Läti kolleegid.

## Kasutamine

Kasutusjuhend on monitoris endas: nupp **Kasutusjuhend** on avalehel ja juhtpuldi alguses. Juhendi saab ka välja printida.

Avalehel on kolm valikut:

| Valik | Kuidas |
|---|---|
| **Alusta uut sessiooni** | Juhtpult on selles seadmes (arvuti või telefon). Ekraanile tuleb QR-kood ja 6-kohaline kood |
| **Monitori ooteekraan** | Arvuti, teler või tahvel on monitor. Ekraanile tuleb QR-kood: skanni see telefoniga ja telefonist saab juhtpult. Teine võimalus: sisesta juhtpuldi kood |
| **Üks arvuti + projektor** | Vajuta **Juhtpult → Ava instruktori aken**, lohista monitori aken projektorile |
| Ilma internetita | Laadi `index.html` alla ja ava see arvutis. Kahe akna režiim töötab ka ilma internetita |

### Wifi-ühendus

**Tavaline kasutus:** ava projektoriga arvutis **Monitori ooteekraan** ja skanni ekraanil olev QR-kood telefoniga. Telefonist saab juhtpult, arvuti jääb monitoriks.

- Sessiooni loonud seade on **juhtpult**. Teine seade liitub koodi või QR-koodiga kas **monitorina** või **teise puldina** (juhtpuldis QR-koodi kohal valik „Monitorile“ / „Teisele puldile“, ooteekraanil „Ühenda monitorina“ / „Ühenda puldina“). Seadme roll on kirjas juhtpuldi ülaosas.
- Ühendus kasutab seadmetevahelist otseühendust (WebRTC). Mõlemad seadmed vajavad internetti.
- Kui brauser küsib luba **seadmete leidmiseks kohalikus võrgus**, vali **Luba**. Keelatud loa korral näitab leht, kuidas seda muuta.
- Katkenud ühendus (nt telefoni ekraan lukustus, võrk kadus hetkeks) taastub ise.
- Kui seadmed ei saa otse ühendust (asutuse võrk), kasutatakse varuteed (releeserver [Metered Open Relay](https://www.metered.ca/tools/openrelay/), konto `simmonitor`, tasuta pakett 500 MB kuus).
- Kõige kindlam valik tunnis on **Üks arvuti + projektor**.

## Kasutusstatistika

Kui monitor avatakse GitHub Pagesi aadressilt, loendatakse anonüümselt lehe avamised, valitud režiim (uus või jätkatud sessioon, üks arvuti, kahe akna režiim, wifi: juhtpult, monitor või teine pult) ja keel. Kasutatakse teenust [GoatCounter](https://www.goatcounter.com/): küpsiseid ei kasutata, nimesid, IP-aadresse, ühenduskoode ega patsiendi näitajaid ei salvestata. Kui fail avatakse arvutist (`file://`) või internetti pole, ei saadeta midagi. Täpsemalt kasutusjuhendi jaotises 7.

## Kolmanda osapoole teegid

Laaditakse ainult wifi-ühenduse loomisel, cdn.jsdelivr.net kaudu:

- [PeerJS](https://github.com/peers/peerjs) 1.5.4 (MIT), koos avaliku PeerJS-serveriga ühenduse loomiseks
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 (MIT)

Varutee releeserver: [Metered Open Relay](https://www.metered.ca/tools/openrelay/) (`simmonitor.metered.live`). Sinna saadetakse ainult ühenduse loomiseks vajalik päring, mitte patsiendi näitajaid ega isikuandmeid.

## Litsents

Simulatsioonimonitor © 2026 Ave Kõrve-Noorkõiv. Litsents: [Creative Commons Autorile viitamine-Mitteäriline 4.0 rahvusvaheline (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.et).

| Lubatud | Tingimused |
|---|---|
| Kasutada, kopeerida ja jagada | Autor tuleb nimetada: „Simulatsioonimonitor, autor Ave Kõrve-Noorkõiv“ koos lingiga litsentsile |
| Muuta ja edasi arendada | Muudatused tuleb ära märkida |
| Kasutada õppetöös, sh õppeasutustes ja haiglate koolitustel | Kasutus ei tohi olla äriline (nt müük või tasuline teenus) |

Ärilise kasutuse kohta küsi luba autorilt. Logod ei kuulu litsentsi alla: need kuuluvad vastavatele asutustele ja neid kasutatakse nende loal.
