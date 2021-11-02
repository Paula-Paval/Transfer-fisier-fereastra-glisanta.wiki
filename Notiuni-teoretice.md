Pachet = Un segment mic al unui mesaj mai mare. Pachetele sunt recombinate de dispozitivul care le primeste.

LAN = Local Area Network - serie de calculatoare conectate intre ele pentru a forma o retea locala.

UDP = User Datagram Protocol - transmite datagrame printr-o retea. Datagrama este un mesaj independent, autonom, transmis prin retea, a carui sosire, ore de sosire si continut nu sunt garantate. Este formata dintr-un antet ce contine: portul sursa (care trimite date), portul destinatie (care primeste date), lungimea (numarul de octeti pentru antet), checksum (permite dispozitivului sa verifice integritatea antetului).

Socket - folosit pentru a trimite mesaje printr-o retea. Este o modalitate de a conecta două noduri dintr-o rețea pentru a comunica între ele. Fiecare socket are o adresa specifica compusa dintr-o adresa IP si un numar de port.

* Serverul creează un socket, îl atașează la adresele unui port de rețea, apoi așteaptă ca un client să-l contacteze. Clientul creează un socket și apoi încearcă să se conecteze la socket-ul serverului.

![Screenshot 2021-11-02 201222](https://user-images.githubusercontent.com/81674240/139921768-45ea7973-d611-4485-a4ce-119d7dfb3870.png)

* Dacă totul merge bine, serverul acceptă conexiunea si se incepe transferul de date.

![Screenshot 2021-11-02 201233](https://user-images.githubusercontent.com/81674240/139921942-60ec6639-b20f-466d-bba2-8ffcf088dca9.png)
)

In limbajul python avem biblioteca socket (import socket)

In cadrul proiectului vom folosi:	
* Aplicatia PyCharm;
* Limbajul python;
* Biblioteca tkinter pentru realizarea interfetei grafice;
* Biblioteca socket ca mecanism de comunicare;


