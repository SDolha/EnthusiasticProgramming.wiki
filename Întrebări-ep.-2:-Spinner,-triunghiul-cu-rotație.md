1. **De ce nu au funcționat _CenterX_ și _CenterY_ aplicate elementului _RotateTransform_?**

   De fapt au funcționat, doar că acele proprietăți folosesc valori absolute pentru centrul de rotație, iar eu am setat _0.5,0.66_, adică nici un punct distanță de origine. Iar _RenderTransformOrigin_ lucrează cu valori relative, _0.5_ indicând centrul.

2. **De ce n-am fost mai atent la alegerea centrului de rotație al triunghiului?**

   Mi s-a părut puțin important în acest moment, scopul nostru fiind altul, nu realizarea jocului perfect.

3. **OK, dar de ce n-am setat o margine în partea de jos a triunghiului, așa încât la rotația la rendering să nu se depășească limita ferestrei?**

   Cam la fel ca mai sus. Dar ideea e bună, o margine rezolvă problema. E nevoie de acea margine pentru că centrul de rotație este mai jos față de centrul dreptunghiului circumscris. Am rezolvat în branch-ul [Ep2.extras](http://GitHub.com/SDolha/EnthusiasticProgramming/tree/Ep2.extras/Ep2.Spinner).

4. **De ce n-am înregistrat și partea în care am comis codul?**

   Nu am considerat necesar, fiind vorba de un singur commit per episod. Atunci când vor fi mai multe, le voi prezenta.

5. **De ce n-am avut pe toată durata înregistrării conexiune Internet?**

   (Bună observație.) Pentru că am înregistrat în dormitor, unde ruterul necesita, se pare, un restart. :-)

6. **De ce sacadează rotația?**

   De fapt, nu sacadează - luați codul, build-uiți-l, rulați-l și vedeți. Doar că am înregistrat 4K (deși apoi am convertit la Full HD), iar scrierea frame-urilor durează mult așa, chiar și pe SSD.

7. **Trebuie să știm geometrie ca să putem programa?**

   Doar dacă desenăm și animăm forme geometrice pe ecran.