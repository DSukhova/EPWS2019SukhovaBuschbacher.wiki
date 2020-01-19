## Lokomotionsebene

Die Lokomotionsebene wird abgebildet, indem für jede einzelne Zelle (Cell) die Summe aus Hindernispotential, Zielpotential und Personenpotential gebildet wird. Dieser Wert wird als Reisekosten für die Agenten der Simulation bezeichnet. Der Agent bewegt sich in der Lokomotionsebene immer auf die Nachbarzellen mit dem geringsten Reisekosten.

Das Zielpotential wird gebildet indem allen Zellen mittels Fast Marching Method eine Reisezeit zugewiesen wird. Die Fast Marching Method breitet sich wie eine Welle aus und wird durch Hindernisse (auch Agenten) verlangsamt. (Weitere Details im Code: Cell_Map.flood_Fill)

## Taktische Ebene

Für jedes Hindernisecke in der Simulation werden Knoten erzeugt, welche sich in einem diagonalen Abstand auf einer Zelle zu den jeweiligen Ecken befinden. So entstehen Wege um die Hindernisse herum. Damit ein effizienterer Ablauf der Simulation stattfinden kann, werden die Knoten nach bestimmten Faktoren zusammengefasst. Ist ein Knoten in vorgegebener Distanz zu einem Nachbarknoten, werden diese beiden Knoten unter einem neuen Knoten zusammengefasst, vorausgesetzt der neue Knoten hat dieselben Kanten (Also hat die gleiche Sichtverbindung zu Nachbarknoten) wie die beiden Alten Knoten.

Sind Alle Knoten erzeugt und zusammengefasst, kann ein Graph erstellt werden. Der Graph beinhaltet alle Knoten und Kanten der Szene. Die Kanten werden gebildet indem zunächst ein beliebiger Knoten und sein nächster Nachbar ausgewählt werden.
Knoten k und n werden als Kante abgespeichert. Aus dem Knoten k und Knoten n wird ein dreieckiger Suchbereich mit Winkel Alpha definiert. Werden jetzt neue Nachbarn von k betrachtet, dürfen diese nicht in den zuvor definierten Suchbereichen liegen um als Kante abgespeichert zu werden.
So wird gewährleistet, dass redundante Kanten aus Knoten, welche zu nahe bei einander liegen, erzeugt werden.

Der Suchbereich wird durch einen Winkel Alpha definiert, welcher durch einen weiteren Algorithmus optimiert werden kann.  
In diesem wird der Winkel Alpha um einen bestimmten Wert vergrößert, wenn bei der Grapherzeugung das Ziel von der Quelle aus nicht erreichbar ist. Ist das Ziel erreichbar wird der Winkel um einen Wert verkleinert. Dies geschieht so lange, bis man ein gewünschtes Kriterium erfüllt hat (z.B: Alpha in einem gewissen Bereich).

## Kopplung der Taktischen und Lokomotionsebene
  