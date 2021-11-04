# Datums verschonen

Er waren heel veel verschillende manieren om een favoriete datum voluit te schrijven. In de dataset die wij kregen zagen we ook echt veel verschillende varianten van uitgeschreven datums. Om dat te verschonen heb ik het als volgt gedaan. Ik heb de favoriete datum (niet de uitgeschreven versie) gepakt, en ik heb met die datum omgezet in een dateString met JS.

Omdat de datums als Nederlandse datums zijn ingevoerd moest ik ze eerst omzetten in Amerikaanse datums, ik heb de dag en de maand vervangen met een script met .substr, vervolgens heb ik het in een nieuwe array gepusht.

<img src="https://i.ibb.co/k68SQ6W/Schermafbeelding-2021-11-04-om-13-50-40.png" alt="code"/>