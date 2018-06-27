# Jak skompilować SzczurEngine na Visual Studio 2017

1. Pobieramy projekt z tego [linku](https://drive.google.com/open?id=1Dy3kBk4eVfYfprNuyeQdo80D6xNM7H3_) (84 MB)

1. Wypakowujemy do jakiegoś folderu i potem jeszcze do jednego. Np.: `SzczurEngine/src`. Jest to wymagane ponieważ po kompilacji stworzą się jeszcze 3 foldery i będzie to wyglądać tak:
```
SzczurEngine/
     - bin - binarki
     - lib - skompilowane biblioteki
     - obj - skompilowane pliki projektów
     - src - kod
```

3. Do folderu Engine w głównym katalogu projektu klonujemy repo. Wszystkie pliki repo powinny być w folderze `SzczurEngine/src/Engine/SzczurEngine` ![](https://i.imgur.com/8VW30ud.png)

1. Uruchamiamy skrypty `copy_libs.bat` aby skopiować dllki oraz `copy_assets.bat` aby skopiować assety z repo

1. Włączamy plik `SzczurEngine.sln`

1. Po uruchomieniu się programu powinniśmy zobaczyć coś takiego 

![](https://i.imgur.com/0IASQde.png)

7. Teraz trzeba dodać pliki do projektu. Aby to zrobić należy kliknąć w katalog `src` i następnie wybrać opcję `Include In Project`

![](https://i.imgur.com/nEK8IvR.png)

8. Ostatnim krokiem jest ustawienie projektu `Engine` jako projekt startowy. Aby to zrobić klikamy prawym na `Engine` i wybieramy `Set as StartUp Project`

1. Teraz wystarczy skompilować.

1. Na końcu trzeba skopiować folder z repo `out/Assets` do `bin/x64/Debug/` i/lub `bin/x64/Release/`

## Jak zmienić branch?

1. Klikamy prawym przyciskiem myszy na `src` i wybieramy `Exclude From Project`

1. Zmieniamy brach

1. Klikamy prawym przyciskiem myszy na `src` i wybieramy `Include In Project`

## Co jeżeli zmieniłem branch ale zapomniałem wykonać Exclude przed i teraz nie mogę skompilować?

1. Klikamy w ikonkę `Show all files` 

![](https://i.imgur.com/leCVTwd.png)

2. Zaznaczamy wszystkie pliki, prawym przyciskiem myszy a następnie `Exclude From Project`

![](https://i.imgur.com/Fd841FO.png)

3. Klikamy ponownie w `Show all files`

## Inny dziwny problem
Pisać do **H4RRY#8026**
