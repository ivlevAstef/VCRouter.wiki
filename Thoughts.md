# Смысл проекта:
Сделать такую библиотеку которая бы легко позволяла описывать переходы между viewcontroller-ами.
Чтобы была возможность использовать как с storyboard так и с обычными xib.

Также с помощью этой библиотеки должно быть легко осуществлять переходы между viewcontroller-ами. И придусмотрена возможность "создавать" viewcontroller с входными параметрами.

Все это должно работать как сторонний модуль, без необходимости наследования (исключение может составлять сам Router)

# Обдумывание синтаксиса

seque1 = UIViewController.push(UIViewController)
seque1_1 = UIViewController.pop()
seque1_2 = UIViewController.popTo(UIViewController)

seque2 = UIViewController.present(UIViewController)
seque2_1 = UIViewController.dismiss()

seque3 = UIViewController.show(UIViewController)
seque4 = UIViewController.showDetails(UIViewController)

seque5 = UIViewController.showContent(UIViewController)
seque6 = UIViewController.addContent(UIViewController)