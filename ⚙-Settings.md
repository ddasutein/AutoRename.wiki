## Settings

The extension has different options for different websites. With each update that is released, new options are added. Please do visit this page from time to time as things can change.

## General

Setting | Type | Description
:--|:--|:--
Show Download Folder Automatically | Checkbox | Every image you download will automatically open your default download folder. Default value is `unchecked`
Enable "Save As" dialog window | Checkbox | Enabling this would allow you to choose any folder to save your image. If this is disabled, images will automatically save in your Downloads folder. Do not forget to turn off **Ask where to save each file before downloading on your browser** for this to work properly. Default value is `checked`
Enable notification when extension is updated | Checkbox | When the extension is updated, you will get a toast notification. Two buttons will appear. "What's new?" to link you to the Releases page on this repository and "OK" to dismiss the toast message. Default value is `checked`

## Twitter

Setting | Type | Description
:--|:--|:--
Include Website Title [Twitter] | Checkbox | Include the website title "Twitter" in the file name. Default value is `unchecked`
Include mention symbol @ | Checkbox | Include the @ or mention symbol before the username. Example `@twitteruser123`. Default value is `checked`
Include Tweet ID | Checkbox | Include the Tweet ID in the file name. Default value is `checked`
Include Date (Based on System Date) | Checkbox | If you want to include a date stamp on the file. Please note that this will be based on your computer's date and not the date from the tweet. Default value is `unchecked`
Prefer Locale Format | Checkbox | When `Include Date (Based on System Date)` is checked, the extension will load your country's preferred date format. By default, the value is `checked`. If you want to use a custom format, you must uncheck this box
Date Format | Select | Choose from a pre-defined format or use `custom` which allows you to customize the date format yourself
Custom Date/Time Format | Text | Here you can set your own format. Kindly refer to the table below on what is accepted in this field. The Date Format field must be set to `custom` for the changes to reflect in the file name
Prefix | Text | If you want to add a prefix in the file name, you can include it here. Note, to trigger this, you must select the other context menu option called **Save As (AutoRename) with Prefix**


## LINE BLOG

Setting | Type | Description
:--|:--|:--
Include website title [LINE BLOG] | Checkbox | Include the website title "LINE BLOG" in the file name. Default value is `unchecked`
Include blog title | Checkbox | Include the blog name in the file name. Default value is `unchecked`
Include Date (Based on System Date) | Checkbox | If you want to include a date stamp on the file. Please note that this will be based on your computer's date and not the date from the blog. Default value is `unchecked`
Date Format | Select | Choose from a pre-defined format or use `custom` which allows you to customize the date format yourself
Custom Date/Time Format | Text | Here you can set your own format. Kindly refer to the table below on what is accepted in this field. The Date Format field must be set to `custom` for the changes to reflect in the file name
Prefix | Text | If you want to add a prefix in the file name, you can include it here. Note, to trigger this, you must select the other context menu option called **Save As (AutoRename) with Prefix**


## Reddit


Setting | Type | Description
:--|:--|:--
Include Website Title [Reddit] | Checkbox | Include the website title "Reddit" in the file name. Default value is `unchecked`
Include Subreddit Post ID | Checkbox | Include the subreddit post id
Date Format | Select | Choose from a pre-defined format or use `custom` which allows you to customize the date format yourself
Custom Date/Time Format | Text | Here you can set your own format. Kindly refer to the table below on what is accepted in this field. The Date Format field must be set to `custom` for the changes to reflect in the file name
Prefix | Text | If you want to add a prefix in the file name, you can include it here. Note, to trigger this, you must select the other context menu option called **Save As (AutoRename) with Prefix**


## Date and Time Format Configuration

This section are the list of available formats that you can enter in the Custom Date/Time Format text field.

For example if you enter this in the text field: mm_dd_yyyy will be shown as `06-01-2021`

Name | Keyword | Output
:--|:--|:--
Month | M <br/> Mo <br/> MM <br/> MMM <br/> MMMM| 1,2,3... <br/> 1st, 2nd, 3rd <br/> 01, 02, 03 </br><br/> Jan, Feb, Mar <br/> January, February, March
Quarter | Q <br/> Qo | 1,2,3,4 <br/> 1st, 2nd, 3rd, 4th


