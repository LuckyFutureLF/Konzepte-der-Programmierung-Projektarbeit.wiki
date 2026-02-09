laut Copilot
Zeichen ohne Leerzeichen: 7653
Wörter: 575

um das max aus dem Code herauszuholen habe ich für die Packages javax.swing.* ; java.awt.*; und java.awt.event.* statt die "aggregierte Klassen" aus der Library die einzelnen Klassen hinzugefügt.
-> somit etwa +170 Zeilen Code

diese Zeilen sind essentiell für die rounded Corners der existierenden & zukünftigen Buttons - das wurde von KI generiert, ich habe kp, was das alles bedeutet - aber es funktioniert (siehe Copilot Chat von Cat - WICHTIG)

//Rounded Corners für Buttons

    class FilledRoundedBorder extends AbstractBorder {
    private final int arc;
    private final Color fill;
    private final Color line;

    FilledRoundedBorder(int arc, Color fill, Color line) {
        this.arc  = arc;
        this.fill = fill;
        this.line = line;
    }

    public void paintBorder(Component c, Graphics g, int x, int y, int w, int h) {
        Graphics2D g2 = (Graphics2D) g.create();
        g2.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        Shape rr = new java.awt.geom.RoundRectangle2D.Double(
            x, y, w - 1, h - 1, arc, arc
        );

        g2.setColor(fill);
        g2.fill(rr);

        if (line != null) {
            g2.setColor(line);
            g2.draw(rr);
        }

        g2.dispose();
    }

Hintergrundbild ...Startbild v1.jpg muss noch geändert werden

Karten = einzelne Seiten, die aufeinanderliegen(?), wobei nur 1 Karte jeweils angezeigt wird - funktion "CardLayout" 
bisher 2 verschiedene kartenPanels vorhanden und implementiert
1. startseite mit Hintergrundbild + StartButton -> hintergrundJLabel, "START"
2. spielseite - bisher noch leer ->spielPanel, "SPIEL"

startButton auf der startseite funktioniert, durch das Drücken kommt man auf die c2 - das spielPanel, welches bis dato leer ist - weißer Hintergrund

hoover-design des startButtons wäre ein extra feature, welches man einbauen könnte, scheint aber ziemlich kompliziert zu sein. 
der Aufwand ist mir gerade nicht wert

nächsten Schritte: 
1. grobes Design für die Spielseite überlegen, 
(Buttons oder Menü für neues Spiel, Spielstand zurücksetzen, 
zurück auf das kartenPanel startseite);

2. spielbrett einbauen 3x3 oder 4x4?

3. kartenPanel für Spielregeln wäre auch eine option - bringt auch safe viele Zeilen Code --- maybe auf der Startseite irgendwo in der Ecke?


