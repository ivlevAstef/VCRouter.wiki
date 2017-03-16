На этот раз пойдем по принципу упрощения.
ViewController содержит функцию (через extension) которая выдает экземпляр роутера.
Там как роутер дженерик, то мы можем локализовать видимость функций.

Итог - у каждого ViewController свой набор функций, которые выделены в отдельный класс, который можно объявить гденибудь в другом месте...

на самом деле, вообще можно extension для каждого VC делать с набором функций и не парить мозги, хотя тут могут возникнуть проблемы с нужностью общих объектов.

![genericmagic](https://cloud.githubusercontent.com/assets/5517599/23225030/1175d7fc-f963-11e6-8c68-48087de4e736.png)


Теперь ближе к жизни:

Требования:
1) Хранить родителя
2) Возможность иметь тег: по нажатию на разные кнопки переходим на один и тотже экран, но отображаем его слегка по разному, и можем иметь разные переходы позже. Соответственно при переходе мы можем указать тег. Теги - это enum.
3) Легкое описание базы: push, present, context, pop, dismiss, popTo,.... И подумать над тем как лучше переносить NavigationBar
4) Передача параметров
5) Расширяемость... Пока тут загвоска

```
/// Использование
final class VC1: UIViewController, HasSegues {
	func clickButton() {
		segues.showVC2()
	}
	func clickButton2() {
		segues.showVC2(tag: .t1)
	}
	func clickButton3() {
		segues.showVC3(data)
	}
}

enum VC2Tag {
	case t1
	case t2
}
final class VC2: UIViewController, HasSeguesWithTags {
	var tag: VC2Tag?
}

/// Библиотека

public protocol HasSeguesWithTags: HasSegues {
	associatedtype Tag
	var tag: Tag? { get }
}

public protocol HasSegues {
	var segues: Segues<Self> { get }
}

extension HasSegues {
	var segues: Segues<Self> {
		return Segues<Self>()
	}
}

public class Segues<From> {
// Тут хранятся различные методы и переменные для упрощения жизни.
// 
}

/// Объявление перемещение
extension Segues where From: VC1 {
	func showVC2(tag: VC2Tag? = nil) {
		let new = VC2()
		new.tag = tag
		...
	}

	func showVC3() {
		let new = VC3()
		...
	}
}
```


