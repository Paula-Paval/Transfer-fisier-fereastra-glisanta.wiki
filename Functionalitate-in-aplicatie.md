![schema](https://user-images.githubusercontent.com/92677673/148252490-96e264e5-94ed-4031-bb9b-2cb37a611dde.png)


Sender:
* Sender_ui : aceasta clasa se ocupa cu crearea interfetei grafice prin metoda afisare.Totodata se mai foloseste  si functia de callback setConnectionInfo pentru a citi datele de conexiune dar si pentru a  citi dimensiunea ferestrei si timpul de asteptare al pachetelor.In plus in aceasta functie se creaza si thread-ul de receive necesar pentru confirmari.O alta functie este getText ce porneste thread-ul de send si citeste continutul fisierului de trimis prin intermediul functiei de serializare.Avem nevoie si de o functie Disconnect ce opreste thread-ul de receive si o functie de browseFiles.Variabilele globale porturi sunt porturile necesare conectarii, dip reprezinta destination ip, jsonContenToSend reprezinta lista cu pachetele de date din fisiser, filename numele fisierului de trimis, dimensiune dimensiunea ferestrei,timp timer.
* Serializare: se ocupa cu citirea datelor din fisier, primit in constructor.Aceasta clasa prin metoda serializare returneaza o lista de pachete de date.
* Socket : in aceasta clasa este implementata logica algoritmului.Prin metoda creare se creaza o conexiune UDP.Prin metoda receive_fct se primesc pachetele de confirmare, insa daca acestea vin dupa timpul setat in Timer nu se va glisa fereastra si se va apela functia notreceived unde se retrimite fereastra curenta.Functia send_fct trimite fereastra, initial se verifica daca fereastra este goala, atunci se trimit toate pachetele din fereastra, in cazul in care se afla pachete in tranzit se va trimite un pachet dupa ce s-a facut o confirmare.Variabilele globale receiveRunning, sendRunning sunt flag-uri necesare pentru oprirea thread-urilor, last este indexul ultimului pachet trimis, dim dimensiunea ferestrei, list este fereastra si ak este o variabila ce defineste o stare,daca ak=0 se va realiza retrimiterea, daca ak=1 s-a realizat confirmarea si se poate trimite un nou pachet, daca ak=2 s-a realizat trimiterea si se asteapta o noua stare.




Receiver:
* receiver_ui: aceasta clasa se ocupa cu crearea interfetei grafice prin metoda afisare.
Totodata se mai foloseste  si functia de callback setConnectionInfo pentru a citi datele de conexiune dar si probabilitatea de pierdere a pachetelor. In plus in aceasta functie se creaza si thread-ul de receive necesar pentru primirea pachetelor de date. Avem nevoie si de o functie Disconnect ce opreste thread-urile. Functia ShowText va afisa continutul fisierului primit. Variabilele globale porturi sunt porturile necesare conectarii, dip reprezinta destination ip, lista_json o liasta de pachete de date si probabilitate folosit pentru pierderea pachetelor.
* Deserealizare: aceasta clasa se ocupa cu recompunerea textului din fisier prin metoda deserealizare ce primeste ca parametru lista de pachete de date.
* Socket: aceasta clasa se ocupa cu crearea conexiunii UDP prin metoda creare. Totodata functia receive_fct se ocupa cu primirea pachetelor si in functiede probabilitate poate accepta sau respinge pachete. Variabilele globale receiveRunning, sendRunning sunt flag-uri necesare pentru oprirea thread-urilor, last este indexul ultimului pachet trimis si list contine pachetele de date.

