```
Language:      C# and Visual Basic
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          06/16/2016
ArcGIS Pro:    1.3
Visual Studio: 2013, 2015
```


#####In this topic

* [Buttons](#buttons)
* [Check-box](#check-box)
* [Radio Button](#radio-button)
* [Font](#font)

##Buttons

The table below shows the style names for the available ArcGIS Pro buttons. 

|Button|Xaml code to copy into your add-in| 
|---|---|---| 
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Esri_SimpleButton.png" alt= "Esri_SimpleButton" width="400">|```<Button Content="Button" Style="{DynamicResource Esri_SimpleButton}" ToolTip="Esri_SimpleButton"/>```|
|![](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Esri_BackButton.png  "Esri_BackButton")|```<Button Style="{DynamicResource Esri_BackButton}" ToolTip="Esri_BackButton"/>```|
|![](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Esri_BackButtonSmall.png  "Esri_BackButtonSmall")|```<Button Style="{DynamicResource Esri_BackButtonSmall}" ToolTip="Esri_BackButtonSmall"/>```|
|![](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Esri_ForwardButtonSmall.png  "Esri_ForwardButtonSmall")|```<Button Style="{DynamicResource Esri_ForwardButtonSmall}" ToolTip="Esri_ForwardButtonSmall"/>```|
|![](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Esri_ForwardButtonSmall2.png  "Esri_ForwardButtonSmall2")|```<Button Style="{DynamicResource Esri_ForwardButtonSmall2}" ToolTip="Esri_ForwardButtonSmall2"/>```|
|![](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Esri_UpButtonSmall.png  "Esri_UpButtonSmall")|```<Button Style="{DynamicResource Esri_UpButtonSmall}" ToolTip="Esri_UpButtonSmall"/>```|
|![](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Esri_DownButtonSmall.png  "Esri_DownButtonSmall")|```<Button MStyle="{DynamicResource Esri_DownButtonSmall}" ToolTip="Esri_DownButtonSmall"/```|
|![](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Esri_BorderlessUpButton.png  "Esri_BorderlessUpButton")|```<Button Style="{DynamicResource Esri_BorderlessUpButton}" ToolTip="Esri_BorderlessUpButton"/>```|
|![](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Esri_CloseButton.png  "Esri_CloseButton")|```<Button Style="{DynamicResource Esri_CloseButton}" ToolTip="Esri_CloseButton"/>```|
|![](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Esri_SimpleBorderlessButton.png  "Esri_SimpleBorderlessButton")|```<Button  Content="Button" Style="{DynamicResource Esri_SimpleBorderlessButton}" ToolTip="Esri_SimpleBorderlessButton"/>```|


##Check-box

|Check Box|Xaml code to copy into your add-in|
|---|---|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/CheckBox2.png" alt= "Check Box" width="200" >|```<CheckBox Content="Check Box"/>```|

##Radio Button
|Radio Button|Xaml code to copy into your add-in|
|---|---|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/RadioButton.png" alt= "Radio Button" width="200" >|```<RadioButton Content="Radio button" />```|


##Font

|Style|Xaml code to copy into your add-in|
|---|---|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Pane_title2.png" alt= "Pane_title" width="850">|```<TextBlock FontSize="18" FontWeight="Light" Foreground="{DynamicResource Esri_Blue}" Text="Pane title (top of pane)" ToolTip="Pane Title"/>```|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Pane_Header.png" alt= "Pane_Header" width="850" height="40">|```<TextBlock Text="Pane header" Style="{DynamicResource DockPaneHeader}" Margin="93,10,112,338" Grid.Row="1" ToolTip="DockPaneHeader"/>```|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/H3Content_Header.png" alt= "H3Content_Header" width="850" height="40">|```<TextBlock  Text="H3. Content header" Style="{DynamicResource H3TextBlock}" Margin="0,99,0,141" Grid.Row="1" ToolTip="H3TextBlock"/>```|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/H4_Sub_content_header.png" alt= "H4_Sub_content_header" width="850" height="40">|```<TextBlock  Text="H4. Sub content header" Style="{DynamicResource H4TextBlock}" ToolTip="H4TextBlock"/>```|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Label1.png" alt= "Label" width="850" height="40">|``` <Label Content="Label" FontSize="12" Foreground="{DynamicResource Esri_Gray155}" ToolTip="Label"/>```|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Default_font.png" alt= "Default_font" width="850" height="40">|```<TextBlock  Text="Default Font" FontSize="12"  Foreground="{DynamicResource Esri_Gray155}" ToolTip="Default Font"/>```|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/H5_Table_headers.png" alt= "H5_Table_headers" width="850" height="40">|```<TextBlock  Text="H5. Table headers" Style="{DynamicResource H5TextBlock}" ToolTip="H5TextBlock" />```|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/H6_Input_fields_and_tables1.png" alt= "H6_Input_fields_and_tables" width="850" height="40">|```<TextBlock  Text="H6. Input fields and tables" Style="{DynamicResource H6TextBlock}" ToolTip="H6TextBlock"/>```|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/H7_Sub_text.png" alt= "H7_Sub_text" width="850" height="40">|```<TextBlock  Text="H7. Sub text" Style="{DynamicResource H7TextBlock}" ToolTip="H7TextBlock" />```|
|<img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/ProGuide_ArcGIS_Pro_Styles/Links.png" alt= "Links" width="850" height="40">|```<TextBlock><Hyperlink FontSize="12" Foreground="{DynamicResource Esri_Green4}" NavigateUri="http://pro.arcgis.com/en/pro-app/sdk/" ToolTip="Links">ArcGIS Pro SDK</Hyperlink></TextBlock>```|

