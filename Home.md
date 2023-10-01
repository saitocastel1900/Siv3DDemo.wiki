- 基本的な型以外は、参照渡しで渡す  
```
# include <Siv3D.hpp> // Siv3D v0.6.12

void Button(const Rect rect, const Font& font, const String& text)
{
	if (rect.mouseOver())
	{
		Cursor::RequestStyle(CursorStyle::Hand);
	}

	rect.draw(ColorF{ 0.3, 0.7, 1.0 });

	font(text).drawAt(40, (rect.x + rect.w / 2), (rect.y + rect.h / 2));
}

void Main()
{
	const Font font{ FontMethod::MSDF, 48, Typeface::Bold };

	while (System::Update())
	{
		Button(Rect{ 250, 400, 300, 80 }, font, U"最初から");
	}
}
```  