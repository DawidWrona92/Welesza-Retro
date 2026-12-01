# Ostatnie Miasto — atlas szczegółowy v0.8
**01.12.2026 • WiP do review autora.** Bazowe mapy [XY v0.6](../ostatnie-miasto-mapa.svg) i [wysokości v0.7](../ostatnie-miasto-poziomy.svg) pozostają bez zmian. Ten pakiet nadpisuje szczegóły lokalne (w tym 13 symboli domów na wodzie), nie granice dzielnic. Wszystkie rysunki proceduralne.

[Atlas SVG](atlas-v08.svg) · [rejestr budynków CSV](budynki-v08.csv) · [dane przestrzenne JSON](plan-v08.json).

## 1. Uliczki, zaułki i przejścia pod budynkami
Podstawą pozostaje 86 osi logicznych v0.7. Nowe łączniki 1,5 m łączą istniejące odcinki tej samej warstwy i dzielnicy, bez przecinania znanych obrysów i fizycznych murów w rzucie. Nie tworzą nowych bram. Przedbramie: dojścia od karawan; Stare Obozowisko: nieregularne przejścia wokół chramu i studni; Targowa: podcienia i krótkie uliczki do kramów; Dolne Miasto: warsztaty, podwórka i łączniki; Górne Miasto: kontrolowane wnętrze M03; Nadbrzeże: przeładunek i schody; Próg Wschodu: nie blokować dostaw i drogi wschodniej; ruiny wyłącznie za GU. Ślepe dojścia do wejść mają szerokość roboczą 1,1 m, nie są przejściem przez prywatny dom. W obszarach zatłoczonych gracz powinien mieć lokalne poszerzenia do mijania, nie wielkie place.

| ID | Dzielnica/warstwa | Typ | Szerokość | Połączenie |
| --- | --- | --- | --- | --- |
| UL-001 | Stare Obozowisko/L2 | łącznik uliczny | 1.5 m | T13 ↔ T14 |
| UL-002 | Stare Obozowisko/L2 | łącznik uliczny | 1.5 m | T02 ↔ T13 |
| UL-003 | Stare Obozowisko/L2 | łącznik uliczny | 1.5 m | T02 ↔ T13 |
| UL-004 | Stare Obozowisko/L2 | łącznik uliczny | 1.5 m | T13 ↔ T14 |
| UL-005 | Targowa/L2 | łącznik uliczny | 1.5 m | T03 ↔ T04 |
| UL-006 | Targowa/L2 | łącznik uliczny | 1.5 m | T04 ↔ T05 |
| UL-007 | Targowa/L2 | łącznik uliczny | 1.5 m | T03 ↔ T15 |
| UL-008 | Targowa/L2 | łącznik uliczny | 1.5 m | T14 ↔ T15 |
| UL-009 | Targowa/L2 | łącznik uliczny | 1.5 m | T04 ↔ T15 |
| UL-010 | Dolne Miasto/L2 | łącznik uliczny | 1.5 m | T06 ↔ T16 |
| UL-011 | Dolne Miasto/L2 | łącznik uliczny | 1.5 m | T09 ↔ T17 |
| UL-012 | Dolne Miasto/L2 | łącznik uliczny | 1.5 m | T08 ↔ T21 |
| UL-013 | Dolne Miasto/L2 | łącznik uliczny | 1.5 m | T09 ↔ T21 |
| UL-014 | Dolne Miasto/L2 | łącznik uliczny | 1.5 m | T07 ↔ T08 |
| UL-015 | Górne Miasto/L3 | łącznik uliczny | 1.5 m | G04 ↔ G06 |
| UL-016 | Górne Miasto/L3 | łącznik uliczny | 1.5 m | G05 ↔ G08 |
| UL-017 | Górne Miasto/L3 | łącznik uliczny | 1.5 m | G07 ↔ G09 |
| UL-018 | Górne Miasto/L3 | łącznik uliczny | 1.5 m | G02 ↔ G11 |
| UL-019 | Górne Miasto/L3 | łącznik uliczny | 1.5 m | G07 ↔ G12 |
| UL-020 | Nadbrzeże/L1 | łącznik uliczny | 1.5 m | N05 ↔ N06 |
| UL-021 | Nadbrzeże/L1 | łącznik uliczny | 1.5 m | N04 ↔ N05 |
| UL-022 | Nadbrzeże/L1 | łącznik uliczny | 1.5 m | N01 ↔ N07 |
| UL-023 | Nadbrzeże/L1 | łącznik uliczny | 1.5 m | N06 ↔ N08 |
| UL-024 | Nadbrzeże/L1 | łącznik uliczny | 1.5 m | N04 ↔ N09 |
| UL-025 | Próg Wschodu/L2 | łącznik uliczny | 1.5 m | T12 ↔ T20 |
| UL-026 | Próg Wschodu/L2 | łącznik uliczny | 1.5 m | T10 ↔ T19 |
| UL-027 | Próg Wschodu/L2 | łącznik uliczny | 1.5 m | T11 ↔ T20 |
| UL-028 | Próg Wschodu/L2 | łącznik uliczny | 1.5 m | T11 ↔ T19 |
| UL-029 | Próg Wschodu/L2 | łącznik uliczny | 1.5 m | T12 ↔ T20 |
| UL-030 | Upadła Dzielnica/L2 | łącznik uliczny | 1.5 m | U03 ↔ U04 |
| UL-031 | Upadła Dzielnica/L2 | łącznik uliczny | 1.5 m | U04 ↔ U05 |
| UL-032 | Upadła Dzielnica/L2 | łącznik uliczny | 1.5 m | U03 ↔ U08 |
| UL-033 | Upadła Dzielnica/L2 | łącznik uliczny | 1.5 m | U02 ↔ U06 |
| UL-034 | Upadła Dzielnica/L2 | łącznik uliczny | 1.5 m | U02 ↔ U03 |


| Przejście | Budynek | Poziom | Światło | Dostęp |
| --- | --- | --- | --- | --- |
| POD-01 | D04-B055 | L2 | 1.8 × 2.7 m | publiczny |
| POD-02 | D04-B056 | L2 | 1.8 × 2.7 m | publiczny |
| POD-03 | D05-B026 | L3 | 1.8 × 2.7 m | elita |
| POD-04 | D05-B027 | L3 | 1.8 × 2.7 m | elita |
| POD-05 | D06-B033 | L1 | 1.8 × 2.7 m | publiczny |
| POD-06 | D06-B035 | L1 | 1.8 × 2.7 m | publiczny |

Przejścia POD wymagają wydzielenia prześwitu w parterze, podpór po bokach i ciągłej drogi ponad nimi. Nie wycinać całego domu ani nie traktować rzutu dachu jako kolizji parteru. Główna ulica 3–5 m; przy wejściach do cmentarzy nie prowadzić ruchu tranzytowego. 404 dojść ma zaproponowaną oś, 9 pozostało jawnie do rozrysowania, 12 ruin nie przewidziano do wejścia; obejmuje to miejsca, gdzie nie ma bezpiecznego bezpośredniego dojścia w schemacie, a nie obietnicę braku dostępu. Rozwiązanie lokalne może wymagać schodów, wspólnego dziedzińca, wejścia na innym piętrze lub przeprojektowania pierzei.

## 2. Galerie, mosty i połączenia pięter
Wszystkie V01–V13 zachowane. Nowe GAL łączą prywatne lub wspólnotowe budynki, nie omijają murów ani kontroli. Każdy koniec posiada osobne oznaczenie schodów SA/SB. Wysokość pokładu wspólna, wejścia dostosować do różnicy Z parterów. Przy projektowaniu geometrii: szerokość 1,4 m, balustrady, nadproża, zastrzały, nośne końce; prześwit nad ulicą roboczo min. 3,0 m dla pieszych i więcej dla wozów; jeżeli niewykonalne, podnieść galerię lub zmienić jej przebieg. Nie uznawać przecinających się osi XY za połączenie. Wciągarka D3 tylko dla ładunków.

| ID | Budynek A | Budynek B | Z pokładu | Rozpiętość XY | Przecina oś ulicy |
| --- | --- | --- | --- | --- | --- |
| GAL-01 | D02-B045 | D02-B046 | 24.23 m | 2.24 m | nie |
| GAL-02 | D02-B039 | D02-B044 | 24.73 m | 5.2 m | nie |
| GAL-03 | D03-B033 | D03-B042 | 22.68 m | 4.37 m | nie |
| GAL-04 | D03-B051 | D03-B053 | 21.56 m | 4.65 m | nie |
| GAL-05 | D03-B003 | D03-B008 | 25.58 m | 6.46 m | nie |
| GAL-06 | D04-B023 | D04-B031 | 24.74 m | 2.13 m | nie |
| GAL-07 | D04-B026 | D04-B034 | 24.69 m | 2.23 m | nie |
| GAL-08 | D04-B010 | D04-B014 | 25.7 m | 2.25 m | nie |
| GAL-09 | D05-B033 | D05-B037 | 37.84 m | 2.15 m | nie |
| GAL-10 | D05-B008 | D05-B012 | 42.51 m | 2.82 m | nie |
| GAL-11 | D05-B032 | D05-B035 | 38.05 m | 3.07 m | nie |
| GAL-12 | D06-B036 | D06-B039 | 13.52 m | 2.25 m | nie |
| GAL-13 | D06-B005 | D06-B015 | 17.22 m | 2.33 m | nie |
| GAL-14 | D06-B004 | D06-B013 | 17.23 m | 3.53 m | nie |
| GAL-15 | D04-B051 | D04-B057 | 24.29 m | 10.32 m | T21 |
| GAL-16 | D04-B056 | D04-B059 | 23.82 m | 13.37 m | T08 |
| GAL-17 | D05-B031 | D05-B038 | 38.7 m | 10.64 m | G02 |
| GAL-18 | D05-B020 | D05-B027 | 40.9 m | 12.44 m | G11, UL-018 |
| GAL-19 | D06-B033 | D06-B034 | 14.41 m | 5 m | N07 |
| GAL-20 | D06-B032 | D06-B043 | 14.53 m | 6.89 m | N05 |

**Mosty nad czynnymi ulicami:** 6 dodatkowych mostów przecina osie ulic w XY. Wysokości pokładów są propozycją, a rzeczywisty prześwit pozostaje do weryfikacji po modelowaniu powierzchni ulicy.

## 3. Osada na palach
30 numerowanych budynków w miejsce schematycznych symboli v0.6; dostęp od istniejących pomostów, GR/GR2/GR3, przejścia V01–V03. Główny ciąg szer. ok. 2,4 m, odnogi 1,8 m, prywatne dojścia 1,2–1,7 m. Na rysunku narożne pale są symboliczne, nie obliczeniem konstrukcji. Domy parterowe, podłoga +3–4 m; wymienialne pale i poprzeczne stężenia; podwyższony magazyn i ścieżka powrotu do L1. Miejsca cumowania na zewnętrznych bokach, nie w wąskich prześwitach; nurt pozostaje otwarty. Zakaz nowych pól lub rozbudowy do puszczy. Ryby świeże, sieci, suszenie, wędzenie i naprawy. Wysoka woda: zamknięcie najniższych odcinków, ewakuacja trzema dojściami, bez gwarancji historycznej wydajności lub bezpieczeństwa. Stali mieszkańcy osady nadal roboczo ok. 120, część warsztatów nie ma lokatorów; do sprawdzenia po rozpisaniu gospodarstw.

## 4. Upadła Dzielnica
Wschodni klin 2,58 ha; 72 obrysów z indywidualnym numerem i stanem. Podział orientacyjny: RU-A warsztaty przy granicy, RU-B spalony plac wypraw H1, RU-C dawny kwartał kupiecki, RU-D zniszczone domostwa i magazyny. Wejście GU kontrolowane, GD nieczynna; żadnego nowego przejścia publicznego. Dawny trakt czytelny, ale z gruzem; nie deklarujemy pełnej drożności. H2 dom przewodników, H3 osmalony chram, H4 skład, H5 studnia, H6 zasypane zejście pozostają. Ślady codzienności zachować także w niespalonych obiektach. Nie ustalać sprawcy, prawdziwej natury mgły, przyczyny pożaru ani miejsca przebudzenia. Zasypane zejście nie jest wejściem do obowiązkowego lochu. Rytm: granica żywego miasta → znane formy domów → urwane ulice → zachowane wnętrza i porastające ruiny. Zadania opcjonalne: pamiątka, poszukiwanie szabrownika, zabezpieczenie wspólnej podpory; bez rozstrzygania katastrofy. Puszcza wygrała bitwę, miasto trwa obok rany.

## 5. Dwa cmentarze
Oba wewnątrz czynnej części, własne mury M05/M06, bramy GC/GE. Wspólny 2959 m²: kostnica I1, oś od GC, poprzeczny ciąg, ciasne groby i przewidziane nisze. Rodowy 838 m²: oś od GE, chram J1, grobowce rodzinne J2. Narysowano odpowiednio 264 i 14 roboczych miejsc (nie pełne liczby pochówków). Przy ilustracyjnym założeniu 2700 mieszkańców i 20–35 zgonów/1000/rok wychodzi 54–95 zgonów rocznie, bez rozdziału klas. Jednorazowe pochówki nie zapewnią pojemności przez 150–200 lat; trzeba przewidzieć wtórne pochówki, nisze/kostnicę albo inny autorski obrządek. Nie ustanawiamy go bez decyzji. Odpływ i źródła wody osobno do zbadania. Mur cmentarny ma charakter obronny/rytualny „na wszelki wypadek”; nie potwierdzamy jego skuteczności ani wstawania umarłych. Bramy można zamykać po zmroku (WiP). Cmentarze nie są skrótami, mają osobną drogę powrotną przez tę samą bramę.

## 6. Numeracja i funkcje
Każdy pozostawiony obrys zespołu zabudowy ma stabilny ID D01–D10-Bnnn lub P-Bnnn. Nie zmieniać numeru w kolejnych iteracjach; nowe obiekty dostają kolejny wolny numer, usunięte pozostają w archiwum jako wycofane. Alias A1–J2 zachowany, obiekty niebędące budynkami mają SITE-alias. Zespoły nie oznaczają zatwierdzonej liczby pojedynczych mieszkań; funkcje robocze, przydzielone według dzielnicy, kondygnacje szacunkowe. CSV podaje XY, Z wejścia, rozmiar i obrót, funkcję, stan, dostęp, wejście i pochodzenie. JSON dodatkowo ma wielokąty, ścieżki, mosty i przyczyny pominięcia obrysów. Rejestr jest kompletny dla tego pakietu, nie dla ostatecznej geometrii produkcyjnej.

| Dzielnica | Budynki/zespoły |
| --- | --- |
| Przedbramie | 28 |
| Stare Obozowisko | 49 |
| Targowa | 55 |
| Dolne Miasto | 63 |
| Górne Miasto | 58 |
| Nadbrzeże | 77 |
| Próg Wschodu | 21 |
| Upadła Dzielnica | 72 |
| Cmentarz wspólny | 1 |
| Cmentarz rodowy | 1 |


**Bilans:** 425 numerowanych obiektów budynkowych, 12 miejsc niebudynkowych, 33 zachowane aliasy. 14 obrysów źródłowych pominięto (w tym zastąpione symbole osady i konflikty), wykaz w JSON. Nie zmieniono 2700 mieszkańców ani powierzchni dzielnic. Liczba lokali mieszkalnych, ludności na budynek i pojemność magazynów do osobnego bilansu.

## Walidacja i ograniczenia
- Drugi przebieg dojść: 162 nowych osi, w tym 2 wewnątrz cmentarzy. Kontrola odcinków siatki 1,5 m z buforem dla ruchu pieszego, odcinki zaokrąglone do 1 cm; wykryte kolizje w nowym modelu 2D (bez dwóch specjalnych dojść cmentarnych): 0. Docelowo sprawdzić także kolizje z grobami, lokalne spadki i dostęp do starych ulic. 
- Unikalność ID: OK. Test nakładania obrysów na tej samej warstwie: 0 par; obejmuje też obiekty landmarkowe, które zachowano z poprzedniego planu. Nowe uliczki: 0 kolizji w sprawdzonym modelu 2D; pomosty vs nowe domy: 0. Test nie zastępuje walidacji starych osi, wysokości, podpór ani nawigacji. W szczególności nie twierdzimy, że wszystkie dotychczasowe ulice i wejścia są przechodnie.
- Rysunki są roboczymi schematami w lokalnych metrach. Nie przeprowadzono kontroli wizualnej renderu, budowy w silniku ani testu NPC. Przekroje i wysokości v0.7 pozostają orientacyjne. Schody i prześwity mostów wymagają profili konstrukcyjnych. Nie zmieniać Biblii ani zatwierdzonej koncepcji miasta.

### Jawne otwarte dojścia (P1 przed greyboxem)

| ID budynku | Poziom | XY | Funkcja |
|---|---|---|---|
| D02-B001 | L2 | (239.8, 114.8) | dom starszego rodu |
| D03-B049 | L2 | (170.8, 257) | kram z zapleczem |
| D04-B002 | L2 | (520.7, 165.3) | dom garbarza (bez stałego odpływu do ulicy) |
| D04-B063 | L2 | (391.4, 261.5) | wspólna kuchnia |
| D05-B009 | L3 | (277.4, 107.8) | mieszkanie służby |
| D05-B010 | L3 | (288.4, 108.4) | dom kupca |
| D05-B014 | L3 | (262.6, 110.9) | dom rodowy |
| D05-B022 | L3 | (268.1, 123.1) | dom zarządcy |
| D05-B023 | L3 | (277.7, 123.1) | mieszkanie służby |

Nie dodawać fikcyjnych wejść. Przebudować lokalne pierzeje albo zaprojektować wejścia na innym piętrze, zachowując istniejące ID i kontrolę dostępu. Wyżej wymienione obiekty nie są jeszcze gotowe do wdrożenia nawigacji.
