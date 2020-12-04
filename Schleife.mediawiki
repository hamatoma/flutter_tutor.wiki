= Links =

* [[Deutscher Lehrgang]]
* [[Variable]]


= Aufgabe =

Berechne die Summe der ganzen Zahlen von 1 bis 10.

Der erste Ansatz:

<pre>void main() {
  print(1+2+3+4+5+6+7+8+9+10);
}
</pre>
Das funktioniert prinzipiell, ist aber sehr langweilig, hier alle Zahlen bis 10 aufzuzählen und wird zur Herkulesaufgabe, 
wenn die Zahlen von 1 bis 1000 addiert werden sollen.

= Die gezählte Schleife (for-Schleife) =

Das geht mit einer sogenannten Zählschleife viel eleganter:

<pre>void main() {
  var sum = 0;
  for (var count=1; count <= 10; count++){
    sum += count;
  }
  print("Summe: $sum");
}
</pre>

* Die Summe bekommt den Wert 0.
* '''for''' leitet eine Anweisung ein, die aus 3 Teilen in der Klammer und einem Rumpf zwischen '{' und '}' besteht:
** Die Initialisierung: <code>var count=1;</code>
** Eine Bedingung, ob die Bearbeitung fortgesetzt werden soll: <code>count <= 10;</code>
** Eine Fortschalt-Anweisung: <code>count++;</code>
** Der Rumpf wird bei jedem Schleifendurchlauf ausgeführt: <code>sum += count;</code> Dabei gilt: <code>sum += count;</code> ist einfach eine Abkürzung für <code>sum = sum + count;</code>: Es wird also der Wert von sum um count erhöht.

Das Programm läuft so ab:
* Es wird die Initialisierung einmalig ausgeführt: <code>var count=1;</code>
* Dann wird die Bedingung geprüft: trifft sie zu, wird der Schleifenrumpf ausgeführt. sum = sum + count, count hat den Wert 1, also hat sum dann den Wert 1.
* Danach wird die Fortschaltung erledigt: <code>count++</code> ist einfach eine Abkürzung für <code>count = count + 1;</code>
* Jetzt hat die Variable count den Wert 2.
* Wieder wird die Bedingung geprüft: count ist kleiner als 10, also wird wieder der Schleifenrumpf ausgeführt, sum bekommt den Wert 1+2, also 3.
* Dann wird die Bedingung geprüft: count ist immer noch kleiner als 10, also wieder Schleifenrump und Fortschaltung und so weiter.
* Erst wenn die Variable den Wert von 11 erreicht hat, wird die Bedingung count <= 10 nicht mehr erfüllt. Die Schleife hat das Ende erreicht.

Wir schauen uns das nochmal an:

<pre>void main() {
  var sum = 0;
  for (var count=1; count <= 10; count++){
    print("vorher: sum: $sum count: $count");
    sum += count;
    print("nachher: sum: $sum");
  }
  print("Summe: $sum");
}
</pre>
* Man sieht, wie sich der Wert von count in jedem Schleifendurchlauf um 1 erhöht (wegen der Fortschaltung), und die Summe um diesen erhöhten Wert (wegen des Schleifenrumpfes).

Und hier nochmal mit geänderter Bedingung, damit die ersten 100 ganzen positiven Zahlen summiert werden:
<pre>void main() {
  var sum = 0;
  for (var count=1; count <= 100; count++){
    sum += count;
  }
  print("Summe: $sum");
}
</pre>

= Die abweisende Schleife (while-Schleife) =

== Aufgabe ==

Bestimme, wieviel der ersten positiven Zahlen summiert werden müssen, damit die Summe kleiner 100 ist.

<pre>void main() {
  var sum = 0;
  var count = 1;
  while(sum < 100){
    sum += count;
    count++;
  }
  print("Summe: $sum zähler: $count");
}
</pre>
* Die '''while-Anweisung''' besteht aus dem Schlüsselwort while, einer Bedingung in runden Klammern und einem Schleifenrumpf zwischen geschweiften Klammern.
* Es wird die Bedingung geprüft: trifft diese zu, wird der Schleifenrumpf ausgeführt.
* Wieder wird die Bedingung geprüft und so weiter.
* Wenn die Bedingung nicht zutrifft, bricht die Schleife ab.

Im Einzelnen passiert hier:

* sum hat den Wert 0, count den Wert 1.
* Bedingung ist erfüllt, da sum (mit Wert 0) kleiner als 100
* Der Rumpf wird ausgeführt, sum bekommt den Wert 1, count den Wert 2
* Bedingung ist erfüllt, da sum (mit Wert 1) kleiner als 100 ist
* Wieder Ausführen des Rumpfes, sum bekommt den Wert 3, count den Wert 3
* und so weiter, bis sum den Wert 105 bekommt: dann ist die Bedingung sum < 100 nicht mehr erfüllt, die Schleife bricht ab.
* Die Anweisung nach der Schleife wird ausgeführt: <code>print("Summe: $sum zähler: $count");</code>

== Aufgaben ==

* Wie oft muss man einen Wert beginnend mit 1 verdoppeln, bis der Wert 1000 übersteigt.
* Wiviel Jahre braucht man mit einem Zinssatz von 3%, bis das Kapital sich verdoppelt, wenn der Zins jährlich dem Kapital zugeschlagen wird
Tipp: Zinsformel: kapital = (1 + zinssatz/100.0) * kapital

= Die nicht abweisende Schleife (do-while-Schleife) =

Ziemlich ähnlich zur while-Schleife gibt es die do-while-Schleife: Der Unterschied ist, dass die Prüfung nach dem Schleifenrumpf stattfindet. Der Schleifenrump findet also mindestens einmal statt.

<pre>void main() {
  var sum = 0;
  var count = 1;
  do {
    sum += count;
    count++;
  } while (sum < 100);
  print("Summe: $sum zähler: $count");
}
</pre>

Hinweis: Es gibt noch eine weitere for-Schleife, die mit Containerinhalten funktioniert. Diese wird später besprochen.

