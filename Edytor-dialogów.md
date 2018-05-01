# Jak korzystać z edytora dialogów

## Spis treści 

* [Lista dialogów](#lista-dialogów)
* [Edytor dialogów](#edytor-dialogów)
* [Edytor dlg](#edytor-dlg)
* [Edytor logiki](#edytor-logiki)
  * [Opis głównego okna](#opis-g%C5%82%C3%B3wnego-okna)
  * [Opis okna wyboru dialogu](#opis-okna-wyboru-dialogu)
  * [Testowanie dialogu](#testowanie-dialogu)
  * [Skryptowanie](#skryptowanie)
* [Edytor postaci](#edytor-postaci)

## Lista dialogów
![](https://i.imgur.com/cV1Wrcb.png)

* Refresh list - odświeża listę
* Show in explorer - Otwiera folder z dialogami w eksploratorze plików 
* Add map - dodaje nową mapę do listy
* Miasto - nazwa mapy
* Zarzadca - nazwa dialogów dla postaci, eventu etc.
  * Open - otwiera wybrany dialog w edytorze
* New - tworzy nowe dialogi

## Edytor dialogów
![](https://i.imgur.com/8Ocw9eS.png)

* Path: ... - ścieżka do folderu aktualnego projektu
* Test dialog - pozwala przetestować dialog
* Stop dialog - zatrzymuje aktualnie odtwarzany dialog
* Show in explorer - Otwiera folder projektu w eksploratorze plików
* Save - zapisuje cały projekt
* Generate lua - generuje plik `dialog.lua`
* Characters Manager - wyświetla okno z [edytorem postaci](#edytor-postaci)
* Dlg Editor - wyświetla okno z [edytorem plików dlg](#edytor-logiki)
* Node Editor - wyświetla okno z [edytorem logiki](#edytor-logiki)

## Edytor dlg
![](https://i.imgur.com/Sp7DQRR.png)

### Pojęcia

* `Minor` - główna część dialogu
* `Minor` - część *głównej części dialogu* odpalana z rzędu w trakcie trwania danego `Majoru`

### Opis Działania

* Suwak i Przycisk `PLAY/PAUSE` - odtwarzacz audio dialogu
* `[0] Przywitanie` - ID + nazwa aktualnego **majoru**
* `[0] Start` - ID + nazwa aktualnego **minoru**
* `Add`, `Remove` - Dodają/Usuwają Major/Minor
* `Rename` - Wyświetla [okno zmiany nazwy Majoru/Minoru](#okno-zmiany-nazwy)
* Label - jest to etykieta wyświetlana przy wyborze opcji dialogowej
* `00:00 - 00:50` - jest to czas w pliku audio odpowiadające danemu *minorowi*
* Przyciski nad polami tekstowymi (`00:00`, `00:55`) - są urzywane, aby skopiować aktualny czas suwaka odtwarzacza do odpowiedniego pola tekstowego
* Przycisk `TEST` - odtwarza cały *Minor*
* Edytor Kwesti Dialogowych:
    * Przycisk po lewej stronie - kopiuje czas suwaka odtwarzacza do pola tekstowego obok
    * `00:10` - czas, od którego rozpoczyna się dana kwestia dialogowa
    * `Witaj!` - kwestia dialogowa
    * `Cedmin` - postać, która mówi daną kwestię dialogową (załadowana w [edytorze postaci](#edytor-postaci))
    * Przycisk `P` - odtwarza daną kwestię dialogową
    * `-`, `+` - odpowiednio usuwają lub dodają kolejne kwestie dialogowe

### Skróty Klawiszowe w DLG Editor

* [ `Ctrl` + `Tab` ] - otwiera kolejny `Minor`
* [ `Ctrl` + `Shift` + `Tab` ] - otwiera poprzedni `Minor`
* [ `Ctrl` + `+` ] - dodaje kolejny `Minor`
* [ `Ctrl` + `-` ] - usuwa ostatni `Minor`
* [ `Space` ] - Play/Pause (odtwarzacz audio dialogu)

### Okno Zmiany Nazwy
![](https://i.imgur.com/KhoKeZp.png)

* [ `Enter` ] - To samo co przycik `OK`
* [ `Escape` ] - To samo co przycisk `CANCEL`

## Edytor logiki

### Opis głównego okna

![](https://i.imgur.com/WgqJEZH.png)

Po utworzeniu projektu zobaczymy jedynie to. Start oraz End są to nody reprezentujące start oraz zakończenie dialogu.

Aby stworzyć nowy dialog należy kliknąć prawym przyciskiem myszy na obszar edytora a następnie wybrać `Create options`.

Pojawi się taki node:

![](https://i.imgur.com/u4a0q3X.png)

* Options 3 - nazwa opcji/noda
* Rename - pozwala zmienić nazwę
* Trigger - wywołanie opcji
* Add option - dodaje opcje

Po kliknięciu w `Add option` doda się opcja:

![](https://i.imgur.com/kp1zV0g.png)

### Opis okna wyboru dialogu

Jeżeli klikniemy w `SET` wyświetli się okno w którym będzie można wybrać dialog który ma się odtworzyć (można to również zrobić dla node `Start`):

![](https://i.imgur.com/d5jvnNs.png)

* Node: ... - nazwa noda
* Set target dialog
  * E - wyświetli okno edytora dlg
  * Pole wyboru - lista z dostępnymi dialogami
* Condition* - dodaje warunek do dialogu
* Action* - dodaje akcje do dialogu

\* - w tym miejscu można dać jedynie nazwę. Kod można edytować dopiero po wygenerowaniu kodu lua oraz otworzeniu pliku `dialog.lua`


Po wybraniu dialogu node będzie wyglądał tak:

![](https://i.imgur.com/hsEPK0p.png)

* 1 - id dialogu
* Groźba - etykieta dialogu nadawana w edytorze dlg

### Testowanie dialogu

**Należy pamiętać aby node** `Start` **miał ustawiony dialog. Inaczej nie zadziała.**

Mając przygotowany tak dialog można go przetestować

![](https://i.imgur.com/GhlttOK.png)

![](https://i.imgur.com/AJC9YWo.gif)

## Skryptowanie

Aby skryptować opcję wyboru najpierw należy w oknie z dialogiem wybrać Condition i/lub Action oraz odpowiednio nazwać (nazwa pomaga łatwiej odnaleźć odpowiedni kod):

![](https://i.imgur.com/4f433IF.png)

Następnie należy wygenerować kod klikając w przycisk `Generate lua`. Po wygenerowaniu kodu należy odtworzyć plik ze skryptem, aby to zrobić klikniemy w `Show in explorer` i znajdujemy plik `dialog.lua`

w takim kodzie:
```lua
local dialog = Dialog.load("dialogs/Miasto/Test/dialog")



-- Options 3

local options = dialog:newOptions(2)

options.add = {
	target = 1;

	--b:a(302): Uderz go
	action = function()
		
		end;
	--e:a(302)

	finishing = true;
}


dialog:startWith(2)
dialog:play()
```

Można dostrzec naszą nazwę:

```lua
--b:a(302): Uderz go
action = function()
	
	end;
--e:a(302)
```

W tym miejscu można pisać kod. Nawet jeśli wygenerujemy kod od nowa to region w tak przygotowanych komentarzach **nigdy nie zniknie**.

**Ważne by nie ruszać samych komentarzy bo może się to źle skończyć.**

## Edytor postaci 
![](https://i.imgur.com/fuuFIDu.png)

* Kółko informuje nas o tym, czy obrazek postaci został już załadowany
* `Cedmin` - nazwa postaci
* `Load` - otwiera okno ładowania obrazka postaci
* `-` - usuwa Postać
* `+` - dodaje kolejną postać



