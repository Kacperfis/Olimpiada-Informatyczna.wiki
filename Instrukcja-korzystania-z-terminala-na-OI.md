* ls -l  --> wyświetla nam nasze pliki w folderze, w którym aktualnie się znajdujemy

* cd nazwa_folderu  --> przechodzimy do danego folderu

* cd ..  --> cofamy się do poprzedniego folderu, w którym byliśmy

* ./sol --> uruchamia program o nazwie sol ([solution] - czyli twój program)

* cat > test.in  --> komenda cat tworzy plik test.in (in -> wejście, czyli input dla programu), po wydaniu komendy wpisujemy nasz test, a gdy chcemy już przerwać wpisywanie to klikamy Ctrl + C . Jeśli chcemy sprawdzić, czy dobrze stworzyliśmy test, to wpisujemy cat test.in i wtedy pokaże nam nasz plik test.in

* ./sol < test.in --> wczytujemy nasz plik test.in do naszego programu sol 

* ./sol < test.in > wynik.out --> wczytujemy nasz plik test.in do naszego programu, a potem wczytujemy wynik, który wypisuje nasz program do pliku wynik.out (out – output), a potem możemy zrobić cat wynik.out i mamy podgląd wyniku naszego testu.

* time ./sol --> mierzy nam czas wykonania naszego programu sol


* diff wynik1.out wynik2.out   porównuje nam pliki wynik1.out i wynik2.out (jeśli pliki są takie same, to nic nie zwróci, a jeśli się różnią, to wyświetli linijkę, w której pliki się różnią) 

* clear   czyścimy nasz terminal, aby znów było przejrzyście
