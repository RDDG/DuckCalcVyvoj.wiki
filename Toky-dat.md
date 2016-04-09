
***
### Z GUI DO DATA ###
v main se zavolá __GUI.vypis()__ který vrací string příkladu pro řešení. Následně se zavolá __Data.pridejPriklad(string)__, kde string je příklad. V __Data.pridejPriklad(string)__ se vytvoří nová instance třídy položka (obsahuje String priklad a long vysledek), vyplní se příklad a následně se uloží na konce arraylistu polozek. K tomuto arraylistu se přistupuje od posledního člena - primitivní zásobník
Celá programová konstrukce, co bude v main:
`Data.pridejPriklad(GUI.vypis());`
***
### Z DATA DO OPERATION A ZPED DO TADA ###

Aktuální stav je, že v arraylistu, kde jsou uloženy položky je na posledním místě příklad bez výsledku. Metoda __Data.pridejVysledek()__ ve spolupráci s __Operation.vyres(Data)__ provede vyřešení příkladu a jeho přidělení ke správnému výsledku na konec pole. __Operation.vyres(Data)__ očekává na svém vstupu celý objekt typu __data__ (objekt __data__ obsahuje celý arraylist + všechny metody, co jsou v něm naprogramovány). Třída operation bude naprogramována tak, že metoda __operation.vyres(Data)__ (zatím je typu long, možná bychom ji měli změnit na string kvůli vracení chybové hlášky) bude typu _public_ a bude představovat komunikační rozhraní. V ní se vytáhne ze vstupního objektu příklad `priklad=Data.vypisPosledniPriklad();` který se bude řešit. Pomocí switche a privátních metod se dojde k výsledku.
Celá programová konstrukce, co bude v main:
`Data.pridejVysledek(Operation.vyres(Data));`
***
### Z DATA DO GUI ###
V mainu se zavolá metoda __GUI.zobrazVysledek()__ které jako parametr bude předán výsledek typu long nebo string (dle domluvy). K předání výsledku bude využitá metoda __Data.vypisPosledniVysledek()__. Celá programová konstrukce v main:
`GUI.zobrazVysledek(Data.vypisPosledníVysledek());`
***