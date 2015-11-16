NavigateToPageAction represents an action that switches the current visual to a specified Page. 

This Behaviors enables the navigation to `TargetPage` with the option of passing navigation arguments via `Parameter`

## Sample Code
### XAML
```
Button x:Name="button">
    &lt;Interactivity:Interaction.Behaviors>
        &lt;Interactions:EventTriggerBehavior EventName="Click" SourceObject="{Binding ElementName=button}">
            &lt;Interactions:NavigateToPageAction TargetPage="XAMLBehaviorsSample.NavigatePageSample"/>
        &lt;/Interactions:EventTriggerBehavior>
    &lt;/Interactivity:Interaction.Behaviors>
&lt;/Button>
```