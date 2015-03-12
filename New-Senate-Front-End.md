Idea : To create forms dynamically, based on parameters passed from the senate_view function.

Forms should be created based on :
* List of elements (labels, drop down lists, card slots, etc) and indications of layout (which elements comes after which other element)
* Validation rule for card slots (_e.g. Only prior Consuls can be proposed as Censors_)
* Lists of fields with a variable number of elements for some proposals (governorship proposals can include more than one province, Concessions proposals can include more than one concession, etc)
* Mapping of fields with proposal parameters, since each proposal accepts a variable number of parameters with variable formats (e.g. A "Deploy" proposal results in 5X parameters, the third one being a comma separated list of regular legions, veterans, and specific veterans )

All this should happen in one Form in the _**action_senate.twig**_ template

senate_view :
The output is an array of elements with the following format :
```
Elements
{
    Type       => Label , card slot , drop down 
    Position   => The number of a display block 
    Value      => Text for labels or card slots
                  array of {Value , Text} for drop down list
    Parameter  => To which parameter this element should be mapped.
                  If several elements map to the same parameter,
                  the results should be separated by ',' 
}

Validation
{
    Key        => To which element above it applies to
    Test       => in|out|different
    Values     => an array of values :
                 Card ids for card slots
                 {Value , Text} for drop down list
                 Element key for 'different'
}
when test is 'in' : The value must be in the values list
when test is 'out' : The value must not be in the values list
when test is 'different' : This element must be different
                           than the element in 'values'  
```

### Consuls

Elements
* 0 => 'label' , 1 , 'Nominate for consularship' , NULL
* 1 => 'card slot' , 2 , 'First Senator' , 0
* 2 => 'card slot' , 2 , 'Second Senator' , 1

Validation
* 0 => 1 , 'in' , array of eligible senators card IDs
* 1 => 2 , 'in' , array of eligible senators card IDs
* 2 => 1 , 'different' , 2
* 3 => 2 , 'different' , 1
