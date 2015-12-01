## XAML Behaviors API Reference

For documentation on using the XAML Behaviors API namespaces please refer to the following MSDN links:
* [Microsoft.Xaml.Interactions] (https://msdn.microsoft.com/en-us/library/microsoft.xaml.interactions%28v=vs.120%29.aspx)
     * [Microsoft.Xaml.Interactions.Core] (https://msdn.microsoft.com/en-us/library/microsoft.xaml.interactions.core%28v=vs.120%29.aspx)
     * [Microsoft.Xaml.Interactions.Media] (https://msdn.microsoft.com/en-us/library/microsoft.xaml.interactions.media%28v=vs.120%29.aspx)
* [Microsoft.Xaml.Interactivity] (https://msdn.microsoft.com/en-us/library/microsoft.xaml.interactivity%28v=vs.120%29.aspx)

## XAML Behaviors API Changes

When Behaviors were moved to the NuGet Package, the following changes were made to the API surface:
* To address a [bug with ChangePropertyAction] (https://github.com/Microsoft/XamlBehaviors/commit/6429c8008dad27b65c1bb0b06cf7e1be75fca621), the `PropertyName` property for ChangePropertyAction now takes the type `PropertyPath` instead of `string`. There is no noticeable difference when using the Behavior in XAML, only for code-behind. 