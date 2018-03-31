## 功能
将空间分配为一样大小的单元格。使用`Grid`也可以实现`UniformGrid`的功能，但`UniformGrid`的功能更单一，性能更好，语法也更简单。

## 示例
```swift
            UniformGrid(columnCount: 3) {
                [
                    Label(.text <- "11111", .bgColor <- .red),
                    Label(.text <- "22222222222222222222222222", .bgColor <- .green),
                    Label(.text <- "33333333333333333333333333", .bgColor <- .blue),
                    Label(.text <- "44444444444444444444444444", .bgColor <- .yellow)
                ]
            }
```
![UniformGrid示例](https://upload-images.jianshu.io/upload_images/6719795-1f2330af47669f3c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

使用`columnCount`属性指定有多少列，子元素将按顺序排列