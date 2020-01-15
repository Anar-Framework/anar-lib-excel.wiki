This is how you can use it:


```
   new XsWorkbook(
         new XsSheet(
                 new XsRow().with(new TextCells("name", "email"))
            )
     )).saveTo("Test.xlsx");

```