# Organizer pod monitor

![Podgląd](podglad.png)

Zabudowa wnęki pod półką monitora (742,5 x 102,5 x 205 mm): dock Ugreen Revodok Max 213, ładowarka Anker Prime 200 W, panel dotykowy Guition ESP32-S3-4848S040 i trzy szuflady otwierane naciśnięciem. Front ma wzór „Kratka” (kwadraty 5 x 5 mm), każdy moduł w innym kolorze. Ok. 1,7 kg PETG.
[Model i kroki montażu](https://claude.ai/artifact/KhjhJBoP1TLa862tyGkRei)

**Nie drukuj jeszcze całości.** Najpierw próba zatrzasku i pomiary. Te wymiary są przyjęte albo oszacowane ze zdjęć:

| Co zmierzyć | Przyjęty wymiar | Czego dotyczy |
|---|---|---|
| Rynny kablowe: wysokość i szerokość | 30 x 40 mm | nakładki (pliki 02 i 04), moduł panelu (03), obudowa niskich szuflad (04) |
| Od przodu półki do rynny | 205 mm | nakładki, głębokość niskich szuflad (04, 08, 09) |
| Panel Guition: bok i grubość | 86 x 86 x 14 mm (zmieści się do 18 mm grubości) | ramka panelu (plik 03) |
| Panel Guition: strona z USB-C | ok. 11 mm miejsca po bokach, kilka mm u góry i na dole | ramka i moduł panelu |

Wymiary zmienia się w modelu, a potem trzeba pobrać nowe pliki.

## Pliki do druku

PETG, bez podpór, jeden kolor na płytę. Ścianki, wypełnienie i wysokość warstwy są w plikach 3MF. Dyszę i filament ustaw w slicerze. Nazwy kolorów są z oferty SUNLU.

| Plik w `druk/` | Dysza | Warstwa | Kolor | Ok. |
|---|---|---|---|---|
| `00-proba-zatrzasku`: sprężyna, krzywka, ramię | **0,4** | 0,2 | dowolny | 22 g |
| `01-niebieski`: wnęka docka i obudowa wysokiej szuflady | 0,6 | 0,2 i 0,3 | Klein Blue | 442 g |
| `02-niebieski`: lewa nakładka na rynnę | 0,6 | 0,3 | Klein Blue | 30 g |
| `03-fioletowy`: moduł i ramka panelu | 0,6 | 0,3 i 0,2 | Lavender Purple | 147 g |
| `04-fioletowy`: obudowa niskich szuflad i prawa nakładka | 0,6 | 0,3 | Lavender Purple | 364 g |
| `05-pomaranczowy`: wnęka ładowarki | 0,6 | 0,2 | Sunny Orange | 173 g |
| `06-zolty`: klapka nad ładowarką | 0,6 | 0,2 | Yellow | 28 g |
| `07-mietowy`: wysoka szuflada | 0,6 | 0,2 | Mint Green | 193 g |
| `08-blekitny`: górna niska szuflada | 0,6 | 0,2 | Sky Blue | 131 g |
| `09-czerwony`: dolna niska szuflada | 0,6 | 0,2 | Red | 131 g |
| `10-male-czesci`: wszystkie sprężyny, zatrzaski, listwy panelu, nakładki śrub | **0,4** | 0,2 | dowolny | 85 g |

- **Kolejność:** plik 00, potem obudowa niskich szuflad (04, po pomiarze rynien) i jedna niska szuflada (08). Gdy zatrzask działa, reszta. Plik 10 zawiera pełny komplet, także części z próby.
- **Nie zależą od brakujących pomiarów:** 01, 05, 06 i 07.
- **Duże części:** matowy PETG albo PETG HF, wysuszony. Na sprężyny i zatrzaski zwykły PETG albo PETG HF, nie matowy.
- **Nie drukuj z PLA** wnęk docka i ładowarki, bo mięknie już przy ok. 55–60 °C.

## Do kupienia

Śruby M3 z łbem stożkowym (ISO 10642): 1 x 6 mm, 12 x 8 mm, 4 x 10 mm, 3 x 12 mm, 4 x 30 mm. Nakrętki M3: 17. Podkładki antypoślizgowe do 1 mm: 5.

## Czego jeszcze nie wiadomo

- **Zatrzask szuflad** jest policzony, ale nie wydrukowany. PETG z czasem traci część siły sprężyny.
- **Zaczepy klapki** nad ładowarką też wymagają próby. Wciskaj ją na środku.
- **Nagrzewania nikt nie sprawdził.** Dock i ładowarka 200 W mają szczeliny z przodu i otwarty tył. Przy pierwszym dłuższym ładowaniu sprawdź, czy PETG nie mięknie.
- **Dock:** przy szarpnięciu za wtyczkę z siłą ok. 4 kg obudowa ugina się w obliczeniach o ok. 0,4 mm, przy założonym limicie 0,3 mm.
- Panel zasilaj tylko z USB-C. Nie prowadź w organizerze przewodów 230 V poza kablem ładowarki.

Plik STEP pokazuje organizer bez półki, sprzętów i rynien, z kształtem sprężyn do druku, więc szuflady są w nim wysunięte o 2 cm.
