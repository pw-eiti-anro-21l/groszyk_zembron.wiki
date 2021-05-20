pip3 install scipy
pip3 install numpy
pip3 install simpy
x to theta1
y to theta2
z to theta3
-2*sin(y)*sin(z)*cos(x) + 2*cos(x)*cos(y)*cos(z) + 2*cos(x)*cos(y)= PX
-2*sin(x)*sin(y)*sin(z) + 2*sin(x)*cos(y)*cos(z) + 2*sin(x)*cos(y)= PY
-2*sin(y)*cos(z) - 2*sin(y) - 2*sin(z)*cos(y)=PZ
# Laboratorium 3 - dokumnetacja

## Opis plików źródłowych:
W ramach laboratorium dodano plik ikin.py odpowiadający za wyliczanie odwortnej kinematyki względem końcówki. Zmodwyfikowano również pliki oint_client.py oraz oint_srv.py aby możliwy był cykliczny ruch końcówki zataczającej kształt elipsy lub prostokąta. Dodano również obsługę punktów zadanych które nie mogą zostać osiągnięte - znajdujących się poza sferą do której może dotrzeć manipulator. W takim wypadku w terminalu pojawia się stosowny komunikat oraz zatrzymywany jest ruch robota.
## Schemat struktury 
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/struktura_zad5.png)

## Symulacja w Rviz2

![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/elipsa_zad5.png)
https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/prostokat_zad5.png
![pierwsze](https://github.com/pw-eiti-anro-21l/groszyk_zembron/blob/main/pictures/prostokat_zad5.png)
