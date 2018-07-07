# Jak korzystać z edytora audio

## Spis treści 

* [Edytor audio](#edytor-audio)
* [Edytor muzyki](#edytor-muzyki)
    * [Edytor ustawień utworu](#edytor-utworu)
* [Edytor dźwięków](#edytor-dźwięków)
    * [Edytor ustawień dźwięku](#edytor-dźwięku)

## Edytor audio
![](https://i.imgur.com/UlS87Tv.png)

* Sound Editor - Otwiera [Edytor dźwięków](#edytor-dźwięków)
* Music Edytor - Otwiera [Edytor muzyki](#edytor-muzyki)
* Global Volume - Ustawia globalną głośność dla muzyki i dźwięków

## Edytor muzyki
![](https://i.imgur.com/QO1wtTN.png)

* Save - Zapisuje Wszytkie Playlisty
* Load Playlist - Ładuje plik json playlisty
* Add Playlist - Dodaje nową playlistę do folderu "Assets/Muisc/Playlists/" (Zostanie zmienione na FileDialog)
* Playlists - Lista załadowanych playlist:
    * Playlist Name - Lista utworów znajdujących się w danej playliscie
        * Song Name - Otwiera [okno edycji ustawień danego utworu](#edytor-utworu)
        * Play - Odtwarza playlistę od tego utwor
        * [ + ] - Dodaje nowy utwór [nieznajdujący się w Assets/Muisc/music.json] (Chwilowe rozwiązanie)
        * Load Music - ładuje utwór z Assets/Muisc/music.json (Chwilowe rozwiązanie)

### Edytor utworu
![](https://i.imgur.com/a612vDz.png)

* Save - Zapisuje dane utworu do Assets/Muisc/music.json
* Play/Pause/Stop - Przyciski odtwarzania utworu
* BPM - Liczba BPM utworu
* Fade Time - Liczba taktów, jaki będzie zajmowało przejście tego utworu na inny
* Volume - Głośność utworu
* Add Effect - Dodaje efekt do utworu (max. 2)

## Edytor dźwięków
![](https://i.imgur.com/XnaAvH5.png)

* Save - Zapisuje wszystkie dźwięki
* Load - Ładuje dźwięki z Assets/Sounds/sounds.json
* Add - Dodaje nowy dźwięk
* Sound List - Lista załadowanych dźwięków
    * Sound Name - otwiera [okno edycji ustawie danego dźwięku](#edytor-dźwięku)
    * Save - Zapisuje dany utwór
    * [ - ] - Usuwa dźwięk z listy

### Edytor dźwięku
![](https://i.imgur.com/DDcw3MV.png)

* Relative To Listener - Zależność czy dźwięk ma być 3d
* Play/Pause/Stop - Przyciski odtwarzania dżwięku
* Offset - Czas trwania dźwięku
* Volume - Głośność dźwięku
* Pitch - Wyskość dźwięku
* Attenuation - Współczynnik mocy zależności dźwięku 3d
* Minimum Distance - Maksymalna odległość od słuchacza(kamery) gdzie głośność dźwięku jest dalej maksymalna