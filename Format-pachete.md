Timpul de raspuns este masurat la nivel de fereastra.

Pachet de confirmare:

{

IP_TRANSMITOR:”…..”(32 biti),

IP_RECEPTOR:”…..”(32 biti),

NR_PACHET:”…….”(8 biti),

MESAJ:”…..”(1 bit) ,	//Acest mesaj indica daca pachetul primit este corupt 1 sau necorupt 0

NEUTILIZATI:”……”(49 biti de 0)

}

Pachet de date:

{

IP_TRANSMITOR:”…..”(32 biti),

IP_RECEPTOR:”…..”(32 biti),

NR_PACHET:”…….”(8 biti),

DATA:”………..”(32 biti),

DIM_DATA:”…..”(3 biti),

NEUTILIZATI:”…….”(21 biti de 0)

}

