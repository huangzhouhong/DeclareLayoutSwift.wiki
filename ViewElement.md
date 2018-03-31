## 功能
提供布局容器与`UIView`实例互操作。`view`属性是`UIView`实例。
别名：
```swift
public typealias Label = ViewElement<UILabel>
public typealias Button = ViewElement<UIButton>
public typealias TextField = ViewElement<UITextField>
public typealias View = ViewElement<UIView>
public typealias PageControl = ViewElement<UIPageControl>
```

子类
* `Image` 继承自`ViewElement<UIImageView>`
* `Table` 继承自`ViewElement<UITableView>`
* `Items` 继承自`ViewElement<UICollectionView>`
* `Pages` 实现分页滚动