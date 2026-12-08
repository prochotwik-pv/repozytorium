https://github.com/prochotwik-pv/repozytorium  
https://github.com/prochotwik-pv/repozytorium/blob/main/lab1/sesje/02_sesja.jsonl
Antigravity · Gemini 4 Argon · Medium (sesja 1) oraz Antigravity · Gemini 4 Neon · High (sesja 2)<br>  


1. Jaki wynik zlecono, jakie zmiany były dozwolone i o jakie informacje do odbioru poproszono agenta?<br>   
Zlecono wygenerowanie pliku - raportu z pliku wejściowego data/exercise.csv do results/exercise-summary.json
Zastosowano ścisłe granice tzn. całkowity zakaz zmiany danych, kodu i testów, a także wymóg zatwierdzania i wyjaśniania swoich decyzji  
przed wykonaniem jakiejś komendy. POproszono agenta, by do odbioru zaprezentował lokalizacje i zawartość raportu,  
wywoływanego polecenia i rzeczywisty wynik wykonania procesu i rezultat przygotowanego testu

2. Jak powstał raport? Wskaż wejście, polecenie, narzędzie, środowisko wykonania i wynik procesu. Dodaj  link do końcowego raportu i wyjaśnij jego liczebności.<br>  
Wejście - plik data/exercise.csv komenda py -3 describe_data.py --data data/exercise.csv --out results/exercise-summary.json  
Program: describe_data.py
Narzędzie - narzędzie uruchamiającego proces powłoki z ominięciem piaskownicy (BypassSandbox: true);   
Środowisko - skrypt przetworzony na lokalnym systemie Windows przez zainstalowany interpreter Python 3.15.1  
Wynik  - pomyślne wykonannie skryptu (kod wyjścia 0) wypisanie krótkiego komunikatu w konsoli i wygenerowanie raportu końcowego  
Wygenerowany plik - exercise-summary.json jest wersją końcową pliku tzn. jest tam 8 wiadomości (4 ham i 4 spam). We wcześniejszym etapie 
było 5 ham i 3 spam, ale zmieniono etykietę jednej wiadomości. 
Raport - https://github.com/prochotwik-pv/repozytorium/blob/main/lab1/project/results/exercise-summary.json   
Raport powstał przez odczytanie danych CSV i zliczenie wiadomości według przypisanych im etykiet.  
Wyjaśnienie liczebności - 8 (total) parser potraktował każdy wieloliniowy e-mail jako pojedynczy rekord, nie gubiąc znaków na nowych liniach;  
 5(ham) i 3 (spam) < -- gotowe wartości z kolumny label dla każdego z 8 rekordów tzn maila, nie analizując ich treści
3. Który fragment dokumentacji lub kodu wyjaśniłeś? Podaj plik i miejsce, własne wyjaśnienie oraz mały
 przypadek: przewidywanie, sposób sprawdzenia i wniosek.<br>  
 Wybrałam plik describe_data.py (14-38), gdzie wczytywano csv i zliczano etykiety.  
 Parser csv.DictReader odczytuje plik, grupując wieloliniowe wiadomości w cudzysłowach w pojedyncze rekordy. Następnie pętla sumuje wyłącznie wartości  
 pobrane z kolumny label, całkowicie ignorując treść maila.  
 Przykład zmienionego przypadku - plik z 4 wiadomościami spam celowo w polu text wiadomości zostało oznaczone jako ham. Etykiety w kolumnie label 2 x ham, 2 x spam
 Przewidywanie - Przykład z 4 wiadomościami - program wskaże łącznie 4 wiadomości (2 spam ( msg-01,msg-03) ; 2 ham (msg-02,msg-04))   
 Sposób sprawdzenia - Sprawdzenie z agentem w chacie na podstawie analizy kodu 
 Wniosek - Przewidywanie się potwierdziło.
 
4. Jak uruchomiono gotowy test, jaki był wynik i czego dotyczyło sprawdzenie?<br>  
By uruchomić test użyto komendy   
py -3 -m unittest discover -s tests -v  
Wynik - weryfikacja czy program główny wykonał się z powodzeniem --> Tak (wynik OK kod wyjścia 0)  
Sprawdzenie dotyczyło tego czy program główny może zapisać wynik z dala od katalogu produkcyjnego  by nie zniszczyć końcowego pliku JSON zapisał oraz  
czy są odczytywane sztucznie wpisane wartości dla ukrytego pliku -> plik danych testowych tests/fixtures/messages.csv. ( 3 wiadomości (2 ham, 1 spam) 

5. Jaką etykietę zmieniono w etapie 2? Jakiej zmiany liczebności oczekiwałeś, jakie operacje wybrałeś i dlaczego? Porównaj wynik przed zmianą i po nowym wykonaniu.<br>  
W etapie 2 zmieniono etykietę ham o identyfikatorze wiadomości exercise-006 na etykietę spam.  
Przewidywanie - ham 5-->4; spam 3-->4; razem 8 --> 8 (bez zmian)
Wybrane operacje - zmienienie etykiety wiadomości z ham na spam w pliku data/exercise.csv 
				   nie zmieniamy exercise-summary.json on powstaje w wyniku obliczeń programu, a nie jest źródłem danych wejściowych
				   ponowne uruchomienie programu poleceniem py -3 describe_data.py --data data/exercise.csv --out results/exercise-summary.json
				   - wygenerowało to i nadpisało raport  
				   raport nie aktualizuje się automatycznie, gdy dane ulegają zmianie, dlatego należało go ponownie uruchomić 
                   odczytanie wygenerowanego pliku results/exercise-summary.json  
				   należało potwierdzić, że zapisny na dysku plik raportu rzeczywiście został zaktualizowany
Porównanie wyników - liczba wiadomości ham spadła 5--> 4  
					liczba wiadomości spam wzrosła 3-->4
					łączna liczba wiadomości taka sama (8)
					skrót input_sha256 zmienił się, ponieważ zmieniła się zawartość bajtowa pliku data/exercise.csv	
					pola input_file oraz runtime pozostały bez zmian  
Wniosek - wynik zgodny z przewidywaniem, liczebność ham i spam zmieniła się o 1 ponieważ jeden z 8 rekordów został przepisany z kategorii ham do kategorii spam,  
 ale sama liczba rekordów w pliku csv nie uległa zmianie. Zmiana sumy kontrolnej input_sha256 dodatkowo potwierdza, że nowy raport został wygenerowany na podstawie  
 zmodyfikowanego pliku wejściowego.