此篇介绍如何处理[UIControlEvents](https://developer.apple.com/documentation/uikit/uicontrolevents)

## 1. 示例：处理Button点击

```swift
class ControlEventVC: UIViewController {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        view.backgroundColor = .white

        self.hostElement {
            Button(.title <- "Tap Me", .textColor <- .blue, .touchDown <- #selector(self.onTapButton))
        }
    }

    @objc func onTapButton() {
        // do somthing
    }
}
```

* 创建一个只有一个按钮的界面
* 关联`UIControlEvents.touchDown`和`onTapButton `方法。（`.touchDown <- #selector(self.onTapButton)`）
* 也可以写成`.touchDown <- "onTapButton"`。
* `onTapButton`支持的签名
```swift
@objc func onTapButton()
@objc func onTapButton(sender: UIButton)
@objc func onTapButton(sender: UIButton, forEvent event: UIEvent)
```

## 2. 事件上下文(context)
上例中，我们只为事件指定了`Selector`，并没有指定在哪个对象上调用`Selector `。[DeclareLayoutSwift](https://github.com/huangzhouhong/DeclareLayoutSwift)会使用上下文（`context`）作为调用目标。
`self.hostElement`将当前ViewController设为根元素（本例中是`Button`）的上下文。
如果元素**没有**设置上下文，则会向上查找

### 2.1 上下文示例1
```swift
class ControlEventVC: UIViewController {
...
        self.hostElement {
            StackPanel {
                [TextField(),
                 Button(.touchDown <- "onTapButton"`)]
            }
        }
...
```
`StackPanel`、`TextField`、`Button`的上下文均为当前VC，即事件响应都发送到当前VC。

### 2.2 上下文示例2
```swift
class ControlEventVC: UIViewController {
...
        self.hostElement {
            StackPanel { //①
                [StackPanel(.dataContext <- xxx) { //②
                    [Button()] //③
                },
                 TextField()] //④
            }
        }
...
```
①和④上下文为当前VC，②和③指定为`xxx`
