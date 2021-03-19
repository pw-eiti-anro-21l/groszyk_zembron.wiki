# Laboratorium 1 - dokumentacja

## Opis plików źródłowych.

### * [my_node.py](https://github.com/pw-eiti-anro-21l/groszczyk_zembron/blob/main/my_package/my_package/my_node.py)
`
 Kod źródłowy zawierający implementację węzła umożliwiającego sterowanie żółwiem. Za pomocą biblioteki curtsies utworzono funkcję, która przechwytuje działania użytkownika na klawiaturzę i po wykryciu odpowiednich przycisków publikuje wiadomości typu Twist na temacie cmd_vel.
***


### *  [turtle_launch.py](https://github.com/pw-eiti-anro-21l/groszczyk_zembron/blob/main/my_package/launch/turtle_launch.py)
Plik roslaunch uruchamiający węzeł turtlesim_node oraz my_node.


***
## Instrukcja uruchomienia systemu opisanego w pliku roslaunch.
1. Po pobraniu paczki należy zbudować ją instrukcją: `colcon build --packages-select my_package`
2. Zainstalować bibliotekę curtsies `pip3 install curtsies`
3. W pliku roboczym użyć komendy: `. install/setup.bash`
4. Wejść do pliku launch `cd ~/"plik_roboczy"/src/groszczyk_zembron/my_package/launch`

5. Wywołać komendę: `ros2 launch turtle_launch.py`
***
##  Schemat i opis struktury systemu wraz z użytymi mechanizmami komunikacji.

Węzeł velocity_publisher publikuje wiadomości na temacie /turtle1/cmd_vel, który subskrybuje sim (turtlesim).
![schemat](https://github.com/pw-eiti-anro-21l/groszczyk_zembron/blob/main/pictures/Screenshot%20from%202021-03-19%2013-12-58.png)

***
## Zmiana klawiszy sterujących.

Komenda zmieniająca domyślne klawisze sterujące: `ros2 param set /velocity_publisher <kierunek> <klawisz>`





``