```

            final String name = "TimesNewRoman";
            final short height = 11;
            final short color = 128;
            final short offset = 0;
            final int ansi = 0;
            final CellStyle style = wbook.createCellStyle();
            new FontStyle()
                .withName(name)
                .withHeight(height)
                .withItalic()
                .withStrikeOut()
                .withColor(color)
                .withTypeOffset(offset)
                .withUnderline(FontUnderline.SINGLE.getByteValue())
                .withCharset(Font.ANSI_CHARSET)
                .withCharset(ansi)
                .withBold()
                .accept(style);
            final Font font = wbook.getFontAt(style.getFontIndex());

```