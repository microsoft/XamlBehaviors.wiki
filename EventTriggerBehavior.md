EventTriggerBehavior listens for a specific event on its source and executes an action when the event is fired.

This Behaviors listens for the specified `EventName` to happen on `SourceObject` in order to execute. 

## Sample Code
### XAML
```xml
<Button x:Name="button">
    <Interactivity:Interaction.Behaviors>
        <Interactions:EventTriggerBehavior EventName="Click" SourceObject="{Binding ElementName=button}">
            <Interactions:ChangePropertyAction TargetObject="{Binding ElementName=DataTriggerRectangle}" PropertyName="Fill" Value="{StaticResource PaleYellowBrush}"/>
        </Interactions:EventTriggerBehavior>
    </Interactivity:Interaction.Behaviors>
</Button>
```