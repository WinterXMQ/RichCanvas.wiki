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