# 3D Prints: Home

Projekty do druku na Bambu X2D (dysza 0,6 mm, główna głowica; małe części w Desk Organizer dyszą 0,4 mm). Stan z 1.01.2027.

**Żaden projekt nie jest jeszcze gotowy do druku.** Powody są w tabeli. Nic nie było jeszcze wydrukowane ani sprawdzone w praktyce, a wyniki wytrzymałości to szacunki dla PETG. Przed użyciem niech projekt obejrzy ktoś z odpowiednimi kwalifikacjami.

| Folder | Co to jest | Co blokuje druk |
|---|---|---|
| [szafka-enhet](szafka-enhet) | Uchwyt na szczoteczkę Oral-B iO3, płyty gridfinity, ograniczniki, dolne uchwyty drzwi | Pomiary szafki, drzwi i rączki szczoteczki |
| [dyspenser-tabletek](dyspenser-tabletek) | Dyspenser na 26 tabletek do zmywarki | Pomiar tabletki |
| [kosz-pod-biurko](kosz-pod-biurko) | Wysuwany kosz 2,6 l na szynach | Zagrożenie pożarem i zbyt słabe szyny |
| [listwa-digitus](listwa-digitus) | Wysuwana listwa Digitus 10" 4x Schuko | Zagrożenia elektryczne i brak pomiarów listwy |
| [Wyciag Lutowanie USB C](Wyciag%20Lutowanie%20USB%20C) | Odciąg oparów lutowniczych na USB-C z filtrem HEPA i węglem | Pomiary wkładu HEPA, włącznika i płytki USB-C |
| [Desk Organizer](Desk%20Organizer) | Organizer pod monitor: dock, ładowarka, panel dotykowy i 3 szuflady | Próba zatrzasku szuflad, pomiary rynien i panelu Guition |

## Co jest w folderach

- `druk/*.3mf`: pliki do slicera z ustawieniami ścianek i wypełnienia (PETG)
- `druk/*.stl`: te same płyty bez ustawień
- `*.step`: model do innych programów CAD
- `projekt/`: źródła modelu z 3D Builds w Claude, razem z krokami montażu (`build_it.tab.txt`)
- `podglad.png`: podgląd modelu
