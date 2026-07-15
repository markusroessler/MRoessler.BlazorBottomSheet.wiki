### [MRoessler\.BlazorBottomSheet](MRoessler.BlazorBottomSheet 'MRoessler\.BlazorBottomSheet')

## BottomSheet Class

A BottomSheet that displays its contents in a [BottomSheetOutlet](MRoessler.BlazorBottomSheet.BottomSheetOutlet 'MRoessler\.BlazorBottomSheet\.BottomSheetOutlet')

```csharp
public class BottomSheet : Microsoft.AspNetCore.Components.ComponentBase, System.IAsyncDisposable
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [Microsoft\.AspNetCore\.Components\.ComponentBase](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.componentbase 'Microsoft\.AspNetCore\.Components\.ComponentBase') &#129106; BottomSheet

Implements [System\.IAsyncDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.iasyncdisposable 'System\.IAsyncDisposable')

| Properties | |
| :--- | :--- |
| [AdditionalAttributes](MRoessler.BlazorBottomSheet.BottomSheet.AdditionalAttributes 'MRoessler\.BlazorBottomSheet\.BottomSheet\.AdditionalAttributes') | Additional HTML attributes to render  \(see [ASP\.NET Core Blazor attribute splatting](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/splat-attributes-and-arbitrary-parameters?view=aspnetcore-10.0 'https://learn\.microsoft\.com/en\-us/aspnet/core/blazor/components/splat\-attributes\-and\-arbitrary\-parameters?view=aspnetcore\-10\.0')\) |
| [AllowClosedExpansion](MRoessler.BlazorBottomSheet.BottomSheet.AllowClosedExpansion 'MRoessler\.BlazorBottomSheet\.BottomSheet\.AllowClosedExpansion') | Whether to allow the user to close the sheet by dragging it \(Default: true\) |
| [AllowMaximizedExpansion](MRoessler.BlazorBottomSheet.BottomSheet.AllowMaximizedExpansion 'MRoessler\.BlazorBottomSheet\.BottomSheet\.AllowMaximizedExpansion') | Whether to allow the user to maximize the sheet by dragging it \(Default: false\) |
| [AllowMinimizedExpansion](MRoessler.BlazorBottomSheet.BottomSheet.AllowMinimizedExpansion 'MRoessler\.BlazorBottomSheet\.BottomSheet\.AllowMinimizedExpansion') | Whether to allow the user to minimize the sheet by dragging it \(Default: false\) |
| [AllowNormalExpansion](MRoessler.BlazorBottomSheet.BottomSheet.AllowNormalExpansion 'MRoessler\.BlazorBottomSheet\.BottomSheet\.AllowNormalExpansion') | Whether to allow the user to expand the sheet by dragging it \(Default: true\) |
| [BackgroundClass](MRoessler.BlazorBottomSheet.BottomSheet.BackgroundClass 'MRoessler\.BlazorBottomSheet\.BottomSheet\.BackgroundClass') | style class to apply on the BottomSheet background \(visible when [IsModal](MRoessler.BlazorBottomSheet.BottomSheet.IsModal 'MRoessler\.BlazorBottomSheet\.BottomSheet\.IsModal') is true\) |
| [ChildContent](MRoessler.BlazorBottomSheet.BottomSheet.ChildContent 'MRoessler\.BlazorBottomSheet\.BottomSheet\.ChildContent') | The BottomSheet's content\. Place [MinimizedExpansionMarker](MRoessler.BlazorBottomSheet.MinimizedExpansionMarker 'MRoessler\.BlazorBottomSheet\.MinimizedExpansionMarker') and [NormalExpansionMarker](MRoessler.BlazorBottomSheet.NormalExpansionMarker 'MRoessler\.BlazorBottomSheet\.NormalExpansionMarker') within this content for automatic height computation |
| [Class](MRoessler.BlazorBottomSheet.BottomSheet.Class 'MRoessler\.BlazorBottomSheet\.BottomSheet\.Class') | style class to apply on the BottomSheet element |
| [CloseOnBackgroundClick](MRoessler.BlazorBottomSheet.BottomSheet.CloseOnBackgroundClick 'MRoessler\.BlazorBottomSheet\.BottomSheet\.CloseOnBackgroundClick') | Whether to close the sheet when the background overlay is clicked \(Default: false\) |
| [DefaultExpansion](MRoessler.BlazorBottomSheet.BottomSheet.DefaultExpansion 'MRoessler\.BlazorBottomSheet\.BottomSheet\.DefaultExpansion') | [Expansion](MRoessler.BlazorBottomSheet.BottomSheet.Expansion 'MRoessler\.BlazorBottomSheet\.BottomSheet\.Expansion') to be applied when [IsOpen](MRoessler.BlazorBottomSheet.BottomSheet.IsOpen 'MRoessler\.BlazorBottomSheet\.BottomSheet\.IsOpen') is set to true \(Default: [Normal](MRoessler.BlazorBottomSheet.BottomSheetExpansion#MRoessler.BlazorBottomSheet.BottomSheetExpansion.Normal 'MRoessler\.BlazorBottomSheet\.BottomSheetExpansion\.Normal')\) |
| [Expansion](MRoessler.BlazorBottomSheet.BottomSheet.Expansion 'MRoessler\.BlazorBottomSheet\.BottomSheet\.Expansion') | the expansion state to apply \(Default: [Closed](MRoessler.BlazorBottomSheet.BottomSheetExpansion#MRoessler.BlazorBottomSheet.BottomSheetExpansion.Closed 'MRoessler\.BlazorBottomSheet\.BottomSheetExpansion\.Closed')\) |
| [ExpansionChanged](MRoessler.BlazorBottomSheet.BottomSheet.ExpansionChanged 'MRoessler\.BlazorBottomSheet\.BottomSheet\.ExpansionChanged') | |
| [Handle](MRoessler.BlazorBottomSheet.BottomSheet.Handle 'MRoessler\.BlazorBottomSheet\.BottomSheet\.Handle') | Use this to overwrite the default drag handle |
| [IsModal](MRoessler.BlazorBottomSheet.BottomSheet.IsModal 'MRoessler\.BlazorBottomSheet\.BottomSheet\.IsModal') | Whether to prevent interaction with the overlayed content \(Default: false\) |
| [IsOpen](MRoessler.BlazorBottomSheet.BottomSheet.IsOpen 'MRoessler\.BlazorBottomSheet\.BottomSheet\.IsOpen') | Alternative to [Expansion](MRoessler.BlazorBottomSheet.BottomSheet.Expansion 'MRoessler\.BlazorBottomSheet\.BottomSheet\.Expansion') for easier ViewModel bindings\. When set to true [DefaultExpansion](MRoessler.BlazorBottomSheet.BottomSheet.DefaultExpansion 'MRoessler\.BlazorBottomSheet\.BottomSheet\.DefaultExpansion') will be applied\. |
| [IsOpenChanged](MRoessler.BlazorBottomSheet.BottomSheet.IsOpenChanged 'MRoessler\.BlazorBottomSheet\.BottomSheet\.IsOpenChanged') | |
| [IsVisible](MRoessler.BlazorBottomSheet.BottomSheet.IsVisible 'MRoessler\.BlazorBottomSheet\.BottomSheet\.IsVisible') | Whether this sheet should generally be visible \(Default: true\)\. <br/> Note: this is separate from [Expansion](MRoessler.BlazorBottomSheet.BottomSheet.Expansion 'MRoessler\.BlazorBottomSheet\.BottomSheet\.Expansion') |
| [JavaScriptObjRef](MRoessler.BlazorBottomSheet.BottomSheet.JavaScriptObjRef 'MRoessler\.BlazorBottomSheet\.BottomSheet\.JavaScriptObjRef') | Reference to the JavaScript BottomSheet object\. You may use this to add event listeners\. |

| Methods | |
| :--- | :--- |
| [BuildRenderTree\(RenderTreeBuilder\)](MRoessler.BlazorBottomSheet.BottomSheet.BuildRenderTree(Microsoft.AspNetCore.Components.Rendering.RenderTreeBuilder) 'MRoessler\.BlazorBottomSheet\.BottomSheet\.BuildRenderTree\(Microsoft\.AspNetCore\.Components\.Rendering\.RenderTreeBuilder\)') | |
| [DisposeAsync\(\)](MRoessler.BlazorBottomSheet.BottomSheet.DisposeAsync() 'MRoessler\.BlazorBottomSheet\.BottomSheet\.DisposeAsync\(\)') | |
| [DisposeAsyncCore\(\)](MRoessler.BlazorBottomSheet.BottomSheet.DisposeAsyncCore() 'MRoessler\.BlazorBottomSheet\.BottomSheet\.DisposeAsyncCore\(\)') | Can be overriden in sub\-classes to dispose resources\. |
| [OnAfterRenderAsync\(bool\)](MRoessler.BlazorBottomSheet.BottomSheet.OnAfterRenderAsync(bool) 'MRoessler\.BlazorBottomSheet\.BottomSheet\.OnAfterRenderAsync\(bool\)') | |
| [OnInitialized\(\)](MRoessler.BlazorBottomSheet.BottomSheet.OnInitialized() 'MRoessler\.BlazorBottomSheet\.BottomSheet\.OnInitialized\(\)') | |
| [OnParametersSetAsync\(\)](MRoessler.BlazorBottomSheet.BottomSheet.OnParametersSetAsync() 'MRoessler\.BlazorBottomSheet\.BottomSheet\.OnParametersSetAsync\(\)') | |
| [RefreshHeightAsync\(\)](MRoessler.BlazorBottomSheet.BottomSheet.RefreshHeightAsync() 'MRoessler\.BlazorBottomSheet\.BottomSheet\.RefreshHeightAsync\(\)') | Recomputes the height for the current expansion\.  Can be invoked when the content height changed dynamically\. |
| [SetExpansionAsync\(int\)](MRoessler.BlazorBottomSheet.BottomSheet.SetExpansionAsync(int) 'MRoessler\.BlazorBottomSheet\.BottomSheet\.SetExpansionAsync\(int\)') | INTERNAL API |
| [WhenRenderedOnce\(\)](MRoessler.BlazorBottomSheet.BottomSheet.WhenRenderedOnce() 'MRoessler\.BlazorBottomSheet\.BottomSheet\.WhenRenderedOnce\(\)') | Use this to wait for the sheet render at least once\. <br/> Note: [JavaScriptObjRef](MRoessler.BlazorBottomSheet.BottomSheet.JavaScriptObjRef 'MRoessler\.BlazorBottomSheet\.BottomSheet\.JavaScriptObjRef') is initialized after the first render\. |
