It is possible to create a custom style for sheets. 

```
  public class MyCustomStyle extends StyleTemplate {
       public MyCustomStyle(final Style style) {
           super(style
                   .with(
                       new ForegroundColor(IndexedColors.GOLD.getIndex()
                   )
                   .with(
                       new FillPattern(FillPatternType.SOLID_FOREGROUND)
               )
           ));
       }
   }
```