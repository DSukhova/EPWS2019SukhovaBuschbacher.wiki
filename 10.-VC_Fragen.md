## Wo und wie werden visuelle Daten erzeugt oder algorithmisch verarbeitet?
Visuelle Daten werden in Unity erzeugt. Die visuelle Repräsentation der Positionsdaten der Simulationsobjekte dient der Übersichtlichkeit. Die Daten werden mit der fortlaufenden Simulation erzeugt und beziehen sich auf Bewegung, Gruppenverhalten der Agenten, sowie genutzte Routen oder werden aus dem Ablauf der Simulation bezogen und visuell repräsentiert.
## Was ist das Nutzungsproblem, das mit und in dem Projekt adressiert werden soll?
Das zentrale Nutzungsproblem beschreibt die Modellierung des Agentenverhaltens. In den meisten Evakuierungssimulationen wird das Verhalten von invaliden Personen und Kindern nicht miteinbezogen. 
Welche Entwicklungsziele werden mit dem Projekt für das System angestrebt?

## Wie soll methodisch im Projekt vorgegangen werden?
Die Entwicklung einer Simulationssoftware kann iterativ durchgeführt werden. Es erfolgt erst eine Recherche und Analyse der Domäne, woraus relevante Algorithmen und Methoden extrahiert werden können, welche bei der Modellierung helfen. 
Nach der Analyse erarbeitet man einen groben Entwurf für die Simulation und entscheidet sich für wichtige Eigenschaften (diskret oder kontinuierlich, Agentenbasiert, Zelluläre Automaten etc.), welche eine Basis für unterschiedliche Konzepte bilden. Die Entscheidung hängt von konkreten Kriterien und Zielen der Anwendung ab.
Das System besteht aus verschiedenen Komponenten, dessen Funktion die Abbildung eines einfacheren Modells der Realität darstellt. Das System besteht aus den Agenten, der Umgebung und einem User-Interface um die Simulation zu steuern. 
1.	Das Agentenverhalten / Das Navigationsverhalten der Agenten spielt in der Simulation eine zentrale Rolle. Aus der Bewegung sollten nach jedem Abschluss einer Evakuierungssituation in der Simulation relevante Daten extrahiert werden können, um das eigentliche Nutzungsziel des Benutzers zu erreichen. Aus diesem Grund wird die Bewegung der Agenten auf einer simplen Umgebung zuerst implementiert.

2.	Die korrekte Modellierung der Umgebung wird als nächstes angegangen. Neben Hindernissen braucht die Gebäudeumgebung weitere Elemente (Türen, Treppen). Auf diese sollten die Agenten entsprechend reagieren und interagieren

3.	Das User-Interface ist keine Kernfunktion der Anwendung, aber dennoch sehr wichtig für die Benutzerfreundlichkeit und somit auch für die MCI-Nebenperspektive. Der Benutzer kann wichtige Parameter für den Ausgang der Simulation verändern und

## Wie werden die Haupt- und Nebenperspektive in EINEM Projekt systematisch und strukturiert berücksichtigt? (Begründung und kritische Diskussion der Alternativen notwendig)
.
## Welche Bibliotheken und Frameworks sind geeignet, das erforderliche System umzusetzen? (Begründung und kritische Diskussion der Alternativen notwendig)
Die Umsetzung des Systems benötigt eine visuelle Darstellung der Simulationskomponenten. Die Entwicklungsumgebung Unity enthält viele Bibliotheken und Funktionen, welche für das System essentiell sind. (Diskussion und Alternativen vervollständigen) 
## Aus welchen Komponenten besteht das System und welche Interaktion findet zwischen den Komponenten statt?
Das System besteht aus Agenten, Umgebungsobjekten, Umgebung und User-Interface. Die Agenten der Simulation interagieren mit den Umgebungsobjekten, welche Teil der Umgebung sind. Durch das User-Interface lassen sich Parameter für Agenten und Umgebungsobjekte sowie die Umgebung anpassen. 
## Welche Funktionalitäten bzw. Interaktionen sind wesentlich, um den Kern des Systems demonstrieren zu können?
Die wesentliche Funktion der Evakuierungssimulation ist die Navigation der Agenten (Agentenverhalten). Die Agenten interagieren mit der Umgebung und bewegen sich auf ein Ziel zu, um relevante Daten erfassen zu können.
Wurden interessante Algorithmen verwendet? Wurden Alternativen abgewägt?

## Welche Prototypen wurden entwickelt? Was zeichnet die verschiedenen Prototypen-Alternativen aus und wie wurde eine Synthese der Alternativen erreicht?
## Welchen Erfüllungsgrad der Entwicklungsziele weisen die finalen Designlösungen auf?
## Welche Konsequenzen ergeben sich daraus für weitere Schritte/Iterationen?
