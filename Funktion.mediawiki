= Links =

** [[Dart-Eine Programmiersprache]]
** [[Variable]]
** [[Schleife]]
** [[Bedingte Anweisung (if und switch)]]
** [[Funktion]]

= Motivation =

Eine Grundregel der Programmierung lautet: sowenig komplex wie möglich: Teile die zu lösende Aufgabe in Teilschritte, so dass jeder Teilschritt übersichtlich wird.

Eine Möglichkeit zur Zerlegung bietet eine Funktion.

= Syntax =

''ergebnistyp'' ''name'' ( ''parameter-liste'' ) ''funktions-rumpf''
* oder
''ergebnistyp'' ''name'' ( ''parameter-liste'' ) => ''funktions-ergebnis'' ;

* Die Parameterliste ist entweder leer oder eine Aufzählung von Parametern: ''parameter-typ'' ''parameter-name''

= Beispiel 1: die main-Funktion =

Die main-Funktion haben wir ja schon kennengelernt: sie muss in jedem Dart-Programm vorhanden sein.

<pre>void main() {
  print('Hi');
}
</pre>
* Der Ergebnistyp der main-Funktion ist '''void''': das besagt, dass die Funktion kein Ergebnis hat.
* '''void''' ist ein besonderer Typ, der nur als Funktionsergebnis vorkommen kann.
* Die Parameterliste ist leer.

= Beispiel 2: die Steuerfunktion: Berechnung der Mehrwertsteuer.

<pre>double mehrwertSteuer(double nettoWert) => nettoWert * 0.19;
</pre>
* Ergebnistyp ist eine Kommazahl
* Der Name der Funktion ist "mehrwertSteuer".
* Es gibt einen Parameter namens nettoWert vom Typ Kommazahl.
* Das Ergebnis der Funktion ist die Formel <code>nettoWert * 0.19;

= Beispiel 3: die Verzinsungsfunktion: Berechnung des Kapitalwertes nach einem Jahr.

<pre>double verzinsung(double kaptital, double zinsfuss) => kapital * (1 + zinsfuss / 100.0);
</pre>
* Ergebnistyp ist eine Kommazahl
* Der Name der Funktion ist "verzinsung".
* Es gibt 2 Parameter namens kapital und zinsfuss, beide vom Typ Kommazahl.
* Das Ergebnis der Funktion ist die Zinsformel <code>kapital * (1 + zinsfuss / 100.0)</code>



<pre>double rate(
* 