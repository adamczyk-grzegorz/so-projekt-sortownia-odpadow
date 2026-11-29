Temat 7 - Sortownia odpadów

Autor: Grzegorz Adamczyk

Nr albumu: 158115

Repozytorium GitHub: https://github.com/adamczyk-grzegorz/so-projekt-sortownia-odpadow

Opis zadania:
Sortownia odpadów pracuje w godzinach od Tp do Tk. Dla sortowni pracuje S śmieciarek o ładowności M i pojemności P, które zbierają odpady o typach od A do F. Kierowcy prowadzą JDG, posiadają określoną (losową) ilość pieniędzy i rozliczają się z sortownią 2 razy dziennie – w środku i na końcu dnia (zawsze wtedy, gdy śmieciarka wjedzie na teren sortowni i kierowca pójdzie do kasy) – kasa wypłaca każdemu kierowcy określoną kwotę wg cennika (kwota ta może być ujemna i oznacza dług kierowcy względem sortowni). Ewentualny dług powinien być zapłacony przez kierowcę z posiadanych pieniędzy natychmiast po otrzymaniu rozliczenia. Jeżeli kierowca nie spłaci długu sortownia rozwiązuje z nim umowę (śmieciarka kończy pracę).

Śmieciarki pojawiają się przed bramą wjazdową w losowych momentach czasu, zapełnione losową liczbą odpadów. Na teren hali wyładowczej w danym momencie może wjechać maksymalnie 3 śmieciarki, przy czym rozładunek wykonuje pierwsza, pozostałe czekają w kolejce. Po rozładowaniu, śmieciarka wyjeżdża po kolejny ładunek i wraca po losowo określonym czasie Ti - czas inny dla każdej śmieciarki.

Możliwy jest odbiór 7 różnych typów odpadów oznaczonych literami z zakresu od A do F (odpady A-E o objętości od 1 do 5 jednostek, masie od 5 do 1 jednostki i cenie od 1,00 zł do 3,00 zł oraz odpady niebezpieczne F1: objętość 6, masa 1, cena -1,50 zł i F2: objętość 1, masa 6, cena -2,50 zł).

Śmieciarki zrzucają odpady w hali wyładunkowej bezpośrednio na taśmę. Taśma może przetransportować w danej chwili maksymalnie K jednostek objętości oraz ma ograniczony udźwig maksymalnie do M jednostek masy (K*6,00 jednostek > M). Na końcu taśmy pracuje trzech pracowników oznaczonych przez P1, P2 i P3, którzy przeprowadzają segregację odpadów i przekazują informacje do kasy, który kierowca dostarczył dany surowiec.

W hali znajduje się również pracownik P4, który jest odpowiedzialny za wywóz odpadów niebezpiecznych. Pracownicy P1, P2 i P3 odkładają niebezpieczne odpady na drugą taśmę, na końcu której stoi ciężarówka o ładowności W jednostek oraz dopuszczalnej objętości ładunku V jednostek, którą należy zawsze załadować do pełna. Po załadowaniu pracownik P4 wywozi odpady niebezpieczne i wraca po losowym czasie Tp z powrotem na halę - w tym czasie nie można odbierać odpadów niebezpiecznych z taśmy 2.

Na polecenie dyspozytora (sygnał 1) śmieciarka, która w danym momencie stoi przy taśmie rozładunkowej może odjechać z hali nie kończąc rozładunku.
Po otrzymaniu od dyspozytora polecenia (sygnał 2) pracownik P4 odjeżdża ciężarówką z niebezpiecznymi odpadami nawet jeżeli jest niepełna.
Po otrzymaniu od dyspozytora polecenia (sygnał 3) wszyscy kierowcy kończą pracę. Pracownicy kończą pracę po posortowaniu wszystkich odpadów.

Programy do napisania: dyspozytor, pracownicy, kasa i śmieciarki/kierowcy. Raport z przebiegu symulacji (logi) zapisać w pliku (plikach) tekstowym.

Planowane testy:
1. Przeciążenie taśmy głównej - sprawdzenie, czy po zrzuceniu ciężkich odpadów (np. F2) i osiągnięciu limitu masy M śmieciarka czeka ze zrzutem kolejnych odpadów, mimo że na taśmie jest jeszcze wolna objętość K.
2. Brak pieniędzy kierowcy na spłatę długu - wysłanie śmieciarki z małą ilością gotówki i dużą liczbą odpadów niebezpiecznych (F1, F2) oraz sprawdzenie, czy przy rozliczeniu w połowie dnia kasa wyliczy dług i zakończy pracę tego kierowcy.
3. Wcześniejszy odjazd ciężarówki P4 (sygnał 2) - częściowe załadowanie ciężarówki przy drugiej taśmie i wysłanie sygnału 2 od dyspozytora, żeby sprawdzić czy P4 odjedzie z niepełnym ładunkiem i zablokuje odbiór z drugiej taśmy na czas Tp.
4. Przerwanie rozładunku i koniec zmiany (sygnał 1 i sygnał 3) - wysłanie sygnału 1 podczas rozładunku śmieciarki, a potem sygnału 3 i sprawdzenie, czy kierowcy kończą pracę, a pracownicy P1-P4 dokańczają sortowanie tego co zostało na taśmach przed zamknięciem programu.