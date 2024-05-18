# Класс: `RTFConverter`

## Описание
`RTFConverter` - это статический класс, который предоставляет методы для конвертации текста из формата RTF (Rich Text Format) в обычный текст.

## Публичные методы

### `ConvertRtfToPlainText(string rtfText)`

```csharp
public static string ConvertRtfToPlainText(string rtfText)
{
    // Создаем RichTextBox для загрузки RTF текста
    RichTextBox richTextBox = new RichTextBox();
    richTextBox.Rtf = rtfText;
    // Возвращаем обычный текст из RichTextBox
    return richTextBox.Text;
}
