# Generowanie świata
Świat (drogi) jest generowany losowo za każdym kliknięciem przycisku. Tworzona jest macierz incydencji dla x wierzchołków oraz dany graf jest przerysowywany. Wyrysowany graf jest konwertowany do tablicy, na podstawie której będą generowane nazwy i długości ulic, oraz grafika.

# System poruszania się
Taksówka startuje z "Centrali", której pozycja zależna jest od wierzchołka zerowego grafu. Agent może (w zależności od wydanej komendy) zostać zmuszony do samodzielnego znalezienia ścieżki z punktu do punktu - do tego celu zostanie wykorzystany algorytm a*.
Zawsze można znaleźć drogę z dowolnego miejsca do innego (brak "samotnych" dróg nie połączonych z innymi).