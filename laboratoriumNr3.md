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