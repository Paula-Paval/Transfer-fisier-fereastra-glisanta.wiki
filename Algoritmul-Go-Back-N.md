![Screenshot 2021-11-02 200339](https://user-images.githubusercontent.com/81674240/139921159-e5293a4f-e99d-42df-b4b0-35f1f6eefbd7.png)
      
Se poate observa din imaginea de mai sus ca fereastra a inaintat normal pana cand mesajul de primire de la pachetul numarul 2 nu a fost primit la timp. In acest caz, chiar daca pachetul care astepta sa intre in fereastra este cel cu numarul 6 algoritmul spune sa ne intoarcem la pachetul numarul 2. Totodata pachetele trimise din aceasta fereastra sunt retrimise receptorului.
Caracteristicile  algoritmului Go-Back-N:
* Daca pentru un pachet din fereastra nu s-a primit mesaj de primire, atunci intreaga fereastra este retrimisa;
* Dimensiunea ferestrei de trimitere este n, de aici si numele algoritmului;
* Dimensiunea ferestrei de primire este 1;
* Acest algoritm nu are nevoie de sortare;
* Daca se primeste un pachet corupt de date, intreaga fereastra este retrimisa;
* Eficienta acestui protocol este:N/(1+2*a);
