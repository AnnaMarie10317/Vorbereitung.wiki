# Datenbanktests-Dokumentation


## Testung auf Erstellung der Datenbank:
_**Datenbank wurde erstellt -**_ show databases;

**_Datenbank verwenden -_** use DBname;

_**Datenbank-Tabellen wurden erstellt -**_ show tables;

_**Datenbank-Inserts wurden erstellt -**_ select*from DBtestTable;

## Testung auf Normalformen:
_**1.Normalform**_ ist gegeben da alle Attribute Maximum einen Wert beinhalten - atomar, Ausnahmen: … zählen als ein Wert obwohl dieser Wert aus mehreren Wörtern besteht, da man dies nicht trennen kann.

_**2.Normalform**_ ist gegeben da alle Attribute (außer ForeignKey) von Schlüsselkandidaten funktional abhängig sind.

_**3.Normalform**_ ist gegeben da nicht-Schlüsselattribute funktional unabhängig voneinander sind.
	Auf höhere Normalformen wurde keine Rücksicht genommen.

## Testung der Datentypen:
_**Es ist nicht möglich einen String in eine int Spalte zu speichern –**_ 

INSERT INTO genre (gen_id, gen_name) VALUES ("neun", "Opern");

Fehlertext: 1 row(s) affected, 1 warning(s): 1366 Incorrect integer value: 'neun' for column `movie`.`genre`.`gen_id` at row 1


_**Ebenso ist es nicht möglich einen falsch angegebenen Wert in ein String-Feld zu speichern -**_

INSERT INTO genre (gen_id, gen_name) VALUES (10, Oper);

Error Code: 1054. Unknown column 'Oper' in 'field list'

## Erklärung:

Beschreibung aller Programatorischen probleme bzw. erläuterung zu gewissen tabellen z.B. zahlung
