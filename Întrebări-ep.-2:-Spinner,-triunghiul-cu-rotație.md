1. **De ce nu au funcționat CenterX și CenterY aplicate elementului RotateTransform?**

   De fapt au funcționat, doar că acele proprietăți folosesc valori absolute pentru centrul de rotație, iar eu am setat 0.5,0.66, adică nici un punct distanță de origine. Iar RenderTransformOrigin lucrează cu valori relative, 0.5 indicând centrul.

2. **De ce n-am avut pe toată durata înregistrării conexiune Internet?**

   (Bună observație.) Pentru că am înregistrat în dormitor, unde ruterul necesita, se pare, un restart.

3. **De ce n-am înregistrat și partea în care am comis codul?**

   Nu am considerat necesar, fiind vorba de un singur commit per episod. Atunci când vor fi mai multe, le voi prezenta.

4. **De ce n-am fost mai atent la alegerea centrului de rotație al triunghiului?**

   Mi s-a părut puțin important în acest moment, scopul nostru fiind altul, nu realizarea jocului perfect.