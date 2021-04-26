# Laboratorium 3 - dokumnetacja

## Opis plików źródłowych:
### nokdl_dkin.py
*  Węzeł wyznaczający pozycję końcówki(narzędzia) na podstawie zadania kinematyki prostej (operacje na macierzach przekształcenia jednorodnego)
### kdl_dkin.py
*  Węzeł wyliczający pozycję narzędzia za pomocą biblioteki PyKDL, poprzez stworzenie obiektu klasy "Chain". Program wylicza położenie za pomocą rekursywnego solvera kinematyki prostej.

***
Oba węzły otrzymują informację o zadanej pozycji stawów poprzez subskrybcję tematu joint_states. Następnie po dokonaniu obliczeń publikują wyniki kolejno na tematach: "pose_stamped_nonkdl" - no_kdl oraz "pose_stamped_kdl" - kdl. 
## Schemat struktury 
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/SchematRqtLab3.png)
## Symulacja w Rviz2
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/ScreenRvizLab3.png)

Wszystkie trzy położenia końcówek: generowana przez TF oraz pochodzące z węzłów kdl i no_kdl mają taką samą pozycję. Długości oraz grubości osi zostały zmienione tak, aby można je było rozróżnić.
## Uruchomienie
* Po pobraniu pakietu z GitHuba należy zbudować pakiet w przestrzeni roboczej:
> `colcon build`
* Uwaga w każdym nowym oknie należy dołączyć niezbędne pliki źródłowe komendą:
> `source install/setup.bash`
* Następnie w nowym oknie terminala uruchamiamy Rviza2 i Joint State Publishera za pomocą komendy:
> `ros2 launch zad2 demo3.launch.py`
* Uruchamiamy również dwa węzły no_kdl oraz kdl:
> `ros2 launch zad2 demo31.launch.py`
* Ewentualnie możliwe jest uruchomienie poszczególnych wezłów za pomocą komend:
Dla węzła kdl:
> `ros2 run zad2 kdl`

Dla no_dkl:
> `ros2 run zad2 no_kdl`

_  ! jeśli w rvizie nie pokazują się osie związane z dodatkowymi węzłami należy w lewym dolnym rogu ekranu nacisnąć 'add', następnie w oknie którym się pojawi dodać węzły (w zakładce 'by topic') /pose_stamped_kdl oraz /pose_stamped_nonkdl  _

## Testy
Działanie stworzonych węzłów sprawdziliśmy za pomocą biblioteki RqtPlot, badając pozycję oraz orientację końcówki podczas zmiany jej położenia:

![orientacja](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/RqtPlotOrientationLab3.png)
![pozycja](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/RqtPlotPositionLab3.png)

Oba węzły publikują dokładnie w tym samym czasie takie same informacje - z tego powodu przebiegi danych parametrów pokrywają się - wyliczane pozycje przez oba węzły pokrywają się.


