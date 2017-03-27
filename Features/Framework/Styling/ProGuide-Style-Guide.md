```
Language:      C# and Visual Basic
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/30/2016
ArcGIS Pro:    1.4
Visual Studio: 2013, 2015
```

This guide is a reference for styling UI Components in your add-in and configuration.  ArcGIS Pro provides developers with various XAML Styles to use for styling WPF UI components. ArcGIS Pro Framework will use the correct styling for the Dark and Light themes when the built-in Pro Styles are used.  Refer to the UI Controls listed below for their available ESRI styles.

Certain UI elements such as TextBlocks, radio buttons, etc do not need any styling. ArcGIS Pro will automatically style them using the "Default" style.  Certain UI elements such as Buttons, ListBoxes will have to be styled so that they work well within ArcGIS Pro.

* [User Control](#user-control)
* [Windows](#windows)
* [Brushes](#brushes)
* [Button](#button)
* [Check boxes](#check-boxes)
* [Colors](#colors)
* [Combo boxes](#combo-box)
* [DataGrid](#datagrid)
* [Expanders](#expanders)
* [Galleries](#galleries)
* [Hyperlinks](#hyperlinks)
* [Label](#label)
* [List Box](#list-box)
* [Message boxes](#message-boxes)
* [Radio Buttons](#radio-buttons)
* [Textblocks](#textblocks)
* [Textbox](#textbox)


***

ArcGIS Pro XAML styles should be used as `DynamicResources` while styling the UI elements in an add-in. Add this code snippet to your xaml so that these Dynamic resources will load in Design mode in Visual Studio.

```xml
<UserControl ...
      xmlns:extensions="clr-namespace:ArcGIS.Desktop.Extensions;assembly=ArcGIS.Desktop.Extensions"
      ...>
<UserControl.Resources>
  <ResourceDictionary>
    <ResourceDictionary.MergedDictionaries>
     <extensions:DesignOnlyResourceDictionary Source="pack://application:,,,/ArcGIS.Desktop.Framework;component\Themes\Default.xaml"/>
            </ResourceDictionary.MergedDictionaries>
      </ResourceDictionary>
 </UserControl.Resources>
```
### User Control

Default Style: Yes

Avoid setting a background brush for a User Control. User controls will automatically inherit the correct background brush for Light and Dark themes. If you do have to set the background, use one of these [Esri brushes](#brushes).

![Dockpane](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/Dockpane.png "Dockpanes")

To style UI elements within the user control, refer to the [TextBlocks](#textblocks), [Brushes](#brushes), [buttons](#buttons), etc., sections in this wiki.

### Windows

Default Style: Yes

Custom windows within add-ins should derive from [ArcGIS.Desktop.Framework.Controls.ProWindow](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic15055.html) to inherit a correctly styled Title Bar and background (by default, in Visual Studio a custom window will be derived from `System.Windows.Window`). If you do have to set the window background, use one of these [Esri brushes](#brushes). 

Note that in the example code below the `System.Windows.Window` has been changed to a `ArcGIS.Desktop.Framework.Controls.ProWindow`:

```xml
<controls:ProWindow x:Class="Geocode.GeocodeWindow"
     …
     xmlns:controls="clr-namespace:ArcGIS.Desktop.Framework.Controls;assembly=ArcGIS.Desktop.Framework"
     …
     Height="150" Width="420" Title="Geocode">
```

```c#
public partial class GeocodeWindow : ProWindow
    {
```

![DarkBackground_DialogColor](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/DarkBackground_DialogColor.png "Pro Window")

### Brushes 

In most cases ArcGIS Pro will set the correct default foreground and background brushes. However, if you do need to explicitly set the foreground or background colors you must use an <a href="http://Esri.github.io/arcgis-pro-sdk/content/brushescolors/brushes.html" target="_blank">Esri brush</a> . "Esri" brushes will resolve to the correct Light or Dark color variant depending on the corresponding theme of Pro. 

For example, Esri_White uses the color white for Light theme and the color black (the reverse) for Dark theme. Vice versa for Esri_Black. This is true of all the other brushes. Each brush has a light and dark equivalent.

[Available Esri Brushes](http://Esri.github.io/arcgis-pro-sdk/content/brushescolors/brushes.html)

### Button

Default Style: No  
Available Styles:  

<table class="tg table table-bordered table-striped">
<tr><th>Style name</th><th>Button</th></tr>
<tr>
<td><i>Esri_SimpleButton</i></td><td>Simple button with border</td>
</tr>
<tr>
<td><i>Esri_SimpleBorderlessButton</i></td><td> Simple borderless button</td> 
</tr>
<tr>
<td><i>Esri_CloseButton</i></td><td>Close button</td> 
</tr>
<tr>
<td><i>Esri_BackButton</i></td><td>Back button</td> 
</tr>
<tr>
<td><i>Esri_BackButtonSmall</i></td><td>Small back button</td>
</tr>
<tr>
<td><i>Esri_ForwardButtonSmall</i></td> <td>Small forward button</td>
</tr>
<tr>
<td><i>Esri_UpButtonSmall</i></td><td>Small up button</td> 
</tr>
<tr>
<td><i>Esri_DownButtonSmall</i></td><td>Small down button</td>
</tr>
<tr>
<td><i>Esri_BorderlessUpButton</i></td><td>Borderless up button</td> 
</tr>
<tr>
<td><i>Esri_ForwardButtonSmall2</i></td> <td>Borderless forward button</td>
</tr>
</table>

Buttons have no default style. You have to apply one of the available Esri styles listed above to a button element.

Do not specify button attributes such as Foreground, Background, unless you want to override the Esri styles.

#### Buttons
![Buttons](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableButtons/Buttons.png "Buttons")

* Button with border
```xml
 <Button Style="{DynamicResource Esri_SimpleButton}">
   Button
 </Button>
```

* Borderless button

```xml
 <Button Style="{DynamicResource Esri_SimpleBorderlessButton}">
   Button
 </Button>
```

* Close button 

```xml
 <Button Style="{DynamicResource Esri_CloseButton}">
 </Button>
```

#### Arrow Buttons
![Arrow Buttons](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableButtons/Arrow_Buttons.png "Arrow buttons")

* Large Arrow Button

```xml
 <Button Style="{DynamicResource Esri_BackButton}">
 </Button>
```

* Small Arrow Buttons

```xml
 <Button Style="{DynamicResource Esri_BackButtonSmall}">
 </Button>
```

```xml
 <Button Style="{DynamicResource Esri_ForwardButtonSmall}">
 </Button>
```

```xml
 <Button Style="{DynamicResource Esri_UpButtonSmall}">
 </Button>
```

```xml
 <Button Style="{DynamicResource Esri_DownButtonSmall}">
 </Button>
```

* Borderless Arrows

```xml
 <Button Style="{DynamicResource Esri_BorderlessUpButton}">
 </Button>
```

```xml
 <Button Style="{DynamicResource Esri_ForwardButtonSmall2}">
 </Button>
```

### Check Boxes

Default Style: Yes

If needed, style the individual properties such as Background/Foreground by using [Esri brushes](#brushes). FontFamily property will be ignored.

```xml
<CheckBox Content="CheckBox" Background="{DynamicResource Esri_Blue}" 
        Foreground="{DynamicResource Esri_Green2}" 
        BorderBrush="{DynamicResource Esri_Red1}"></CheckBox>
```

### Colors
Most of the time colors are already set in the default and explicit control styles. For example, you do not need to set the color for a hyperlink control or a button's hover color. When you do need to set a color, make sure you are using an <a href="http://Esri.github.io/arcgis-pro-sdk/content/brushescolors/colors.html" target="_blank">Esri color</a> .

In the majority of cases you will be working with brushes, not with WPF Colors. But in certain situations you may need colors. Esri colors are prefixed with "Esri_Color_".  Example: A drop shadow or other highlight color for custom styling of list box items, hover text colors or tooltips.

[Available Esri Colors](http://Esri.github.io/arcgis-pro-sdk/content/brushescolors/colors.html)  


```c#
     <Border BorderBrush="{DynamicResource Esri_Gray155}" BorderThickness="1">
       <Border.Effect>
         <DropShadowEffect Color="{DynamicResource Esri_Color_Gray145}" Opacity="0.4"/>
      </Border.Effect>
     ...
    </Border>
```


![Colors](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/colors.png "Colors")


### Combo Box

Default Style: Yes

ArcGIS Pro provides default styling for text content of a Combo box control, including mouse over behavior and selection highlight. If needed, style the individual properties such as Background/Foreground by using [Esri brushes](#brushes). FontFamily property will be ignored.

```xml
<ComboBox Background="{DynamicResource Esri_Blue}" 
          Foreground="{DynamicResource Esri_Green2}">
                <ComboBoxItem >Item1</ComboBoxItem>
                <ComboBoxItem >Item2</ComboBoxItem>
                <ComboBoxItem >Item3</ComboBoxItem>
</ComboBox>
```

### DataGrid

Default style: No  
Available styles: <i>Esri_DataGridStyle</i> 

In a DataGrid control, delete any properties setting the AlternateBackgroundColor. The Esri_DataGridStyle sets these properties so they are NOT needed.


```xml
  <DataGrid Style="{DynamicResource Esri_DataGridStyle}"
          ScrollViewer.CanContentScroll="True"      
          AutoGenerateColumns="True"
          HorizontalAlignment="Stretch"
          HeadersVisibility="Column"
          ItemsSource="{Binding Path=GdbDefinitions, Mode=OneWay}">
  ..
  />
```

![DataGrid](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/DataGrid.png "DataGrid")

### Expanders

Default Style: No  
Available Styles:  

<table class="tg table table-bordered table-striped">
<tr><th>Style name</th><th>Expander</th></tr>
<tr>
<td><i>Esri_ExpanderHeader</i></td><td>Header can be defined as a string or element in expander</td>
</tr>
<tr>
<td><i>Esri_ExpanderNoBorder</i></td><td>Expander without a border</td> 
</tr>
<tr>
<td><i>Esri_ExpanderWithBorder</i></td><td>Expander with a border</td> 
</tr>
<tr>
<td><i>Esri_ExpanderWithGripper</i></td><td>Expander with a gripper</td> 
</tr>
<tr>
<td><i>Esri_ExpanderWithPlusButton</i></td><td>Expander with a plus button</td>
</tr>
<tr>
<td><i>Esri_ExpanderWithPlusButtonAndGripper</i></td> <td>Expander with plus button and gripper</td>
</tr>
</table>

### Galleries

Default Style: Yes  
Available styles: [_GalleryItemBackground_](#galleryitembackground), [_GalleryItemTextStyle_](#galleryitemtextstyle)

#### Default background and text styling for gallery items

By default, each item in a gallery has a transparent background in the light theme and a dark background in the dark theme in Pro. 

![RibbonGalleryDark_Type1](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/RibbonGalleryDark_Type1.png "Default Gallery styling") 


#### Custom background and text styling for gallery items
In some cases, your gallery items will not display clearly in the Dark theme because the items are also dark. You can use the custom Esri Gallery styling in these cases.  For example, in ArcGIS Pro the North Arrow gallery for Layouts displays all the items with a white background.  If you need a white background for each item in a gallery in dark theme, you can style these items using the following Esri styles:

##### GalleryItemBackground
Changes the background color of the gallery item to Esri_White in Dark and High Contrast Mode. In the light theme it is transparent.

##### GalleryItemTextStyle
Changes the foreground color of the text to Esri_Gray155 in Dark theme and in the light theme.  System color is used in High Contrast mode.


```xml
<DataTemplate x:Key="InlineGalleryItemTemplate">
    <Grid Background="{DynamicResource GalleryItemBackground}" ..>
        <Grid.RowDefinitions>
           ...
        </Grid.RowDefinitions>         
          <TextBlock Foreground="{DynamicResource GalleryItemText}" .../>
   </Grid>
</DataTemplate>
```

![custom-gallery](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/custom-gallery.png "Default and Custom Gallery styling")

### Hyperlinks

Default Style: Yes

ArcGIS Pro will automatically style a WPF Hyperlink element in an add-in.  The styling used by Pro for hyperlinks is listed below.

<table>
<tr>
<th>Style</th>
<th>Type</th>
<th>Weight*</th>
<th>Size*</th>
<th>Brush*</th>
</tr>
<tr>
<td width="28%"><img src="http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/TextStyle_Links.png" alt="Links"></td>
<td width="12%">Regular</td>
<td width="6%">12pt</td>
<td width="38%">Use XAML Hyperlink element</td>
<td width="16%">Esri_Green4</td>
</tr>
</table>

```xml
        <TextBlock>
            <Hyperlink NavigateUri="http://esri.com/">
                  Esri
             </Hyperlink>
        </TextBlock>
```

### Label

Default Style: Yes

If needed, style the individual properties such as Background/Foreground by using [Esri brushes](#brushes). FontFamily property will be ignored.

```xml
<Label Content="My Label" Background="{DynamicResource Esri_Blue}" 
                          Foreground="{DynamicResource Esri_Green2}"></Label>
```

### List Box

Default style: No  
Style name: _Esri_HighlightListBoxItem_

A ListBox control has no default Esri style. You have to use the _Esri_HighlightListBoxItem_ Esri style to style a ListBox control. Pro will provide default styling for the list box items if the content is text.  This includes mouse over behavior and selection highlight. If the list box items need to be styled, [Esri brushes](#brushes) and [colors](#colors) should be used.

##### List Box with Text items

![TextOnlyListBox](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TextOnlyListBox.png "ListBox with Text items")

```xml
<ListBox ItemContainerStyle="{DynamicResource Esri_HighlightListBoxItem}"
         BorderBrush="{DynamicResource Esri_Gray160}" BorderThickness="2">
         ...
</ListBox>
```

##### List Box with custom items

![CustomItemsListBox](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/CustomItemsListBox.png "ListBox with custom items")

```xml
 <DataTemplate x:Key="BookmarkListItem" DataType="{x:Type mapping:Bookmark}">
        <StackPanel Orientation="Vertical" Background="Transparent">
          <Image Source="{Binding Thumbnail}"
                                Width="96" Height="96" Stretch="Fill" Margin="5"
                                DockPanel.Dock="Left" ToolTip="{Binding Name}">
            <Image.Effect>
              <DropShadowEffect Color="{DynamicResource Esri_Color_Gray145}" BlurRadius="14" ShadowDepth="4.5">
              </DropShadowEffect>
            </Image.Effect>
          </Image>
          <StackPanel Orientation="Horizontal" Margin="5" >
            <TextBlock Text="{Binding Name}" Margin="5,0,0,0" Style="{DynamicResource RegularText}" />
            <Button x:Name="DeleteButton" Width="16" Height="16"  Margin="0" Style="{DynamicResource Esri_SimpleBorderlessButton}" 
                        ToolTip="{Binding RelativeSource={RelativeSource Mode=FindAncestor, AncestorType=UserControl}, Path=DataContext.DelBookmarkToolTip}"
                        Command="{Binding RelativeSource={RelativeSource Mode=FindAncestor, AncestorType=UserControl}, Path=DataContext.DelBookmarkCommand}" >
              <Image Stretch="None" Width="16" Height="16" VerticalAlignment="Top" Source="pack://application:,,,/ArcGIS.Desktop.Resources;component/Images/BookmarkRemove16.png"/>
            </Button>
          </StackPanel>
        </StackPanel>
      </DataTemplate>
```

### Message Boxes

Default Style: Yes  

Message boxes cannot be styled.  Use [ArcGIS.Desktop.Framework.Dialogs.MessageBox](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic15146.html) to get the Pro look and feel for Message box functionality.  


![MessageBox](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/MessageBox.png "ArcGIS Pro MessageBox")

```c#
 ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show(
                    "Please add the 'States' layer to the TOC from the Pro community samples AdminData.gdb geodatabase.",
                    "Cannot find US States");
```



### Radio Buttons

Default Style: Yes

If needed, style the individual properties such as Background/Foreground by using [Esri brushes](#brushes). FontFamily property will be ignored.

```xml
<RadioButton  Content="Add" Background="{DynamicResource Esri_Blue}" 
              Foreground="{DynamicResource Esri_Green2}" 
              BorderBrush="{DynamicResource Esri_Red1}"></RadioButton>
```

### Textblocks

Default Style:Yes  
Style name: [See table below](#available-styles)

If a style is not specified for a textblock element in an add-in, ArcGIS Pro will use the _RegularText_ style.  ArcGIS Pro has many TextBlock styles defined that can be used in an add-in. Refer to the table below for the available styles and the appropriate UI text element for which it should be used.

If needed, style the individual properties of the TextBlock such as Background/Foreground by using [Esri brushes](#brushes). 

#### Available Styles

<table>
<tr>
<th>Style</th>
<th>Type</th>
<th>Weight*</th>
<th>Size*</th>
<th>Brush*</th>
</tr>
<tr>
<td width="38%"><i>DockPaneHeader</i></td>
<td width="28%"><img src="http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/TextStyle_DockpaneHeader.png" alt="Dockpane Header"></td>
<td width="12%"><small>Light</small></td>
<td width="6%">18pt</td>
<td width="16%">Esri_Gray145</td>
</tr>
<tr>
<td width="38%"><i>RegularText</i></td>
<td width="28%"><img src="http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/TextStyle_Default-font.png" alt="Default Font"></td>
<td width="12%">Normal</td>
<td width="6%">12pt</td>
<td width="16%">Esri_Gray155</td>
</tr>
<tr>
<td width="38%"><i>H3TextBlock</i></td>
<td width="28%"><img src="http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/TextStyle_H3Content-header.png" alt="H3 Content Header"></td>
<td width="12%"><small>SemiBold</small></td>
<td width="6%">14pt</td>
<td width="16%">Esri_Gray155</td>
</tr>
<tr>
<td width="38%"><i>H4TextBlock</i></td>
<td width="28%"><img src="http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/TextStyle_H4Subcontent-header.png" alt="H4 Sub Content Header"></td>
<td width="12%">SemiBold</td>
<td width="6%">13pt</td>
<td width="16%">Esri_Gray145</td>
</tr>
<tr padding="0">
<td width="38%"><i>H5TextBlock</i></td>
<td width="28%"><img src="http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/TextStyle_H5Expander-header.png" alt="H5 Expander Header"></td>
<td width="12%">SemiBold</td>
<td width="6%">11pt</td>
<td width="16%">Esri_Gray160</td>
</tr>
<tr>
<td width="38%"><i>H6TextBlock</i></td>
<td width="28%"><img src="http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/TextStyle_H6Inputfields-tables.png" alt="H6 Input Fields and tables"></td>
<td width="12%">Normal</td>
<td width="6%">11pt</td>
<td width="16%">Esri_Gray155</td>
</tr>
<tr>
<td width="38%"><i>H7TextBlock</i></td>
<td width="28%"><img src="http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/TextStyle_H7Subtext.png" alt="H7 Sub Text"></td>
<td width="12%">Light</td>
<td width="6%">11pt</td>
<td width="16%">Esri_Gray155</td>
</tr>
</table>


_*Brush, Weight and Size are for reference only. Font Styles have the correct color applied and should not be modified._
<br>
<br>

![FontUsage](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/FontUsage.png "Font Usage")

```XML

<TextBlock Style="{DynamicResource DockPaneHeader}" Text="Dockpane Header" />
<TextBlock Style="{DynamicResource RegularText}" Text="Default font" />
<TextBlock Style="{DynamicResource H3TextBlock}" Text="H3 content Header" />
<TextBlock Style="{DynamicResource H4TextBlock}" Text="H4 Sub content Header" />
<TextBlock Style="{DynamicResource H5TextBlock}" Text="H5 Expander header" />
<TextBlock Style="{DynamicResource H6TextBlock}" Text="H6 Input fields and tables" />
<TextBlock Style="{DynamicResource H7TextBlock}" Text="H7 sub text" />
       
```

### Textbox

Default Style: Yes

If needed, style the individual properties such as Background/Foreground by using [Esri brushes](#brushes). FontFamily property will be ignored. 

```xml
<TextBox Background="{DynamicResource Esri_Blue}" 
         Foreground="{DynamicResource Esri_Green2}"></TextBox>
```


[H3ContentHeader]: http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/H3ContentHeader.png "H3 Content Header"
[14Pt]: http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/14pt.png "14 pt Font"
[SemiBold]: http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/SemiBold.png "Semi Bold"
[esriGray155]: http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_StylingUIComponents/TableFont/esriGray155.png