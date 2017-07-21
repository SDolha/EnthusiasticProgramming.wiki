1. **Nu era mai bine să includem citirea variabilei _câte_ în funcția de citire? Scăpam de out?**

   Era mai elegant, dar nu scăpam de out, pentru că new array tot în metodă trebuia să facem. Puteam în schimb scăpa de out dacă păstram crearea array-urilor cu new în Main, în afara funcției de citire.

2. **Dar dacă mutam citirea lui _câte_ în interiorul funcției de citire, cum o mai puteam pasa funcției de calcul al distanției?**

   Nu puteam, decât dacă o întorceam de acolo tot cu un out, sau ca rezultat al funcției de citire însăși. Dar puteam, în loc de aceasta, să preluăm din nou un _câte_ în funcția de calcul, utilizând proprietatea Length a oricărui array. Dar și atunci aveam o problemă de eleganță și/sau posibilă problemă în mentenanța ulterioară: trebuia să ne asigurăm - ca să evităm orice risc - de faptul că atât _timpi_ cât și _viteze_ au același _Length_. Iar în caz contrar să aruncăm o excepție:

       int câte = timpi.Length;
       if (viteze.Length != câte)
           throw new InvaidOperationException("Ne trebuie același număr de timpi și viteze.");