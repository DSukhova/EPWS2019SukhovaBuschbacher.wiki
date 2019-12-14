# **Proof of Concept**

 ## **Risiken**
 * Die Modellierung des Verhaltens der Agenten ist nicht präzise genug, um relevante Daten zu erfassen.
 * Die Modellierung des Verhaltens von invaliden Personen und Kindern ist zu schwer zu implementieren.
 * Die Darstellung der Statistiken der Simulation ist zu aufwändig oder unübersichtlich darzustellen.
 * Die Interaktion (Kollision) zwischen den Agenten unter sich sowie Interaktion zwischen Agenten und Umgebung ist fehlerbehaftet.
 * Durch eine inkorrekte Simulation kommt es zu fehlerhaften Planungen.
 * Die Auslastung der Simulation ist zu hoch (Zeit- oder Speicherbedarf).

## **Fail-Kriterien**
 * Die Anwendung wird durch bestimmte Wertebereiche von Parametern überladen (Anzahl an Personen, Umgebung etc.).
 * Die Wegfindung ist in bestimmten Fällen nicht gewährleistet (Sackgassen, fehlende Wege)
 * Die verwendeten Algorithmen haben eine schlechte Zeit-/ Platzkomplexität. 

## **Exit-Kriterien**
 * Die Anwendung ermittelt relevante Daten aus der Simulation und präsentiert diese benutzerfreundlich.
 * Es können relevante Parameter problemlos geändert werden, um andere Daten zu ermitteln.

## **Fallback**
 Die Modellierung wird vereinfacht:
     =>	 Wenn möglich werden komplexe Algorithmen optimiert oder es wird auf andere Methoden ausgewichen
 
## **Alleinstellungsmerkmale**
 * Die Anwendung simuliert invalide Personen und Kinder.
 * Die Anwendung ist benutzerfreundlich gestaltet.


## **Technische/Architekturelle Spezifikationen**
 * Die Anwendung verwendet die Entwicklungsplattform Unity.
 * Für die Navigation der Agenten werden möglichst effiziente Wegfindungsalgorithmen verwendet.
 * Es werden Hindernisse, Agenten und Ziele modelliert.
 * Agenten, Ziele und Hindernisse können durch den Benutzer gezielt gesetzt werden.
 * Parameter können durch den Benutzer angepasst werden.
 * Die Wegfindung der Agenten wird durch Hindernisse, andere Agenten und die Position des Ziels beeinflusst.
 * Die Umgebung ist ein diskretes Gitter aus Zellen.
 