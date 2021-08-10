# RichItemsControl Class  
  
**Namespace:** RichCanvas  
  
**Assembly:** RichCanvas  
  
**Inheritance:** [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object) → [DispatcherObject](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Threading.DispatcherObject) → [DependencyObject](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyObject) → [Visual](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Media.Visual) → [UIElement](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.UIElement) → [FrameworkElement](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.FrameworkElement) → [Control](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Control) → [ItemsControl](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.ItemsControl) → [Selector](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.Selector) → [MultiSelector](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Controls.Primitives.MultiSelector) → [RichItemsControl](RichItemsControl)  
  
**References:** [RichItemContainer](RichItemContainer), [RichCanvas](RichCanvas)  
  
ItemsControl hosting [RichCanvas](RichCanvas)  
  
```csharp  
public class RichItemsControl : MultiSelector  
```  
## Constructors  
  
### RichItemsControl()  
  
Creates a new instance of [RichItemsControl](RichItemsControl)  
  
```csharp  
public RichItemsControl();  
```  
## Fields  
  
### AppliedTransformProperty  
  
```csharp  
public static DependencyProperty AppliedTransformProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### AppliedTransformPropertyKey  
  
```csharp  
protected static DependencyPropertyKey AppliedTransformPropertyKey;  
```  
**Field Value**  
  
[DependencyPropertyKey](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyPropertyKey)  
  
### AutoPanSpeedProperty  
  
```csharp  
public static DependencyProperty AutoPanSpeedProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### AutoPanTickRateProperty  
  
```csharp  
public static DependencyProperty AutoPanTickRateProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### DisableAutoPanningProperty  
  
```csharp  
public static DependencyProperty DisableAutoPanningProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### DisableCacheProperty  
  
```csharp  
public static DependencyProperty DisableCacheProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### DisableScrollProperty  
  
```csharp  
public static DependencyProperty DisableScrollProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### DisableZoomProperty  
  
```csharp  
public static DependencyProperty DisableZoomProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### DrawingEndedEvent  
  
```csharp  
public static RoutedEvent DrawingEndedEvent;  
```  
**Field Value**  
  
[RoutedEvent](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.RoutedEvent)  
  
### EnableGridProperty  
  
```csharp  
public static DependencyProperty EnableGridProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### EnableSnappingProperty  
  
```csharp  
public static DependencyProperty EnableSnappingProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### GridSpacingProperty  
  
```csharp  
public static DependencyProperty GridSpacingProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### GridStyleProperty  
  
```csharp  
public static DependencyProperty GridStyleProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### IsSelectingProperty  
  
```csharp  
public static DependencyProperty IsSelectingProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### IsSelectingPropertyKey  
  
```csharp  
protected static DependencyPropertyKey IsSelectingPropertyKey;  
```  
**Field Value**  
  
[DependencyPropertyKey](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyPropertyKey)  
  
### MaxScaleProperty  
  
```csharp  
public static DependencyProperty MaxScaleProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### MinScaleProperty  
  
```csharp  
public static DependencyProperty MinScaleProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### MousePositionProperty  
  
```csharp  
public static DependencyProperty MousePositionProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### PanningKeyProperty  
  
```csharp  
public static DependencyProperty PanningKeyProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### RealTimeSelectionEnabledProperty  
  
```csharp  
public static DependencyProperty RealTimeSelectionEnabledProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### ScaleFactorProperty  
  
```csharp  
public static DependencyProperty ScaleFactorProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### ScaleProperty  
  
```csharp  
public static DependencyProperty ScaleProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### ScrollFactorProperty  
  
```csharp  
public static DependencyProperty ScrollFactorProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### ScrollingEvent  
  
```csharp  
public static RoutedEvent ScrollingEvent;  
```  
**Field Value**  
  
[RoutedEvent](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.RoutedEvent)  
  
### SelectedItemsProperty  
  
```csharp  
public static DependencyProperty SelectedItemsProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### SelectionRectangleProperty  
  
```csharp  
public static DependencyProperty SelectionRectangleProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### SelectionRectanglePropertyKey  
  
```csharp  
protected static DependencyPropertyKey SelectionRectanglePropertyKey;  
```  
**Field Value**  
  
[DependencyPropertyKey](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyPropertyKey)  
  
### SelectionRectangleStyleProperty  
  
```csharp  
public static DependencyProperty SelectionRectangleStyleProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### TranslateOffsetProperty  
  
```csharp  
public static DependencyProperty TranslateOffsetProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### ViewportRectProperty  
  
```csharp  
public static DependencyProperty ViewportRectProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
### ZoomingEvent  
  
```csharp  
public static RoutedEvent ZoomingEvent;  
```  
**Field Value**  
  
[RoutedEvent](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.RoutedEvent)  
  
### ZoomKeyProperty  
  
```csharp  
public static DependencyProperty ZoomKeyProperty;  
```  
**Field Value**  
  
[DependencyProperty](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyProperty)  
  
## Properties  
  
### AppliedTransform  
  
Gets the transform that is applied to all child controls.  
  
```csharp  
public TransformGroup AppliedTransform { get; set; }  
```  
**Property Value**  
  
[TransformGroup](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Media.TransformGroup)  
  
### AutoPanSpeed  
  
Gets or sets the [RichItemsControl.ItemsHost](RichItemsControl#itemshost) translate speed.
            Default is 1.  
  
```csharp  
public float AutoPanSpeed { get; set; }  
```  
**Property Value**  
  
[Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single)  
  
### AutoPanTickRate  
  
Gets or sets System.Windows.Threading.DispatcherTimer interval value.
            Default is 1.  
  
```csharp  
public float AutoPanTickRate { get; set; }  
```  
**Property Value**  
  
[Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single)  
  
### DisableAutoPanning  
  
Gets or sets whether Auto-Panning is disabled.
            Default is enabled.  
  
```csharp  
public bool DisableAutoPanning { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### DisableCache  
  
Gets or sets whether caching is disabled.
            Default is true  
  
```csharp  
public bool DisableCache { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### DisableScroll  
  
Gets or sets whether scrolling operation is disabled.
            Default is enabled.  
  
```csharp  
public bool DisableScroll { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### DisableZoom  
  
Gets or sets whether zooming operation is disabled.
            Default is enabled.  
  
```csharp  
public bool DisableZoom { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### EnableGrid  
  
Gets or sets whether Grid Drawing is enabled on [RichItemsControl.ItemsHost](RichItemsControl#itemshost) background.
            Default is disabled.  
  
```csharp  
public bool EnableGrid { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### EnableSnapping  
  
Gets or sets whether grid snap correction on [RichItemContainer](RichItemContainer) is applied.
            Default is disabled.  
  
```csharp  
public bool EnableSnapping { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### GridSpacing  
  
Gets or sets grid drawing viewport size.
            Default is 10.  
  
```csharp  
public float GridSpacing { get; set; }  
```  
**Property Value**  
  
[Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single)  
  
### GridStyle  
  
Gets or sets the background grid style.  
  
```csharp  
public Drawing GridStyle { get; set; }  
```  
**Property Value**  
  
[Drawing](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Media.Drawing)  
  
### HasSelections  
  
Gets whether at least one item is selected.  
  
```csharp  
public bool HasSelections { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### IsSelecting  
  
Gets whether the operation in progress is selection.  
  
```csharp  
public bool IsSelecting { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### MaxScale  
  
Gets or sets maximum scale for [RichItemsControl.ScaleTransform](RichItemsControl#scaletransform).
            Default is 2.  
  
```csharp  
public double MaxScale { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### MinScale  
  
Gets or sets minimum scale for [RichItemsControl.ScaleTransform](RichItemsControl#scaletransform).
            Default is 0.1d.  
  
```csharp  
public double MinScale { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### MousePosition  
  
Gets or sets mouse position relative to [RichItemsControl.ItemsHost](RichItemsControl#itemshost).  
  
```csharp  
public Point MousePosition { get; set; }  
```  
**Property Value**  
  
[Point](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Point)  
  
### PanningKey  
  
Gets or sets current key used for panning.
            Default is Space  
  
```csharp  
public Key PanningKey { get; set; }  
```  
**Property Value**  
  
[Key](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Input.Key)  
  
### RealTimeSelectionEnabled  
  
Gets or sets whether real-time selection is enabled.
            Default is false  
  
```csharp  
public bool RealTimeSelectionEnabled { get; set; }  
```  
**Property Value**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### Scale  
  
Gets or sets the current [RichItemsControl.ScaleTransform](RichItemsControl#scaletransform) value.
            Default is 1.  
  
```csharp  
public double Scale { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### ScaleFactor  
  
Gets or sets the factor used to change [RichItemsControl.ScaleTransform](RichItemsControl#scaletransform) on zoom.
            Default is 1.1d.  
  
```csharp  
public double ScaleFactor { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### ScrollFactor  
  
Gets or sets the scrolling factor applied when scrolling.
            Default is 10.  
  
```csharp  
public double ScrollFactor { get; set; }  
```  
**Property Value**  
  
[Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double)  
  
### SelectedItems  
  
Gets or sets the items in the [RichItemsControl](RichItemsControl) that are selected.  
  
```csharp  
public IList SelectedItems { get; set; }  
```  
**Property Value**  
  
[IList](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IList)  
  
### SelectionRectangle  
  
Gets the selection area as [Rect](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Rect).  
  
```csharp  
public Rect SelectionRectangle { get; set; }  
```  
**Property Value**  
  
[Rect](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Rect)  
  
### SelectionRectangleStyle  
  
Gets or sets selection System.Windows.Shapes.Rectangle style.  
  
```csharp  
public Style SelectionRectangleStyle { get; set; }  
```  
**Property Value**  
  
[Style](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Style)  
  
### TranslateOffset  
  
Gets or sets current [RichItemsControl.TranslateTransform](RichItemsControl#translatetransform).  
  
```csharp  
public Point TranslateOffset { get; set; }  
```  
**Property Value**  
  
[Point](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Point)  
  
### ViewportRect  
  
Gets current viewport rectangle.  
  
```csharp  
public Rect ViewportRect { get; set; }  
```  
**Property Value**  
  
[Rect](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Rect)  
  
### ZoomKey  
  
Gets or sets current key used to zoom.
            Default is LeftCtrl  
  
```csharp  
public Key ZoomKey { get; set; }  
```  
**Property Value**  
  
[Key](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.Input.Key)  
  
## Methods  
  
### GetContainerForItemOverride()  
  
```csharp  
protected override DependencyObject GetContainerForItemOverride();  
```  
**Returns**  
  
[DependencyObject](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.DependencyObject)  
  
### IsItemItsOwnContainerOverride(Object)  
  
```csharp  
protected override bool IsItemItsOwnContainerOverride(object item);  
```  
**Parameters**  
  
`item` [Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object)  
  
**Returns**  
  
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)  
  
### OnApplyTemplate()  
  
```csharp  
public override void OnApplyTemplate();  
```  
### OnItemsChanged(NotifyCollectionChangedEventArgs)  
  
```csharp  
protected override void OnItemsChanged(NotifyCollectionChangedEventArgs e);  
```  
**Parameters**  
  
`e` [NotifyCollectionChangedEventArgs](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Specialized.NotifyCollectionChangedEventArgs)  
  
### OnMouseLeftButtonUp(MouseButtonEventArgs)  
  
```csharp  
protected override void OnMouseLeftButtonUp(MouseButtonEventArgs e);  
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
  
### SelectBySelectionRectangle()  
  
Selects all elements inside [RichItemsControl.SelectionRectangle](RichItemsControl#selectionrectangle)  
  
```csharp  
public void SelectBySelectionRectangle();  
```  
## Events  
  
### DrawingEnded  
  
Occurs whenever RichCanvas.RichItemsControl.OnMouseLeftButtonUp(System.Windows.Input.MouseButtonEventArgs) is triggered and the drawing operation finished.  
  
```csharp  
public event RoutedEventHandler DrawingEnded;  
```  
**Event Type**  
  
[RoutedEventHandler](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.RoutedEventHandler)  
  
### Scrolling  
  
Occurs whenever [RichItemsControl.TranslateTransform](RichItemsControl#translatetransform) changes.  
  
```csharp  
public event RoutedEventHandler Scrolling;  
```  
**Event Type**  
  
[RoutedEventHandler](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.RoutedEventHandler)  
  
### Zooming  
  
Occurs whenever [RichItemsControl.ScaleTransform](RichItemsControl#scaletransform) changes.  
  
```csharp  
public event RoutedEventHandler Zooming;  
```  
**Event Type**  
  
[RoutedEventHandler](https://docs.microsoft.com/en-us/dotnet/api/System.Windows.RoutedEventHandler)  
  
