1. **Deși clasa _Mașină_ cere doar _IReadOnlyCollection<Parcurs>_ pentru proprietatea _Parcursuri_, în program noi îi oferim un _List<Parcurs>_, care - dacă se face un cast - poate fi teoretic modificat. Putem face ceva?**

   Sigur, puteam să creăm un _ReadOnlyCollection<Parcurs>_ - clasă oferită tot de .NET Framework - pe baza listei, în loc de a pasa lista însăși:

       mașină.Parcursuri = new ReadOnlyCollection<Parcurs>(parcursuri);

2. **Hei, dar clasa Mașină oricum ar putea, teoretic, modifica timpii sau vitezele parcursurilor nu-i așa? Chiar dacă e colecția read-only, obiectele dintr-însa nu sunt!**

   Aveți dreptate. Puteam însă să definim o interfață _IParcurs_ care să aibă proprietățile _Timp_ și _Viteză_ de tip numai _get_ iar apoi să cerem obiecte de acest tip în clasa Mașină, iar programul client poate folosi în continuare clasa Parcurs ce ar fi putut avea și _set_, definit ca _private_ sau _internal_ de către codul client.

   (Anyway, cu _Reflection_ se pot găsi și seta și câmpurile sau proprietățile private.)

   O altă idee - poate mai bună în acest context, deși în general prefer să evit structurile - e să folosim _struct_ în loc de _class_ pentru tipul _Parcurs_: atunci acesta este tip valoare și fiind transmis pe stivă nu prin referință, degeaba modifică valorile clasa _Mașină_, că nu sunt regăsite modificările la nivelul clientului.