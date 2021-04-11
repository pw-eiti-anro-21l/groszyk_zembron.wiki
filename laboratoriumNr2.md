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
### Stawy zablokowane
 ![schemat stawy ruchome](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/Screenshot%20from%202021-04-11%2014-18-13.png)
Węzeł robot state publisher publikuje na temacie tf informację położeniu i orientacji poszczególnych elementów robota. Temat /robot_description pośredniczy w nawiązaniu połączenia z wizualizatorem co umożliwia obserwowanie struktury manipulatora oraz ułożenie układów współrzędnych związanych z jego stawami (tf).
### Stawy ruchome 
![schemat stawy ruchome](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/Screenshot%20from%202021-04-11%2014-01-23.png)
Pierwszy z plików launch uruchamia RViz2 oraz węzeł robot_state_publisher, a drugi - węzeł joint_state_publisher_gui. Joint_state_publisher_gui generuje wartości złączowe (u nas kąty obrotu) i publikuje je na temacie /joint_states.
## Uruchomienie 
* Przed uruchomieniem należy zainstalować niezbędne pakiety:
> `sudo apt install ros-foxy-xacro`

> `sudo apt install ros-foxy-joint-state-publisher`

> `sudo apt install ros-foxy-joint-state-publisher-gui`

> `pip3 install mathutils`

* Następnie należy zbudować pakiet w przestrzeni roboczej:
> `colcon build`
* Otwieramy kolejne okno terminala i dołączamy pliki źródłowe:
> `source install/setup.bash`
* Jeśli chcemy uruchomić robota z zablokowanymi stawami:
> `ros2 launch zad2 demo1.launch.py`
* Natomiast robota z ruchomymi stawami uruchamiamy komendami:

> `ros2 launch zad2 demo21.launch.py`

Oraz w osobnym oknie (z dołączonymi plikami źródłowymi):

> `ros2 launch zad2 demo2.launch.py`

Położenie członów dostosowujemy za pomocą suwaków znajdujących się w oknie "Joint State Publisher".

## Testy
Aby przetestować działanie układu włączyliśmy nasłuchiwanie parametrów "joint_states" oraz "tf" ('ros2 topic echo joint_states' oraz 'ros2 topic echo tf'). Załączone zrzuty ekranu prezentują wartości tych parametrów przed i po zmianie położenia poszczególnych członów robota. Ich zmiana świadczy o poprawnym działaniu.

![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/Screenshot%20from%202021-04-11%2015-10-51.png)
![drugie](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/Screenshot%20from%202021-04-11%2015-11-09.png)