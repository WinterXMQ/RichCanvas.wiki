# Welcome to the RichCanvas wiki!

### Table of contents
- [ItemsControl Overview](ItemsControl-Overview)
- [ItemContainer overview](ItemContainer-Overview)

### Requirements
![IDE](https://img.shields.io/static/v1?label=%20&message=VS%202019&color=informational&style=for-the-badge&logo=visual-studio)
![.NET](https://img.shields.io/static/v1?label=%20&message=Core%203.1&color=5C2D91&style=for-the-badge&logo=.net)
![C#](https://img.shields.io/static/v1?label=%20&message=8.0&color=239120&style=for-the-badge&logo=c-sharp)

### Install RichCanvas from Nuget
[![Download Package](https://img.shields.io/nuget/v/RichCanvas?label=Download&logo=nuget&style=for-the-badge)](https://www.nuget.org/packages/RichCanvas/)

```xml
Install-Package RichCanvas
```

### Quick start

Decalre the namespace: ```clr-namespace:RichCanvas;assembly=RichCanvas```

Use the following XAML:
```xml
<richcanvas:RichItemsControl></richcanvas:RichItemsControl>
```

Now you have a canvas with panning, zooming, scrolling and selecting.

### Common XAML structure for MVVM:

```xml
<richCanvas:RichItemsControl ItemsSource="{Binding Items}">

            <richCanvas:RichItemsControl.Resources>


                <DataTemplate DataType="{x:Type vm:Rectangle}">
                    <Rectangle Fill="Red"
                               Width="{Binding Width}"
                               Height="{Binding Height}"></Rectangle>
                </DataTemplate>

            </richCanvas:RichItemsControl.Resources>

            <richCanvas:RichItemsControl.ItemContainerStyle>
                <Style TargetType="richCanvas:RichItemContainer">

                    <Setter Property="Width"
                            Value="{Binding Width, Mode=TwoWay}" />
                    <Setter Property="Height"
                            Value="{Binding Height, Mode=TwoWay}" />

                </Style>
            </richCanvas:RichItemsControl.ItemContainerStyle>

        </richCanvas:RichItemsControl>
```