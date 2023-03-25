# Documentation
## Classes
### SuggestionGroup
  - ``` SuggestionBase: table ```
  - ``` AddSuggestions(...: userdata/string/number) ```
    - Adds the Suggestions to the SuggestionBase.
    - Fires an event in SuggestionGroup called '.Added(Value)'

Example: ``` SuggestionGroup.AddSuggestions("Foo") ``` <-- Adds a singular element of type 'string'.

Example: ``` SuggestionGroup.AddSuggestions({"Foo", bar, 1}) ``` <-- Adds multiple elements of types: 'string', 'userdata' and 'number'.
  - ``` RemoveSuggestions(...: userdata/string/number) ```
    - Removes the Suggestions from the SuggestionBase.
    - Fires an event in SuggestionGroup called '.Removed(Value, Index: number)'

Example: ``` SuggestionGroup.RemoveSuggestions("Foo") ``` <-- Removes a singular element of type 'string'.

Example: ``` SuggestionGroup.RemoveSuggestions({"Foo", bar, 1}) ``` <-- Removes multiple elements of types: 'string', 'userdata' and 'number'.
  - ```Removed(Value: userdata/string/number, Index: number)```

Example: ``` SuggestionGroup.Removed:Connect(function(Element, Index) end) ```
  - ```Added(Value: userdata/string/number, Index: number)```

Example: ``` SuggestionGroup.Added:Connect(function(Element) end) ```

## Methods
### NewSuggestionGroup
``` SuggestionService:NewSuggestionGroup(Name: string) ``` -> SuggestionGroup

Example: ```local Foo = SuggestionService:NewSuggestionGroup("bar") ```
### GetSuggestionGroup
``` SuggestionService:GetSuggestionGroup(Name: string) ``` -> SuggestionGroup

Example: ```local Foo = SuggestionService:GetSuggestionGroup("bar") ```