# PanningGrid Class  
  
**Namespace:** RichCanvas  
  
**Assembly:** RichCanvas  
  
**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [DispatcherObject](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Threading.DispatcherObject) → [DependencyObject](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyObject) → [Visual](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Media.Visual) → [UIElement](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.UIElement) → [FrameworkElement](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.FrameworkElement) → [Panel](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Panel) → [Grid](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Grid) → [PanningGrid](PanningGrid)  
  
**Implements:** [IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo)  
  
**References:** [RichItemContainer](RichItemContainer)  
  
Grid defining scrolling functionalty  
  
```csharp  
public class PanningGrid : Grid, IScrollInfo  
```  
## Constructors  
  
### PanningGrid()  
  
```csharp  
public PanningGrid();  
```  
## Properties  
  
### BottomLimit  
  
Bottom limit of [PanningGrid.ScrollOwner](PanningGrid#scrollowner) viewport  
  
```csharp  
protected double BottomLimit { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### BottomOffset  
  
Negative Vertical offset of [PanningGrid.ScrollOwner](PanningGrid#scrollowner)  
  
```csharp  
protected double BottomOffset { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### CanHorizontallyScroll  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) member  
  
```csharp  
public virtual bool CanHorizontallyScroll { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### CanVerticallyScroll  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) member  
  
```csharp  
public virtual bool CanVerticallyScroll { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### ExtentHeight  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) member  
  
```csharp  
public virtual double ExtentHeight { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### ExtentWidth  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) member  
  
```csharp  
public virtual double ExtentWidth { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### HorizontalOffset  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) member  
  
```csharp  
public virtual double HorizontalOffset { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### LeftLimit  
  
Left limit of [PanningGrid.ScrollOwner](PanningGrid#scrollowner) viewport  
  
```csharp  
protected double LeftLimit { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### LeftOffset  
  
Positive Horizontal offset of [PanningGrid.ScrollOwner](PanningGrid#scrollowner)  
  
```csharp  
protected double LeftOffset { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### RightLimit  
  
Right limit of [PanningGrid.ScrollOwner](PanningGrid#scrollowner) viewport  
  
```csharp  
protected double RightLimit { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### RightOffset  
  
Negative Horizontal offset of [PanningGrid.ScrollOwner](PanningGrid#scrollowner)  
  
```csharp  
protected double RightOffset { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### ScrollOwner  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) member  
  
```csharp  
public virtual ScrollViewer ScrollOwner { get; set; }  
```  
**Property Value**  
  
[ScrollViewer](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.ScrollViewer)  
  
### TopLimit  
  
Top limit of [PanningGrid.ScrollOwner](PanningGrid#scrollowner) viewport  
  
```csharp  
protected double TopLimit { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### TopOffset  
  
Positive Vertical offset of [PanningGrid.ScrollOwner](PanningGrid#scrollowner)  
  
```csharp  
protected double TopOffset { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### VerticalOffset  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) member  
  
```csharp  
public virtual double VerticalOffset { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### ViewportHeight  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) member  
  
```csharp  
public virtual double ViewportHeight { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### ViewportWidth  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) member  
  
```csharp  
public virtual double ViewportWidth { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
## Methods  
  
### ArrangeOverride(Size)  
  
```csharp  
protected override Size ArrangeOverride(Size arrangeSize);  
```  
**Parameters**  
  
`arrangeSize` [Size](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Size)  
  
**Returns**  
  
[Size](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Size)  
  
### LineDown()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void LineDown();  
```  
### LineLeft()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void LineLeft();  
```  
### LineRight()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void LineRight();  
```  
### LineUp()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void LineUp();  
```  
### MakeVisible(Visual, Rect)  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method used when BringIntoView() is called on [RichItemContainer](RichItemContainer)  
  
```csharp  
public virtual Rect MakeVisible(Visual visual, Rect rectangle);  
```  
**Parameters**  
  
`visual` [Visual](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Media.Visual)  
  
`rectangle` [Rect](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Rect)  
  
**Returns**  
  
[Rect](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Rect)  
  
### MeasureOverride(Size)  
  
```csharp  
protected override Size MeasureOverride(Size constraint);  
```  
**Parameters**  
  
`constraint` [Size](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Size)  
  
**Returns**  
  
[Size](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Size)  
  
### MouseWheelDown()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void MouseWheelDown();  
```  
### MouseWheelLeft()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void MouseWheelLeft();  
```  
### MouseWheelRight()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void MouseWheelRight();  
```  
### MouseWheelUp()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void MouseWheelUp();  
```  
### OnMouseUp(MouseButtonEventArgs)  
  
```csharp  
protected override void OnMouseUp(MouseButtonEventArgs e);  
```  
**Parameters**  
  
`e` [MouseButtonEventArgs](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Input.MouseButtonEventArgs)  
  
### OnPreviewMouseLeftButtonDown(MouseButtonEventArgs)  
  
```csharp  
protected override void OnPreviewMouseLeftButtonDown(MouseButtonEventArgs e);  
```  
**Parameters**  
  
`e` [MouseButtonEventArgs](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Input.MouseButtonEventArgs)  
  
### OnPreviewMouseMove(MouseEventArgs)  
  
```csharp  
protected override void OnPreviewMouseMove(MouseEventArgs e);  
```  
**Parameters**  
  
`e` [MouseEventArgs](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Input.MouseEventArgs)  
  
### OnPreviewMouseWheel(MouseWheelEventArgs)  
  
```csharp  
protected override void OnPreviewMouseWheel(MouseWheelEventArgs e);  
```  
**Parameters**  
  
`e` [MouseWheelEventArgs](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Input.MouseWheelEventArgs)  
  
### PageDown()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void PageDown();  
```  
### PageLeft()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void PageLeft();  
```  
### PageRight()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void PageRight();  
```  
### PageUp()  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void PageUp();  
```  
### PanHorizontally(Double)  
  
Scrolls and translates horizontally the [PanningGrid.ScrollOwner](PanningGrid#scrollowner) viewport  
  
```csharp  
public void PanHorizontally(double offset);  
```  
**Parameters**  
  
`offset` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): Scroll factor which determines the speed  
  
### PanVertically(Double)  
  
Scrolls and translates vertically the [PanningGrid.ScrollOwner](PanningGrid#scrollowner) viewport  
  
```csharp  
public void PanVertically(double offset);  
```  
**Parameters**  
  
`offset` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double): Scroll factor which determines the speed  
  
### SetHorizontalOffset(Double)  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void SetHorizontalOffset(double offset);  
```  
**Parameters**  
  
`offset` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### SetVerticalOffset(Double)  
  
[IScrollInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.IScrollInfo) method  
  
```csharp  
public virtual void SetVerticalOffset(double offset);  
```  
**Parameters**  
  
`offset` [Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### Zoom(Point, Int32)  
  
Zooms at the specified position  
  
```csharp  
public void Zoom(Point position, int delta);  
```  
**Parameters**  
  
`position` [Point](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Point): Mouse position to zoom at  
  
`delta` [Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32): Determines whether to zoom in or out by the sign  
  
