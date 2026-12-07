# Bill of materials — LineFollower Plan A

Schemarevisie A2 · Eén complete robot, inclusief externe lader.

Elke regel telt mee voor de nabouwprijs, ook bij recup. Het subtotaal is de stukprijs maal het aantal. Voor verpakkingen en de PCB telt het aandeel voor één robot. Verzendkosten zijn uitgesloten.

| Volgnummer | Naam | Omschrijving | Schemaref. | Package (EasyEDA A2) | Nieuw/recup | Kostprijs/stuk (€) | Aantal | Subtotaal (€) | Prijsbasis |
|---:|---|---|---|---|---|---:|---:|---:|---|
| 1 | Dubbele H-brug | Texas Instruments DRV8833PWP met PowerPAD | U1 | `HTSSOP-16-EP` | Nieuw | 3,50 | 1 | 3,50 | Raming |
| 2 | Stroommeetweerstand | 0,27 Ω, 1% | R1, R2 | `R1206` | Nieuw | 0,25 | 2 | 0,50 | Raming |
| 3 | Statusled | Blauw | D1 | `LED-0805` | Nieuw | 0,15 | 1 | 0,15 | Raming |
| 4 | Voedingsled | Groen | D2 | `LED-0805` | Nieuw | 0,15 | 1 | 0,15 | Raming |
| 5 | Ledweerstand | 220 Ω | R3 | `R0805` | Nieuw | 0,05 | 1 | 0,05 | Raming |
| 6 | Ledweerstand | 1 kΩ | R4 | `R0805` | Nieuw | 0,05 | 1 | 0,05 | Raming |
| 7 | Drukknoppen | Start/stop en reset, momentcontact, normaal open | SW2, SW3 | `SW-TACT` | Nieuw | 0,25 | 2 | 0,50 | Raming |
| 8 | Buffercondensator | 220 µF, 16 V, gepolariseerd | C1 | `CAP-RADIAL` | Nieuw | 0,45 | 1 | 0,45 | Raming |
| 9 | Ontkoppelcondensator VM | 22 µF, 16 V, keramisch | C2 | `C1206` | Nieuw | 0,55 | 1 | 0,55 | Raming |
| 10 | Laadpompcondensator VCP | 10 nF, 25 V, keramisch | C3 | `C0805` | Nieuw | 0,08 | 1 | 0,08 | Raming |
| 11 | Ontkoppelcondensator VINT | 2,2 µF, 10 V, keramisch | C4 | `C0805` | Nieuw | 0,12 | 1 | 0,12 | Raming |
| 12 | Glaszekering | T2 A, traag, 5 × 20 mm. Pak van 10 voor € 3,50 | F1 | `FUSE-5X20` | Nieuw | 0,35 | 1 | 0,35 | [Gotron][fuse] |
| 13 | Zekeringhouder | Printhouder voor F1, 5 × 20 mm | — | — | Nieuw | 0,40 | 1 | 0,40 | [Gotron][holder] |
| 14 | Schroefklem, 2-polig | Accu, beide motoren en externe schakelaar, steek 5,08 mm | J1, J6, J7, SW1 | `TERM-2-P5.08` | Nieuw | 0,65 | 4 | 2,60 | Raming |
| 15 | Schroefklem, 3-polig | Aansluiting 6 V-regelaar, steek 5,08 mm | J2 | `TERM-3-P5.08` | Nieuw | 0,85 | 1 | 0,85 | Raming |
| 16 | Nano-headers | Vrouwelijk, 1 × 15, steek 2,54 mm | J3, J4 | `HDR-F-1X15-2.54` | Nieuw | 0,31 | 2 | 0,62 | Plan B |
| 17 | Sensorheader | Mannelijk, 1 × 10, steek 2,54 mm | J5 | `HDR-1X10-2.54` | Nieuw | 0,25 | 1 | 0,25 | Raming |
| 18 | Microcontroller | Arduino Nano ESP32 ABX00083, op J3/J4 | — | — | Recup | 21,00 | 1 | 21,00 | Plan B |
| 19 | Sensorarray | Pololu QTR-8A, 8 analoge uitgangen, op J5 | — | — | Recup | 14,24 | 1 | 14,24 | Plan B |
| 20 | Motoren | Aslong JGA12-N20-30, 6 V, 500 rpm, op J6/J7 | — | — | Recup | 4,50 | 2 | 9,00 | Plan B |
| 21 | Buck-boostregelaar | Pololu S18V20F6, vaste uitgang 6 V, op J2 | — | — | Nieuw | 41,45 | 1 | 41,45 | [Opencircuit][reg] |
| 22 | Accupack | Beveiligd 2S LiPo-pack, 7,4 V nominaal, op J1. Vervangprijs geraamd | — | — | Recup | 25,00 | 1 | 25,00 | Raming |
| 23 | Externe acculader | SUPULSE B3 V2, balanslader voor 2S LiPo. Controleer de balansstekker en toegestane laadstroom van het gekozen pack | — | — | Recup | 16,99 | 1 | 16,99 | [UpgradeRC][charger] |
| 24 | Hoofdschakelaar | SPST-wipschakelaar voor paneelmontage, bekabeld naar SW1 | — | — | Nieuw | 0,45 | 1 | 0,45 | Plan B |
| 25 | Bekabeling | Eén set aansluitdraden zoals in Plan B | — | — | Nieuw | 0,62 | 1 | 0,62 | Plan B |
| 26 | Chassisprint | Eigen vierlaags PCB, 94 × 107 mm. Begroot aandeel van één print | — | — | Nieuw | 12,00 | 1 | 12,00 | Raming |
| 27 | Motorhouders | Vier geprinte N20-klemhelften voor twee houders, materiaalkost per helft | — | — | Nieuw | 0,15 | 4 | 0,60 | Raming |
| 28 | Bevestigingsset motorhouders | 4 schroeven M2,5 × 22 mm, 4 moeren en 8 sluitringen | — | — | Nieuw | 1,80 | 1 | 1,80 | Raming |
| 29 | Bevestigingsset sensorarray | Afstandhouders en schroeven voor de QTR-8A | — | — | Nieuw | 1,00 | 1 | 1,00 | Raming |
| 30 | Aandrijfwielen | Eén paar SLT20-wielen, 33 × 20 mm | — | — | Recup | 12,10 | 1 | 12,10 | Plan B |
| 31 | Zwenkwiel | Zwenkwiel van Plan B | — | — | Recup | 2,83 | 1 | 2,83 | Plan B |
| 32 | Overige kabelstekkers | Stekkers en contacten voor de kabelboom van Plan A | — | — | Nieuw | 2,88 | 1 set | 2,88 | Raming |
| | **Totale geraamde nabouwprijs** | | | | | | | **173,13** | |

**Extra uitgave bij hergebruik: € 71,97.** De onderdelen met de status recup vertegenwoordigen samen € 101,16. Voor de aandrijfwielen en het zwenkwiel is hergebruik aangenomen.

**Accu en lader.** De recupstatus veronderstelt dat je het beveiligde 2S-pack en een passende 2S-lader al hebt. Plan B vermeldt twee losse 3,7 V-cellen van € 8,50 per stuk en een TP4056-lader van € 2,00. Die lader is voor één cel en mag je niet op een 2S-pack aansluiten. Voor nabouw van schema A2 gelden daarom de bedragen op regel 22 en 23. [Specificaties TP4056](https://www.tinytronics.nl/nl/power/bms-en-laders/li-ion-en-li-po/met-protectiecircuit/tp4056-micro-usb-li-ion-lader-1a-met-li-ion-protection-circuit)

[reg]: https://opencircuit.be/product/6v-step-up-step-down-voltage-regulator
[fuse]: https://www.gotron.be/zekering-5x20mm-traag-2a-230v-10st.html
[holder]: https://www.gotron.be/zekeringhouder-voor-printmontage-5x20mm.html
[charger]: https://upgraderc.be/products/volantex-supulse-b3-v2-2-3s-lipo-charger-10w
