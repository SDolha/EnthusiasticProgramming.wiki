# Întrebări / Ep. 2: Spinner - triunghiul cu rotație

În urma înregistrării episodului au apărut următoarele întrebări:

## 1. De ce nu au funcționat CenterX și CenterY aplicate elementului RotateTransform?
De fapt au funcționat, doar că acele proprietăți folosesc valori absolute pentru centrul de rotație, iar eu am setat 0.5,0.66, adică nici un punct distanță de origine. Iar RenderTransformOrigin lucrează cu valori relative, 0.5 indicând centrul.