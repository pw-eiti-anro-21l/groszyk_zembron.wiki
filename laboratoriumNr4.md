# Laboratorium 4- dokumentacja

## Opis plików źródłowych:
### Interpolacja trajektorii w przestrzeni konfiguracyjnej :
#### * [jint_client.py](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/zad4/zad4/jint_client.py)
Plik zawiera węzeł jint klienta serwisu interpolującego. Podczas wywołania w konsoli przyjmuje parametry zadanego położenia w trzech stawach, czas w jakim wykona się interpolacja oraz metoda interpolacji. Węzeł obsługuję niepoprawne działania użytkownika takie jak: podanie nieprawidłowych wartości, podanie ujemnego lub zerowego czasu. Węzeł informuje nas także o poprawnym zakończeniu interpolacji.

#### * [jint_srv.py](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/zad4/zad4/jint_srv.py)
Plik zawiera serwis interpolujący. Do wyboru są dwie metody interpolacji: podstawowa- liniowa ('lin') oraz rozszerzona- wielomianowa 3 stopnia ('pol'). Okres próbkowania kolejnych położeń stawów wynosi 0.1 sekundy.


### Interpolacja pozycji pewnego układu w przestrzeni operacyjnej (Kartezjańskiej): 
#### * [oint_client.py](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/zad4/zad4/oint_client.py)
Plik zawiera węzeł jint klienta serwisu interpolującego. Podczas wywołania w konsoli przyjmuje parametry położenia w układzie Kartezjańskim ,parametry orientacji, czas wykonania interpolacji oraz metodę interpolacji. Węzeł obsługuję niepoprawne działania użytkownika takie jak: podanie nieprawidłowych wartości, podanie ujemnego lub zerowego czasu. Węzeł informuje nas także o poprawnym zakończeniu interpolacji.
 

#### * [oint_srv.py](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/zad4/zad4/oint_srv.py)
Plik zawiera serwis interpolujący. Do wyboru są cztery metody interpolacji: wersja postawowa- liniowa ('lin') oraz - wielomianowa 3 stopnia ('pol'), wersja rozszerzona- liniowa ('lin_extended') oraz wielomianowa 3 stopnia ('pol_extended'). Interpolacja rozszerzona dodatkowo interpoluje orientacje. Okres próbkowania kolejnych położeń stawów wynosi 0.1 sekundy.

## Uruchomienie:
* Po pobraniu pakietu z GitHuba należy zbudować pakiet w przestrzeni roboczej:
> `colcon build`
* Uwaga w każdym nowym oknie należy dołączyć niezbędne pliki źródłowe komendą:
> `source install/setup.bash`
* Należy pobrać dodatkowy pakiet komendą:
> `pip3 install transforms3d`
### Interpolacja trajektorii w przestrzeni konfiguracyjnej :
1. Uruchomienie serwisu:
> `ros2 run zad4 interpolation_srv`
2. Uruchomienie skonfigurowanego Rviz2:
> `ros2 launch zad4 demo4.launch.py`
3. Uruchomienie klienta serwisu(przykład):
> `ros2 run zad4 interpolation_client 1 0 0 3 lin`
* Schemat `ros2 run zad4 interpolation_client joint_position1 joint_position2 joint_position3 czas metoda(lin/pol)`

### Interpolacja pozycji pewnego układu w przestrzeni operacyjnej (Kartezjańskiej):
1. Uruchomienie serwisu:
> `ros2 run zad4 oint_interpolation_srv`
2. Uruchomienie skonfigurowanego Rviz2:
> `ros2 launch zad4 demo41.launch.py`
3. Uruchomienie klienta serwisu(przykład):
> `ros2 run zad4 oint_interpolation_client 1 0 0 1.57 0 0 3 pol_extended`
* Schemat `ros2 run zad4 oint_interpolation_client x y z roll pitch yaw czas metoda(lin/lin_extended/pol/pol_extended)`

## Struktura systemu:
### Interpolacja trajektorii w przestrzeni konfiguracyjnej :
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/struktura_systemu_interpolacja_jint.png)

### Interpolacja pozycji pewnego układu w przestrzeni operacyjnej (Kartezjańskiej):
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/struktura_oint.png)

## Testy:
### Interpolacja trajektorii w przestrzeni konfiguracyjnej :
#### Interpolacja liniowa 
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/interpolacja_liniowa_przebieg.png)
#### Interpolacja wielomianowa
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/interpolacja_wielomianowa_przebieg.png)

### Interpolacja pozycji pewnego układu w przestrzeni operacyjnej (Kartezjańskiej):
#### Interpolacja liniowa - położenie
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/pozycja_lin_oint.png)
#### Interpolacja liniowa - orientacja - wersja rozszerzona
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/oint_lin_extended_kwaternion.png)

Uwaga: interpolowane są kąty roll, pitch, yaw a nie kwaternion.
#### Interpolacja wielomianowa - położenie
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/oint_pozycja_pol.png)
#### Interpolacja wielomianowa - orientacja - wersja rozszerzona
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/oint_pol_extended_kwaterion.png)
Uwaga: interpolowane są kąty roll, pitch, yaw a nie kwaternion.
