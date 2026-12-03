# How to Customize the Toolbar in a Blazor Rich Text Editor Component

The [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) is a feature-rich WYSIWYG HTML editor and WYSIWYG Markdown editor.

This quick-start project helps to customize the toolbar in the Blazor Rich Text Editor of Syncfusion in a Blazor WebAssembly App. This example explains how to add new built-in toolbar items, explains toolbar types, enable, and disable toolbar floating. Also, explains how to customize the quick toolbar for Links and Images in the RTE.

## Features

- **Custom toolbar configuration** - Demonstrates how to customize the Rich Text Editor toolbar with tailored command collections.
- **Toolbar item management** - Shows how to add, remove, reorder, and organize toolbar items based on application requirements.
- **Custom editing experience** - Creates a streamlined editing interface by exposing only the tools relevant to end users.
- **Built-in formatting commands** - Supports commonly used editing actions such as bold, italic, underline, lists, alignment, and more.
- **Enhanced user productivity** - Improves content authoring efficiency through a customized and intuitive toolbar layout.
- **Flexible toolbar design** - Allows toolbar configurations to be adapted for different content creation scenarios and user roles.
- **Responsive toolbar behavior** - Ensures toolbar items are displayed appropriately across desktop, tablet, and mobile devices.
- **Rich content authoring** - Provides a personalized editing environment for creating and formatting rich text content.
- **Syncfusion Rich Text Editor integration** - Showcases toolbar customization capabilities available in the Syncfusion Blazor Rich Text Editor component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomizingToolbar.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomizingToolbar.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Further help
To get more help, check out the [ASP.NET Core Blazor documentation](https://docs.microsoft.com/en-us/aspnet/core/blazor).

## Features and benefits

### WYSIWYG HTML editor
The Blazor Rich Text Editor component can be used as a WYSIWYG HTML editor. It allows users to view and change the content to HTML markup and to view the HTML source using the Code View icon.

### Markdown editor
The Blazor Rich Text Editor control can be used as a Blazor WYSIWYG Markdown Editor. It allows the content to be in the markdown format. The typed markdown syntax content can be previewed using a third-party plugin.

### Inline mode
Makes the inline HTML editor to show up when you click or select the content in an editable area.

### WYSIWYG HTML editor Iframe mode
The Blazor Rich Text Editor supports Iframe editing with customized Iframe attributes. It also easily changes the appearance of the Iframe editor’s content when using external CSS and script files.

### HTML editor toolbar
The WYSIWYG HTML editor toolbar provides a variety of commands for editing and formatting the content. You can format text, paragraphs, and insert images,  hyperlinks, tables, lists, etc. The tool commands are grouped based on related functionality.

### Insert images and links
Insert images to the content from a local path or server path with image captions and then link URLs to the images. Upload images to a server with drag-and-drop or file upload. Insert or change the hyperlinks with customization options such as display text, tooltip, and link to be opened in a new window.

### Full screen text editor
The built-in option makes the WYSIWYG HTML editor full screen size (full page editor) for editing the content.

### Source code (HTML) view
Examine and edit the HTML code directly in the source code and view the preview result (HTML live editor).

### Auto hyperlink of URL
Configured to turn text into a hyperlink automatically when the user types the URL as a plain text.

### Blazor form validations
The Blazor Rich Text Editor is a form component that seamlessly supports forms and obtains values on form submission. The two types of validation are,
*	Required validation
*	Maximum length validation

### Resizable editor
The Rich Text Editor for Blazor has built-in resizable support that helps widen or shrink the content area.

### Touch-friendly and responsive WYSIWYG editor
The Rich Text Editor for Blazor (mobile HTML editor) recognizes touch gestures, allowing the user to swipe left or right to move the toolbar. The responsive, mobile-friendly design provides the best user experience on all mobiles, tablets, and desktop form factors.

### Globalization

#### Right to Left (RTL)
Allows the text direction and layout of the text editor to be displayed from right to left. This improves the user experience and accessibility for RTL languages such as Arabic, Farsi, Hebrew, etc.

#### Localization
Customize all static texts used in the Blazor Rich Text Editor component using the localization library.

## Related links
[Learn More about Blazor Rich Text Editor](https://www.syncfusion.com/blazor-components/blazor-wysiwyg-rich-text-editor?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples) <br/><br/>
[Download Free Trial](https://www.syncfusion.com/downloads?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples) <br/><br/>
[Pricing](https://www.syncfusion.com/sales/products/blazor?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples) <br/><br/>
[Documentation](https://help.syncfusion.com/rich-text-editor-sdk/blazor/rich-text-editor/getting-started-webapp/?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples) <br/><br/>
[Online Examples](https://blazor.syncfusion.com/demos/rich-text-editor/overview?theme=fluent2?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples) <br/><br/>
[Watch a How-to Video](https://www.syncfusion.com/tutorial-videos/blazor/rich-text-editor?title=create-a-rich-text-editor-in-a-blazor-server-application) <br/><br/>
[Community Forums](https://www.syncfusion.com/forums/blazor-components/rich-text-editor?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples) <br/><br/>
[Suggest a feature](https://www.syncfusion.com/feedback/blazor-components?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples)

## About Syncfusion Blazor Components
Syncfusion's [Blazor components](https://www.syncfusion.com/blazor-components?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples) library offers over 70 UI components to work with Blazor server-side and client-side (Blazor WebAssembly) projects seamlessly. In addition to Rich Text Editor, we provide popular Blazor components such as [DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples), [Charts](https://www.syncfusion.com/blazor-components/blazor-charts?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples), 
[Scheduler](https://www.syncfusion.com/blazor-components/blazor-scheduler?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples), [Diagram](https://www.syncfusion.com/blazor-components/blazor-diagram?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples), and [Word Processor](https://www.syncfusion.com/blazor-components/blazor-word-processor?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples).

## About Syncfusion
Founded in 2001 and headquartered in Research Triangle Park, N.C., Syncfusion has more than 23,000+ customers and more than 1 million users, including large financial institutions, Fortune 500 companies, and global IT consultancies.
 
Today, we provide 1600+ controls and frameworks for web
([Blazor](https://www.syncfusion.com/blazor-components?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[ASP.NET Core](https://www.syncfusion.com/aspnet-core-ui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[ASP.NET MVC](https://www.syncfusion.com/aspnet-mvc-ui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[ASP.NET WebForms](https://www.syncfusion.com/jquery/aspnet-webforms-ui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[JavaScript](https://www.syncfusion.com/javascript-ui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[Angular](https://www.syncfusion.com/angular-ui-components?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[React](https://www.syncfusion.com/react-ui-components?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[Vue](https://www.syncfusion.com/vue-ui-components?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
and 
[Flutter](https://www.syncfusion.com/flutter-widgets?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples)),
mobile
([Xamarin](https://www.syncfusion.com/xamarin-ui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[Flutter](https://www.syncfusion.com/flutter-widgets?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[UWP](https://www.syncfusion.com/uwp-ui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
and
[JavaScript](https://www.syncfusion.com/javascript-ui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples)),
and desktop development ([Windows
Forms](https://www.syncfusion.com/winforms-ui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[WPF](https://www.syncfusion.com/wpf-ui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples),
[WinUI(Preview)](https://www.syncfusion.com/winui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples)
and
[UWP](https://www.syncfusion.com/uwp-ui-controls?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples)).
We provide ready-to-deploy enterprise software for dashboards, reports,
data integration, and big data processing. Many customers have saved
millions in licensing fees by deploying our software.

		
<hr style="height:0.3px;border:none;color:lightgrey;background-color:lightgrey;" />

<p align="center">
  <a href="mailto:sales@syncfusion.com?Subject=Syncfusion Blazor Rich Text Editor - Github" target="_top">sales@syncfusion.com</a> | <a href="https://www.syncfusion.com?utm_source=github&utm_medium=listing&utm_campaign=blazor-rich-text-editor-github-samples">www.syncfusion.com</a> | 1-888-9 DOTNET <br>
</p>
