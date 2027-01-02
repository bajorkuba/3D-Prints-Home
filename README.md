# 3D Prints: Home

Projekty do druku na Bambu X2D (dysza 0,6 mm, główna głowica; małe części organizera i tabliczka listwy dyszą 0,4 mm). Stan z 2.01.2027.

**Żaden projekt nie jest jeszcze gotowy do druku.** Powody są w tabeli. Nic nie było jeszcze wydrukowane ani sprawdzone w praktyce, a wyniki wytrzymałości to szacunki dla PETG. Przed użyciem niech projekt obejrzy ktoś z odpowiednimi kwalifikacjami.

| Folder | Co to jest | Co blokuje druk |
|---|---|---|
| [szafka-enhet](szafka-enhet) | Uchwyt na szczoteczkę Oral-B iO3, płyty gridfinity, ograniczniki, dolne uchwyty drzwi | Pomiary szafki, drzwi i rączki szczoteczki |
| [dyspenser-tabletek](dyspenser-tabletek) | Dyspenser na 26 tabletek do zmywarki | Pomiar tabletki |
| [kosz-pod-biurko](kosz-pod-biurko) | Wysuwany kosz 2,8 l na stalowych prowadnicach | Pomiary miejsca pod blatem i kupionych prowadnic |
| [listwa-digitus](listwa-digitus) | Wysuwana listwa Digitus 10" 4x Schuko w stalowej ramie | Zakup i pomiary listwy, miejsce pod blatem, długość przewodu; potem odbiór przez elektryka |
| [Wyciag Lutowanie USB C](Wyciag%20Lutowanie%20USB%20C) | Odciąg oparów lutowniczych na USB-C z filtrem HEPA i węglem | Pomiary wkładu HEPA, włącznika i płytki USB-C |
| [Desk Organizer](Desk%20Organizer) | Organizer pod monitor: dock, ładowarka, panel dotykowy i 3 szuflady | Próba zatrzasku szuflad, pomiary rynien i panelu Guition |

Trzy projekty na biurko (Desk Organizer, kosz, listwa) mają wspólny wzór „Kratka”. Kosz jest na razie w trzech innych kolorach PETG (różowy, żółty, ciemnoniebieski). Kolory organizera i listwy są jeszcze do wyboru, a ich pliki mają na razie kolory SUNLU High Speed Matte PETG. Te dwa projekty razem, bez strat i prób:

| Kolor | Ok. |
|---|---|
| Mint Green | 193 g |
| Lavender Purple | 743 g |
| Klein Blue | 474 g |
| Sunny Orange | 503 g |
| Red | 139 g |
| Sky Blue | 131 g |
| Yellow | 40 g |
| Zwykły PETG, dowolny kolor (małe części) | 85 g |

## Co jest w folderach

- `druk/*.3mf`: pliki do slicera z ustawieniami ścianek i wypełnienia (PETG)
- `druk/*.stl`: te same płyty bez ustawień
- `*.step`: model do innych programów CAD
- `projekt/`: źródła modelu z 3D Builds w Claude, razem z krokami montażu (`build_it.tab.txt`)
- `podglad.png`: podgląd modelu
