## 功能
定义由列和行组成的灵活的网格区域。`Grid`是最灵活的布局容器，几乎所有的布局都可以通过它来实现。
使用`rows`定义行，`columns`定义列，行或列均为`Definition`枚举类型
`Definition`可分为三种：
* `Fixed`: 固定大小
* `Star`: 按比例分配
* `Auto`: 根据子元素自动计算

## 示例
### 1. 不设置`rows`和`columns`
此时`Grid`只有一个单元格，占据所有空间

```swift
            Grid {
                [Label(.text <- "no columns & rows", .vAlign <- .Top),
                 Image(.image <- "icon1", .vAlign <- .Center, .hAlign <- .Center)]
            }
```

![一个单元格](https://upload-images.jianshu.io/upload_images/6719795-6f69e7e6e4220ed8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 2. columns 示例
```swift
            Grid(.columns <- [.star(1), .auto]) {
                [Label(.text <- "This is a Message.This is a Message.This is a Message."),
                 Label(.text <- "下午 1:00", .gridColumnIndex <- 1,.textColor <- .red)]
            }
```

![columns 示例](https://upload-images.jianshu.io/upload_images/6719795-8f3beefece2482a1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* 第2列为Auto，即Label的文本宽度
* 第1列占据剩下的所有空间
* `.gridColumnIndex <- 1`将第2个`Label`放在第2列
* rows示例与这个例子基本一样

### 3. 同时使用rows和columns
```swift
            Grid(.rows <- [.auto, .auto, .auto], .columns <- [.auto, .star(1)]) {
                [Label(.text <- "First"),
                 Label(.text <- "Middle", .gridRowIndex <- 1),
                 Label(.text <- "Last", .gridRowIndex <- 2),
                 TextField(.margin <- Insets(8), .gridColumnIndex <- 1, .bgColor <- .gray),
                 TextField(.margin <- Insets(8), .gridRowIndex <- 1, .gridColumnIndex <- 1, .bgColor <- .gray),
                 TextField(.margin <- Insets(8), .gridRowIndex <- 2, .gridColumnIndex <- 1, .bgColor <- .gray)]
            }
```

![同时使用rows和columns](https://upload-images.jianshu.io/upload_images/6719795-aa2b1e37791e59f8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 4. 按1:2分配水平空间
```swift
            Grid(.columns <- [.star(1), .star(2)]) {
                [Image(.image <- #imageLiteral(resourceName: "icon1"), .vAlign <- .Center),
                 Image(.image <- #imageLiteral(resourceName: "icon1"), .gridColumnIndex <- 1, .vAlign <- .Center)]
            }
```

![按1:2分配水平空间](https://upload-images.jianshu.io/upload_images/6719795-607985cd1a06b7ce.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* `#imageLiteral(resourceName: "icon1")`可以写成`"icon1"`，效果一样
* `.vAlign <- .Center`并不是必须的，但竖直方向会拉伸，与`StackPanel`一样，默认的对齐方式是拉伸适应容器