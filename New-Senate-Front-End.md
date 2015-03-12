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
{
    Type       => Label , card slot , drop down 
    Position   => The number of a display block 
    Value      => Text for labels or card slots
    Validation => For card slots :
                  an array of card ids the card slot can accept
               => For drop down lists :
                  an array of values
    Parameter  => To which parameter this element should be mapped.
                  If several elements map to the same parameter,
                  the results should be separated by ',' 
}
```

### Consuls

1. 'label' , 1 , 'Nominate for consularship' , NULL , NULL
2. 'card slot' , 2 , 'First Senator' , array of eligible senators card IDs , 0
3. 'card slot' , 2 , 'Second Senator' , array of eligible senators card IDs , 1

