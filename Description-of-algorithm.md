Program przy odpaleniu czyta podane argumenty. Oczekuje dwóch ścieżek do plików csv, gdzie prezentowane są grafy w postaci macierzy sąsiedztwa.
Algorytm:
Na wejściu mamy 2 grafy G1 i G2.
Ogólny zarys rozwiązania: algorytm działa przyrostowo i jest oparty o backtracking. Na początku tworzymy dwa puste grafy będące podgrafami dwóch grafów wejściowych. W każdym kroku iteracji dodajemy nową krawędź w podgrafie grafu pierwszego i w podgrafie grafu drugiego i sprawdzamy czy są izomorficzne. Jeśli tak, to próbujemy dodać kolejną krawędź. Natomiast jeśli nie, to wracamy, usuwamy ostatnio dodaną krawędź i próbujemy dodać inną.
Dokładny opis:
1. Tworzymy 2 grafy puste SG1 i SG2, będące podgrafami dwóch grafów wejściowych.
2. Szukamy pierwszej możliwej krawędzi, którą możemy dodać do grafu SG1
a) iterujemy po krawędziach grafu G1, gdy graf SG1 jest pusty, 
b) iterujemy po krawędziach w grafie G1 sąsiadujących z krawędziami w grafie G1 odpowiadającymi krawędziom zawartym w SG1.
3. Jeśli krawędź została znaleziona, przechodzimy do punkty 4. Jeśli nie to przechodzimy do punktu X.
4. Dodajemy krawędź do SG1 i wierzchołki incydentne do tej krawędzi (te, których SG1 nie posiada).
5. Szukamy pierwszej możliwej krawędzi, którą możemy dodać do grafu SG2
a) iterujemy po krawędziach grafu G2, gdy graf SG2 jest pusty, 
b) iterujemy po krawędziach w grafie G2 sąsiadujących z krawędziami w grafie G2 odpowiadającymi krawędziom zawartym w SG2.
6. Jeśli krawędź została znaleziona, przechodzimy do punkty 7. Jeśli nie to usuwamy ostatnio dodaną krawędź z SG1 i przechodzimy do punktu 2.
7. Dodajemy krawędź do SG2 i wierzchołki incydentne do tej krawędzi (te, których SG2 nie posiada).
8. Sprawdzamy, czy zmienione podgrafy SG1 i SG2 są izomorficzne. Jeśli tak to przechodzimy do kroku 9. Jeśli nie to usuwamy ostatnio dodaną krawędź z SG2 i wracamy do punktu 5.
9. Sprawdzamy, czy dany podgraf jest większy od dotychczasowego największego wspólnego podgrafu. Jeśli jest, to nadpisujemy. Sprawdzamy również, czy nie jest on izomorficzny z jednym z wejściowych grafów. Jeśli jest to mamy ostateczne rozwiązanie. Jeśli nie to próbujemy powiększyć nasz podgraf, czyli idziemy do punktu 2. 
10. Wszystkie opcje zostały sprawdzone. Kończymy program, wyświetlając ewentualnie znalezione rozwiązanie.



