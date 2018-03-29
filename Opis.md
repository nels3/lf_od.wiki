Wiki dla projektu korzystającego z biblioteki OpenCV na odroidzie C1.

Wyniki działania programu na zdjęciach:

[[https://github.com/nels3/lf_od/blob/master/24_03/1.jpg|alt=octocat]]

A tutaj wyniki z próbnego działania na odroidzie:
[[https://github.com/nels3/lf_od/blob/master/24_03/6.png]]

Zdjęcia wykonane na torze z kamerką Kurokesu (26.03):

[[https://github.com/nels3/lf_od/blob/master/26_03/2.jpg]]
[[https://github.com/nels3/lf_od/blob/master/26_03/7.jpg]]
[[https://github.com/nels3/lf_od/blob/master/26_03/8.jpg]]
[[https://github.com/nels3/lf_od/blob/master/26_03/13.jpg]]

(więcej zdjęć na stronie zdjęcia)

Sposób działania:
Funkcje działające na obrazach znajdują się w klasie linefollower_data. Wczytuję obrazek z kamery w trybie YUYV. Po wywołaniu split bierzemy pierwszą składową. Następnie wykonujemy GaussianBlur, potem treshold (który możemy zmieniać dzięki TrackBar w zależności od oświetlenia), potem dokonujemy maskowania (parametry także możemy zmieniać na trackbar), potem wykonujemy HoughLines, potem znajdujemy dwie które uważamy za linie na torze, następnie je rysujemy, na ich podstawie w findmiddle() znajdujemy środek między dwoma liniami (przyjęłam odległość miedzy liniami na pewnej wysokości y = mask_y+3*20, a następnie w check_middle dostajemy offset od środka obrazka. Ten offset z klasy linefollower_values możemy przesłać i z niego sterować skręcaniem robota. Jeśli jest równy 0 to mamy jechać prosto, <0 to skręcamy w lewo i >0 skręcamy w prawo (oczywiście z jakimś PIDem).
