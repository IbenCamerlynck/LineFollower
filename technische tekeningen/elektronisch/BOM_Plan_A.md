# Bill of Materials (BOM)

## LineFollower — Plan A

**Project:** Lijnvolgende robot met eigen printplaat  
**Schemarevisie:** A2  
**Ontwerpsoftware:** EasyEDA Standard  
**Aantallen:** Voor één robot

De kolom **Package (EasyEDA)** gebruikt de package-namen uit het schema van revisie A2. De referenties komen overeen met de aanduidingen op het schema.

### 1. Motordriver en stroommeting

| Ref. | Component | Type / waarde | Package (EasyEDA) | Aantal |
|---|---|---|---|---:|
| U1 | Dubbele H-brug | DRV8833, PWP-uitvoering met PowerPAD | `HTSSOP-16-EP` | 1 |
| R1, R2 | Stroommeetweerstand | 0,27 Ω, 1% | `R1206` | 2 |

### 2. Statusleds en bediening

| Ref. | Component | Type / waarde | Package (EasyEDA) | Aantal |
|---|---|---|---|---:|
| D1 | Statusled | Blauw | `LED-0805` | 1 |
| D2 | Voedingsled | Groen | `LED-0805` | 1 |
| R3 | Weerstand statusled | 220 Ω | `R0805` | 1 |
| R4 | Weerstand voedingsled | 1 kΩ | `R0805` | 1 |
| SW2 | Start/stop | Momentdrukknop, normaal open | `SW-TACT` | 1 |
| SW3 | Reset | Momentdrukknop, normaal open | `SW-TACT` | 1 |

### 3. Condensatoren

| Ref. | Component | Type / waarde | Package (EasyEDA) | Aantal |
|---|---|---|---|---:|
| C1 | Buffercondensator motorvoeding | 220 µF, 16 V, gepolariseerd | `CAP-RADIAL` | 1 |
| C2 | Ontkoppeling motorvoeding (VM) | 22 µF, 16 V, keramisch | `C1206` | 1 |
| C3 | Condensator laadpomp (VCP) | 10 nF, 25 V, keramisch | `C0805` | 1 |
| C4 | Ontkoppeling interne voeding (VINT) | 2,2 µF, 10 V, keramisch | `C0805` | 1 |

### 4. Voedingsbeveiliging en connectoren

| Ref. | Component | Specificatie | Package (EasyEDA) | Aantal |
|---|---|---|---|---:|
| F1 | Zekering | Traag, T2 A, 5 × 20 mm. Voorzie een passende houder. | `FUSE-5X20` | 1 |
| J1 | Accuconnector | 2-polig, steek 5,08 mm | `TERM-2-P5.08` | 1 |
| J2 | Connector 6 V-regelaar | 3-polig, steek 5,08 mm | `TERM-3-P5.08` | 1 |
| J3, J4 | Voet voor Arduino Nano ESP32 | 2 vrouwelijke headers van elk 1 × 15 pinnen, steek 2,54 mm | `HDR-F-1X15-2.54` | 2 |
| J5 | Connector sensorarray | 1 × 10 pinnen, steek 2,54 mm | `HDR-1X10-2.54` | 1 |
| J6, J7 | Motorconnector | 2-polig, steek 5,08 mm | `TERM-2-P5.08` | 2 |
| SW1 | Printaansluiting voor externe aan/uit-schakelaar | 2-polig, steek 5,08 mm | `TERM-2-P5.08` | 1 |

### 5. Modules, motoren en voeding

| Aansluiting | Component | Type / waarde | Aantal |
|---|---|---|---:|
| J3/J4 | Microcontrollermodule | Arduino Nano ESP32 (ABX00083), hergebruikt uit plan B | 1 |
| J5 | Reflectiesensorarray | Pololu QTR-8A, 8 analoge uitgangen, hergebruikt uit plan B | 1 |
| J2 | Buck-boostregelaar | Pololu S18V20F6, 6 V motorvoeding | 1 |
| J6/J7 | DC-gearmotor | Aslong JGA12-N20-30, 6 V, 500 rpm, hergebruikt uit plan B | 2 |
| J1 | Accu | Beveiligd 2S LiPo-pack, 7,4 V nominaal | 1 |
| SW1 | Aan/uit-schakelaar | SPST, paneelmontage | 1 |
| Accu | Acculader | Externe 2S LiPo-lader passend bij het pack | 1 |
| Diverse | Kabels en stekkers | Voor accu, regelaar, sensorarray, schakelaar en motoren | 1 set |

### 6. Printplaat

| Component | Specificatie | Aantal |
|---|---|---:|
| Hoofdprint | LineFollower Plan A. Afmetingen en aantal koperlagen worden bepaald bij de PCB-layout. | 1 |

### Samenvatting van de schemareferenties

| Categorie | Aantal |
|---|---:|
| Motordriver | 1 |
| Weerstanden | 4 |
| Status- en voedingsleds | 2 |
| Drukknoppen | 2 |
| Condensatoren | 4 |
| Zekering | 1 |
| Printconnectoren en pinheaders, inclusief aansluiting SW1 | 8 |
| **Totaal** | **22** |

### Technische opmerkingen

- De QTR-8A wordt gevoed met 3,3 V. Sluit de 3.3V BYPASS-pads op de module kort en laat LEDON open. Sensor 1 zit rechts en gaat naar A0. Sensor 8 zit links en gaat naar A7.
- De Nano ESP32 leest de acht analoge sensorkanalen rechtstreeks uit. De start/stopknop zit op D2 en gebruikt de interne pull-up van de Nano.
- De DRV8833 stuurt beide 6 V-motoren aan. R1 en R2 stellen de nominale piekstroom in op ongeveer 0,74 A per brug.
- De Nano wordt via VIN gevoed door het 2S-accupack. De buck-boostregelaar voedt de motorbrug met 6 V.

**Status:** gebaseerd op het EasyEDA-schema van revisie A2. De definitieve footprints, fabrikantnummers en printplaatafmetingen worden bij de PCB-layout bevestigd.
