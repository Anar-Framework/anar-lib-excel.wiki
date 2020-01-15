## Custom styles
You can create custom cells/rows/sheets:
```java
new XsWorkbook(
    new XsSheet(
        new MyCustomRow("Badar", "Hashimi", "ID:1234"),
        new MyCustomRow("Jabbar", "Hashimi", "ID:5678")
    )
).saveTo("Test.xlsx");

```