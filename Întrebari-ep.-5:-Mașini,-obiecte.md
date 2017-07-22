1. **_ReadOnlyCollection_ e bun, dar cum ne-am putea asigura că nu e modificată nicio valoare de timp sau viteză din cadrul unui obiect _Parcurs_ de către codul din clasa _Mașină_?**

   Bună observație. Am fi putut folosi o interfață, _IParcurs_, pe care să o ceară codul clasei _Mașină_ pentru a citi datele, interfață care să definească _Timp_ și _Viteză_ doar ca proprietăți _get_ (read only), iar la nivelul clientului (lângă clasa _Program_) să fi definit o clasă _Parcurs_ care să aibă și _set_ pentru proprietatea aceasta.

   O altă idee ar putea fi folosirea unei structuri _Parcurs_ în locul clasei: structurile sunt tipuri valoare, definite prin cuvântul cheie _struct_ (în loc de _class_) și sunt transmise pe stivă, nu prin referință, de la o metodă la alta (în absența unui _ref_ sau _out_), iar în acest caz valorile proprietăților, chiar modificate de serviciu, nu vor fi vizibile în exterior.

2. **De ce commit-ul include cuvântul Obiecte cu majusculă?**

   Haha, iar ați observat ce nu trebuia. :-) Da, am greșit. Dar e bine și așa - programarea obiectuală este o ramură extrem de importantă în cadrul dezvoltării de software, așadar e binevenită majuscula în acest caz, zic eu.