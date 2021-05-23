# Laboratorium 5- dokumentacja
## Opis plików źródłowych:
W ramach laboratorium dodano plik ikin.py odpowiadający za wyliczanie odwortnej kinematyki względem położenia końcówki. Zmodwyfikowano również pliki oint_client.py oraz oint_srv.py aby możliwy był cykliczny ruch końcówki zataczającej kształt elipsy lub prostokąta. Dodano również obsługę punktów zadanych które nie mogą zostać osiągnięte - znajdujących się poza sferą do której może dotrzeć manipulator. W takim wypadku w terminalu pojawia się stosowny komunikat oraz zatrzymywany jest ruch robota.
## Schemat struktury 
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/struktura_zad5.png)

Węzeł ikin pobiera z tematu /oint_interpolate położenie współrzędne interpolowanej osi a następnie rozwiązuje zadanie odwrotnej kinematyki i wysyła wynikowe położenie stawów na temat /joint_interpolate


## Instrukcja uruchomienia 
Przed uruchomieniem należy zainstalować niezbędne biblioteki:
> `pip3 install scipy`

> `pip3 install numpy`

* Po pobraniu pakietu z GitHuba należy zbudować pakiet w przestrzeni roboczej:
> `colcon build`
* Uwaga! w każdym nowym oknie należy dołączyć niezbędne pliki źródłowe komendą:
> `source install/setup.bash`
* Następnie w nowym oknie terminala uruchamiamy Rviza2  za pomocą komendy:
> `ros2 launch zad5 demo5.launch.py`
* Uruchamiamy również dwa service ikin oraz oint_srv:
> `ros2 launch zad5 demo51.launch.py`
* W tym momencie można już zarządać aby robot zatoczył końcówką porządany kształt (elipsy/prostokąta). Przykładowe wywołanie:
> `ros2 run zad5 oint_interpolation_client 1 1 1 2 2 5 rectangle`

Ogólny schemat to: ros2 run zad5 oint_interpolation_client [pozycja początkowa x y z] [ dłuogśic boków prostokąta a b / długości półosi wielkiej/ małej a/b] [czas w sekundach] [rodzaj kształtu prostokąt/elipsa]


## Symulacja w Rviz2 oraz testy

Działanie układu potwierdza smuga pozostawiana przez końcówkę robota układająca się w porządany kształt.

![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/elipsa_zad5.png)
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/prostokat_zad5.png)

Wykres położenia związanego z końcówką robota
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/Screenshot%20from%202021-05-23%2019-56-35.png)
Wykres położenia interopolowanej osi
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/oint_polozenie.png)