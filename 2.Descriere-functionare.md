Descriere pe scurt a functionarii paradigmei:

![Screenshot 2021-11-02 195156](https://user-images.githubusercontent.com/81674240/139919983-d3601f4a-612d-4766-8b08-65d1cc772fc1.png)

Un Transmitator (Sender) trimite pachete de date unui Receptor (Receiver). Receptorul trimite Transmitatorului un mesaj de confirmare a primirii pachetelor(acknowledgment). Apoi Transmitatorul trimite alte pachete, insa in urma fiecarei trimiteri de pachete Transmitatorul asteapta o perioada confirmarea primirii lor, iar daca nu o primeste retrimte pachetele.

![Screenshot 2021-11-02 200311](https://user-images.githubusercontent.com/81674240/139920766-a5be4aea-f224-4e24-8461-f46b3495b21e.png)

Exemplul de mai sus descrie de asemenea modul de functionare al ferestrei glisante, intr-un caz ideal cand nu exista pierderi de pachete. Pachetele au fost numerotate de la 0 pana la 10, iar fereastra are dimensiunea de 4. Initial in fereastra incap pachetele de la 0 pana la 3, acestea sunt trimise catre receptor. Se asteapta confirmarea din partea receptorului pentru pachetul 0, odata ce a fost primita fereastra glisanta (Sliding Window) este deplasata spre stanga cu 1 si astfel in fereastra se vor afla pachetele de la 1 pana la 4. Procedeul continua pana la terminarea pachetelor. In functie de modul de tratare al pachetelor pentru care se intarzie raspunsul de primire se pot folosi diferiti algoritmi de implementare.


