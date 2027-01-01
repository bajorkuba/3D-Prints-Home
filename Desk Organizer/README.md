# Organizer pod monitor

![Podgląd](podglad.png)

Zabudowa wnęki pod półką monitora (742,5 x 102,5 x 205 mm): dock Ugreen Revodok Max 213, ładowarka Anker Prime 200 W, panel dotykowy Guition ESP32-S3-4848S040 i trzy szuflady otwierane naciśnięciem. Front ma wzór „Fala”. Ok. 1,8 kg PETG.
[Model i kroki montażu](https://claude.ai/artifact/KhjhJBoP1TLa862tyGkRei)

**Nie drukuj jeszcze całości.** Najpierw próba zatrzasku i pomiary. Te wymiary są przyjęte albo oszacowane ze zdjęć:

| Co zmierzyć | Przyjęty wymiar | Czego dotyczy |
|---|---|---|
| Rynny kablowe: wysokość i szerokość | 30 x 40 mm | nakładki (pliki 2 i 3), moduł panelu, obudowa niskich szuflad |
| Od przodu półki do rynny | 205 mm | nakładki, głębokość niskich szuflad |
| Panel Guition: bok i grubość | 86 x 86 x 14 mm (zmieści się do 18 mm grubości) | ramka panelu (plik 3) |
| Panel Guition: strona z USB-C | ok. 11 mm miejsca po bokach, kilka mm u góry i na dole | ramka i moduł panelu |

Wymiary zmienia się w modelu, a potem trzeba pobrać nowe pliki.

## Pliki do druku

PETG, bez podpór. Ścianki, wypełnienie i wysokość warstwy są w plikach 3MF. Dyszę i filament ustaw w slicerze.

| Plik w `druk/` | Dysza | Warstwa | Kolor w modelu | Ok. |
|---|---|---|---|---|
| `0-proba-zatrzasku`: sprężyna, krzywka, ramię | **0,4** | 0,2 | pomarańczowy | 22 g |
| `1-wneki-i-modul-panelu` | 0,6 | wnęki 0,2, moduł panelu 0,3 | kremowy | 520 g |
| `2-obudowy-szuflad-i-klapka`, z prawą nakładką | 0,6 | klapka 0,2, reszta 0,3 | kremowy | 615 g |
| `3-ramka-panelu-i-lewa-nakladka` | 0,6 | ramka 0,2, nakładka 0,3 | kremowy | 50 g |
| `4-szuflada-wysoka` | 0,6 | 0,2 | szałwiowy | 190 g |
| `5-szuflada-niska`, **wydrukuj 2 razy** | 0,6 | 0,2 | szałwiowy | 130 g za sztukę |
| `6-male-czesci`: wszystkie sprężyny, zatrzaski, listwy panelu, nakładki śrub | **0,4** | 0,2 | pomarańczowy | 85 g |

- **Kolejność:** plik 0, potem obudowy (2) i jedna niska szuflada (5). Gdy zatrzask działa, reszta. Plik 6 zawiera pełny komplet, także części z próby.
- **Fronty:** matowy PETG albo PETG HF, wysuszony. Na sprężyny i zatrzaski zwykły PETG albo PETG HF.
- **Nie drukuj z PLA** wnęk docka i ładowarki, bo mięknie już przy ok. 55–60 °C.
- Płyta 1 zajmuje 246 x 240 mm. Jeśli slicer zgłosi brak miejsca, przenieś jeden moduł na osobną płytę.

## Do kupienia

Śruby M3 z łbem stożkowym (ISO 10642): 1 x 6 mm, 12 x 8 mm, 4 x 10 mm, 3 x 12 mm, 4 x 30 mm. Nakrętki M3: 17. Podkładki antypoślizgowe do 1 mm: 5.

## Czego jeszcze nie wiadomo

- **Zatrzask szuflad** jest policzony, ale nie wydrukowany. PETG z czasem traci część siły sprężyny.
- **Zaczepy klapki** nad ładowarką też wymagają próby. Wciskaj ją na środku.
- **Nagrzewania nikt nie sprawdził.** Dock i ładowarka 200 W mają szczeliny z przodu i otwarty tył. Przy pierwszym dłuższym ładowaniu sprawdź, czy PETG nie mięknie.
- **Dock:** przy szarpnięciu za wtyczkę z siłą ok. 4 kg obudowa ugina się w obliczeniach o ok. 0,4 mm, przy założonym limicie 0,3 mm.
- Panel zasilaj tylko z USB-C. Nie prowadź w organizerze przewodów 230 V poza kablem ładowarki.

Plik STEP pokazuje organizer bez półki, sprzętów i rynien, z kształtem sprężyn do druku, więc szuflady są w nim wysunięte o 2 cm.
