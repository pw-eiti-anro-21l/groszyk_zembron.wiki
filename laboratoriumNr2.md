# Laboratorium 2 - dokumentacja

## Tablica DH 
![TablicaDH](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/Screenshot%20from%202021-04-09%2017-33-13.png)
## Wizualizacja robota w programie RViz2
![Robot](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/Screenshot%20from%202021-04-11%2013-52-39.png)
## Opis plików źródłowych.
### Konwersja DH -> URDF
* **[DHtransformToYaml.py](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/zad2/DHtransformToYaml.py)**
Program konwertujący parametry zawarte w tablicy DH na zestaw kątów RPY oraz wzajemnych położeń złącz , które następnie zapisywane są w pliku UrdfParameters.yaml.
* **[parametryDH.txt](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/zad2/parametryDH.txt)**
Plik txt zawierający elementy tablicy DH.
* **[UrdfParameters.yaml](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/zad2/urdf/UrdfParameters.yaml)**
Plik yaml zwracany przez DHtransformToYaml.py.
### URDF
* **[robot1.urdf.xacro.xml](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/zad2/urdf/robot1.urdf.xacro.xml)**
Zawiera opis robota z zablokowanymi stawami w formacie URDF. 
* **[robot1_move.urdf.xacro.xml](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/zad2/urdf/robot1_move.urdf.xacro.xml)** Zawiera opis robota z ruchomymi stawami
## Schemat struktury systemu 
![schemat stawy ruchome](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/Screenshot%20from%202021-04-11%2013-52-39.png)
