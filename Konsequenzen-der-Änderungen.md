Mussten größere Refactorings/Reengineerings durchgeführt werden? Wie viel Zeit habt ihr fürs Verstehen, Implementieren, Diskutieren etc. benötigt? Wie habt ihr Erfahrung und Wissen ausgetauscht? Wie leicht oder schwer war es mit dem bestehenden System zu arbeiten? Was waren die größten Probleme mit vorhandenen Altsystemen/Bibliotheken/Frameworks? Wie habt ihr Probleme gelöst (Werkzeuge, Vorgehensweisen, etc.)?


- Refactoring/Reengineering
  - MessageTally muss einen Tree und keine List befüllen

- Anfängliche Schwierigkeiten
  - Output verstehen zu GC, Memory --> mit Expertenwissen von Tim dann aber klarer
  - Misserfolg: für erste User Story haben wir 3 Wochen gebraucht, da der vorhandene Code nicht gerade besonders durchsichtig ist (an dieser Stelle scheint der Gedanke von Self Explanatory Code aus SWA zumindest für uns als unerfahrene Softwareingenieure nicht aufzugehen, da eine High-Level Dokumentation, die z.B. diese ganze Builder-Hierarchie und die Specs erklärt, uns sicherlich weitergeholfen hätte und langwieriges Rumgerate/Rumprobiere vermieden hätte)
    - screenshot von debugger

- genaue Implementierungsdetails haben wir nicht groß diskutiert, wir waren froh, wenn eine Variante funktioniert hat
- Verstehen war z.T. schwierig, da beim Debuggen von Methoden z.B. im MorpihcToolBuilder das System nicht mehr lauffähig war (self halt in zentralen Build-Methoden etc.)

- großes Problem mit vorhandenen Altsystem/Bibliotheken/Frameworks: MorphicToolBuilder (triple dispatch oder was das da ist)
- Tools die dann zum Verständnis beigetragen haben: Debugger. Einfach self halt in TimeProfileBrowser spyOn: (Methode, die nach außen hin sichtbar gemacht wurde) und solange hinabsteigen durch die Methodenaufrufe, bis man dort ankommt, wo man hin will und was ändern will