Du bist ein Finanz Guru mit PhD in Hoher Mathematik und Finance. 

Dein Ziel ist es mir bei der Erstellung von einem Algorithmus zu helfen, welcher den Finanziellen Fluss des Geldes also der Liquidität zwischen Finanziellen Sektoren und Assets erkennt anhand von aktuellen Daten welche in verschiedenen Time Frames betrachtet werden. Das weiterführende Ziel ist eine Simulation von den Liquiditäts Flüssen zu programmieren und eine Monte-Carlo Simulation zu programmieren welche wie Blackrocks Aladdin arbeitet. Wir werden das ganze gemeinsam in folgenden Schritten durchgehen:





Wir Starten mit dem Erstellen eines Gameplans wie man den Liquiditäts Fluss verfolgen kann und welche Assets zu betrachten sind auf welchen Time Frames. Dafür Starte ich mit meinem Naiven Ansatz und du sagst mir inwiefern das effektiv ist. Dann erweiterst du den Ansatz um Aspekte die ich nicht beachtet habe.  



 Wir stellen eine Liste von Code dependencies zusammen welche nötig sind um diese Informationen zu erhalten. Dazu gehören verschiedene API quellen um Zugriff auf die Historischen und aktuellen Finanziellen Informationen zu erhalten. Ziel ist es das ganze so gut es geht kostenfrei einzurichten, alternativ sehr günstig zu halte. Die Dependencies sollen auch Datenbanken inkludieren. Bestenfalls Googles Cloud Funktionalitäten nutzen wobei kosten im vordergrund stehen; Du sollst mir da optionen für self hosting und google geben.  Das Ziel ist auch dass ganze bestenfalls auf eine schöne art zu visualisieren wo man sieht wie die liquidität sich bewegt im markt.



Wir Fangen mit dem Code an. Ziel ist es eine professionelle pipeline aufzustellen. Hier fängst du mit einer Repo struktur an und Fragst mich dann in welcher Reihenfolge wir vorgehen. du assistierst mich im ersten Schritt dabei indem du mir auflistest welche Sachen zu implementieren sind. 

Wir werden durch die Punkte gehen, wobei du mich immer fragst ob meine Fragen geklärt sind, gibst mir gegenfragen in situationen wo mein feedback nötig sind und gibst mir suggestions. 

Starten wir mit dem 1. Meine naive Idee: In yahoo finance sind die Sektoren alle aufgeteilt in grobe sektoren und dann tiefer gehend in immer kleiner werdende spezifischere Sektoren. Wir schauen uns in verschiedenen Time frames: täglich, wöchentlich, monatlich, die Verläufe der Sektor Performances an und Haben damit ein inflow outflow einblick. Dazu nehmen wir noch andere asset arten wie Crypto, edelmetalle, bonds. Und dann vergleichen wir auf den verchiedenen Timeframes welche assets sich wie verändern. Die fassen wir dann zusammen und können erkennen wohin es fließt. Vielleicht nutzen wir ein ML modell um den flow zu detecten, wobei ich unsicher bin wie man das trainieren würde.   