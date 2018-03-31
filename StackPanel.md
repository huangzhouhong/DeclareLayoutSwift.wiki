## 功能
将子元素排成一行或一列
## 示例
### 1. 排一列
```swift
            StackPanel {
                [Label(.text <- "Label1"),
                 Label(.text <- "Label2"),
                 Label(.text <- "Label3")]
            }
```

![排成一列](https://upload-images.jianshu.io/upload_images/6719795-e7acfc605e48db17.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* `StackPanel`默认是竖直方向，即排成一列
* 如不指定`Label`的高度，则自动计算
* 竖直方向的`StackPanel`，默认将子元素拉伸到铺满水平方向
### 2.排成一行
```swift
            StackPanel(.orientation <- .Horizontal) {
                [Label(.text <- "Label1"),
                 Label(.text <- "Label2"),
                 Label(.text <- "Label3")]
            }
```
![排成一行](https://upload-images.jianshu.io/upload_images/6719795-fc88eb363fdf524f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

* `.orientation <- .Horizontal`显式的地将`StackPanel`方向设为水平
* 如不指定`Label`的宽度，则自动计算
* 默认子元素是没有边距的
* 水平方向的`StackPanel`，默认将子元素拉伸到铺满竖直方向

### 3. 设置边距
```swift
            StackPanel(.orientation <- .Horizontal) {
                [Label(.text <- "Label1"),
                 Label(.text <- "Label2",.margin <- Insets(vertical: 0, horizontal: 20)),
                 Label(.text <- "Label3")]
            }
```
![设置边距](https://upload-images.jianshu.io/upload_images/6719795-215ac7363ceae5e9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

将第2个`Label`水平方向（即左、右）外边距设为20

### 4.对齐方式
水平对齐方式有：
* `Center`水平居中 
* `Left`左
* `Right`右
* `Stretch`水平方向拉伸到铺满容器（默认）

竖直对齐方式有：
* `Center`竖直居中 
* `Top`上
* `Bottom`下
* `Stretch`竖直方向拉伸到铺满容器（默认）

示例1、2、3均没有设置对齐方式，所以都是拉伸
#### 4.1 水平方向布局，子元素在竖直方向上的对齐方式
```swift
            StackPanel(.orientation <- .Horizontal) {
                [Label(.text <- "Top", .vAlign <- .Top, .bgColor <- .red),
                 Label(.text <- "Center", .vAlign <- .Center, .bgColor <- .red),
                 Label(.text <- "Bottom", .vAlign <- .Bottom, .bgColor <- .red),
                 Label(.text <- "Stretch", /* .vAlign <- .Stretch, */ .bgColor <- .red)]
            }
```
![子元素在竖直方向上的对齐方式](https://upload-images.jianshu.io/upload_images/6719795-6781d5e09c8df635.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

`.vAlign`是`verticalAlignment`的缩写

#### 4.2 竖直方向布局，子元素在水平方向上的对齐方式
```swift
            StackPanel{
                [Label(.text <- "Left", .hAlign <- .Left, .bgColor <- .red),
                 Label(.text <- "Center", .hAlign <- .Center, .bgColor <- .red),
                 Label(.text <- "Right", .hAlign <- .Right, .bgColor <- .red),
                 Label(.text <- "Stretch", /* .hAlign <- .Stretch, */ .bgColor <- .red)]
            }
```
![子元素在水平方向上的对齐方式](https://upload-images.jianshu.io/upload_images/6719795-b04ae1cb6b35a996.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

`.hAlign`是`horizontalAlignment`的缩写