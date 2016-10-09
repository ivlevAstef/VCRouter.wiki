# Смысл проекта:
Сделать такую библиотеку которая бы легко позволяла описывать переходы между viewcontroller-ами.
Чтобы была возможность использовать как с storyboard так и с обычными xib.

Также с помощью этой библиотеки должно быть легко осуществлять переходы между viewcontroller-ами. И придусмотрена возможность "создавать" viewcontroller с входными параметрами.

Все это должно работать как сторонний модуль, без необходимости наследования (исключение может составлять сам Router)

# Обдумывание синтаксиса

```Swift
class Router: VCRouter {
  init(fabrica: (UIViewController.Type) -> (UIViewController?)) {
    super.init(fabrica)

    ViewController1.push(ViewController2) // Segue<VC1, VC2, Type>
    .add(action: { vc, action in 
      vc.action1 = action 
    }, initializer: { vc, p1, p2 in 
      vc.value1 = p1
      vc.value2 = p2
    })
  }
}
```
```Swift
let segue1: Segue<VC1, VC2, Type> = UIViewController.push(UIViewController)
let segue1_1 = UIViewController.pop()
let segue1_2 = UIViewController.popTo(UIViewController)

let segue2 = UIViewController.present(UIViewController)
let segue2_1 = UIViewController.dismiss()

let segue3 = UIViewController.show(UIViewController)
let segue4 = UIViewController.showDetails(UIViewController)

let segue5 = UIViewController.showContent(UIViewController)
let segue6 = UIViewController.addContent(UIViewController)

addAction(SegueAction(For: seque1, setup: {vc, action in vc.action1 = action}, call: { vc in vc.setup() })
addAction(SegueAction<Int, String>(For: seque2, setup: {vc, action in vc.action2 = action}, call: { vc, p1, p2 in vc.setup(p1, p2: p2) })
addAction(SegueAction(For: seque3, setup: {vc, action in vc.action3 = action})
```

```Swift
class UIViewController: UIViewController {
  var action1: SegueAction!
  var action2: SegueAction<Int, String>!

  func setup() {
  }

  func click() {
    action1.perform()
    action2.perform(10, "text")
  }
}
```


# Обдумывание синтаксиса2

```Swift
public protocol VCFabric {
  func newBy(type: UIViewController.Type) -> UIViewController?
}

public final class VCFabricByMethod: VCFabric {
  init(byMethod method: (UIViewController.Type) -> (UIViewController?))
  ...
}

public final class VCRouter {
  init(fabric: VCFabric, navigation: UINagivationController) // потом изучение и использование других
  push() -> VCPushSegue0
}

public protocol VCSegue0 {
  func perform()
}

public final class VCAction0 {
  init(segue: VCSegue0)
  func perform()
}

public class VCPushSegueBase {
}

public final class VCPushSegue0: VCPushSegueBase, VCSegue0 {
  public func from<VC: UIViewController>(_ vc: VC.Type, _ injector: (vc: VC, action: VCAction0) -> ()) -> VCPushSegue0
  public func to<VC: UIViewController>(_ vc: VC.Type, _ initializer: ((vc: VC) -> ())? = nil) -> VCPushSegue0
}

public extension VCRouter {
  push<Arg1>(withParams: Arg1.Type) -> VCPushSegue1<Arg1>
  push<Arg1, Arg2>(withParams: Arg1.Type, Arg2.Type) -> VCPushSegue2<Arg1, Arg2>
}


/// Usage:

public class YourRouter: VCRouter {
  func setup() {
    push()
      .from(VC1.self) { vc, action in vc.action = action }
      .to(VC2.self)
    
    pop()
     .from(VC1.self) { vc, action in vc.action = action }
     //to?

    context(withParams: Int.self)
     .on(VC1.self) { vc, action in vc.action = action }
     .set(VC2.self) { vc, p2 in vc.param = p1 }
     // add

    //+ show, on, to
  }
}
```