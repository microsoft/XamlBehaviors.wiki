CallMethodAction represents an action which when triggered, calls a method on a specified object. 
                       
## Sample Code:
### XAML
```xml
<Button x:Name="button">
    <Interactivity:Interaction.Behaviors>
        <Interactions:EventTriggerBehavior EventName="Click" SourceObject="{Binding ElementName=button}">
            <Interactions:CallMethodAction TargetObject="{Binding}" MethodName="IncrementCount"/>
        </Interactions:EventTriggerBehavior>
    </Interactivity:Interaction.Behaviors>
</Button>
```