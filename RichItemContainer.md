# RichItemContainer Class  
  
**Namespace:** RichCanvas  
  
**Assembly:** RichCanvas  
  
**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [DispatcherObject](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Threading.DispatcherObject) → [DependencyObject](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyObject) → [Visual](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Media.Visual) → [UIElement](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.UIElement) → [FrameworkElement](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.FrameworkElement) → [Control](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Control) → [ContentControl](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.ContentControl) → [RichItemContainer](RichItemContainer)  
  
**References:** [RichItemsControl](RichItemsControl), [PanningGrid](PanningGrid)  
  
```csharp  
public class RichItemContainer : ContentControl  
```  
## Constructors  
  
### RichItemContainer()  
  
```csharp  
public RichItemContainer();  
```  
## Fields  
  
### ApplyTransformProperty  
  
```csharp  
public static DependencyProperty ApplyTransformProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### IsDraggableProperty  
  
```csharp  
public static DependencyProperty IsDraggableProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### IsSelectableProperty  
  
```csharp  
public static DependencyProperty IsSelectableProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### IsSelectedProperty  
  
```csharp  
public static DependencyProperty IsSelectedProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### LeftProperty  
  
```csharp  
public static DependencyProperty LeftProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### ScaleProperty  
  
```csharp  
public static DependencyProperty ScaleProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### SelectedEvent  
  
```csharp  
public static RoutedEvent SelectedEvent;  
```  
**Field Value**  
  
[RoutedEvent](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.RoutedEvent)  
  
### ShouldBringIntoViewProperty  
  
```csharp  
public static DependencyProperty ShouldBringIntoViewProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### TopProperty  
  
```csharp  
public static DependencyProperty TopProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### UnselectedEvent  
  
```csharp  
public static RoutedEvent UnselectedEvent;  
```  
**Field Value**  
  
[RoutedEvent](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.RoutedEvent)  
  
## Properties  
  
### Host  
  
The [RichItemsControl](RichItemsControl) that owns this ItemContainer.  
  
```csharp  
public RichItemsControl Host { get; set; }  
```  
**Property Value**  
  
[RichItemsControl](RichItemsControl)  
  
### IsDraggable  
  
Gets or sets whether this [RichItemContainer](RichItemContainer) can be dragged on [RichItemsControl.ItemsHost](RichItemsControl#itemshost)
            True by default  
  
```csharp  
public bool IsDraggable { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### IsSelectable  
  
Gets or sets whether this [RichItemContainer](RichItemContainer) can be selected.
            True by default  
  
```csharp  
public bool IsSelectable { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### IsSelected  
  
Gets or sets a value that indicates whether this item is selected.
            Can only be set if [RichItemContainer.IsSelectable](RichItemContainer#isselectable) is true.  
  
```csharp  
public bool IsSelected { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### Left  
  
Gets or sets the Left position of this [RichItemContainer](RichItemContainer) on [RichItemsControl.ItemsHost](RichItemsControl#itemshost)  
  
```csharp  
public double Left { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### Scale  
  
Gets this [RichItemContainer](RichItemContainer) ScaleTransform in order to get direction.  
  
```csharp  
public Point Scale { get; set; }  
```  
**Property Value**  
  
[Point](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Point)  
  
### ShouldBringIntoView  
  
Gets or sets whether this [RichItemContainer](RichItemContainer) should be centered inside [RichItemsControl.ScrollContainer](RichItemsControl#scrollcontainer) viewport  
  
```csharp  
public bool ShouldBringIntoView { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### Top  
  
Gets or sets the Top position of this [RichItemContainer](RichItemContainer) on [RichItemsControl.ItemsHost](RichItemsControl#itemshost)  
  
```csharp  
public double Top { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
## Methods  
  
### GetApplyTransform(UIElement)  
  
```csharp  
public static Transform GetApplyTransform(UIElement element);  
```  
**Parameters**  
  
`element` [UIElement](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.UIElement)  
  
**Returns**  
  
[Transform](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Media.Transform)  
  
### OnMouseEnter(MouseEventArgs)  
  
```csharp  
protected override void OnMouseEnter(MouseEventArgs e);  
```  
**Parameters**  
  
`e` [MouseEventArgs](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Input.MouseEventArgs)  
  
### OnMouseLeave(MouseEventArgs)  
  
```csharp  
protected override void OnMouseLeave(MouseEventArgs e);  
```  
**Parameters**  
  
`e` [MouseEventArgs](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Input.MouseEventArgs)  
  
### SetApplyTransform(UIElement, Transform)  
  
```csharp  
public static void SetApplyTransform(UIElement element, Transform value);  
```  
**Parameters**  
  
`element` [UIElement](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.UIElement)  
  
`value` [Transform](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Media.Transform)  
  
