This is how it should be used. 

```

public class MyCustomRow extends RowTemplate {
  public MyCustomRow(final ERow row) {
   super(row.with(
       new XsStyle(
                   new ForegroundColor(IndexedColors.GOLD.getIndex()),
                   new FillPattern(FillPatternType.SOLID_FOREGROUND)
               )
           ));
       }
}

```