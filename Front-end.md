Whenever a card can be chosen (mainly in the Senate phase, but also in the Forum, revenue or probably any other phase), we need to get :

* The ID of the card
* A slot to drop it to

We also need to :

* Filter the cards, so only eligible cards can be dropped on a slot
* Give some kind of helper to quickly show which cards are eligible (for example by greying out those that are not)

For this, we will use jQuery draggable & droppable, and cards being dragged and dropped will be cloned helpers.

The JS code to init is :
```
function init() {
    $('div[id^="Card_"]').each(function() {
         $(this).draggable({
            scroll:true,
            start: function (event, ui) {
               $(this).data("startingScrollTop",window.pageYOffset);
            },
            drag: function(event,ui){
               var st = parseInt($(this).data("startingScrollTop"));
               ui.position.top -= st;
            },
            cursor: 'move' ,
            helper: 'clone'
        });
    });

    $('div[id^="CardSlot"]').droppable( {
        drop: handleDropEvent
    } );
}
```

This init function will :
* make all div elements with an ID starting with "Card_" draggable
* Make all div elements with an ID starting with "CardSlot_" droppable
* Create a clone helper, so the dragged card stays in place but a clone is dragged
* Correct a common bug where the helper is offset when dragged
* Change the cursor to "move" when dragging
* Assign a "handleDropevent" function to the receiving card slots

Upon dropping, the receiving cards will trigger the handleDropevent function :
```
function handleDropEvent( event, ui ) {
    $(event.target).find('div[id^="Card_"]').remove();
    var clonedDraggable = ui.draggable.clone();
    clonedDraggable.css({'margin-left':'0px'});
    $(this).append(clonedDraggable);
}
```

This function :
* Removes any card that might already be in the slot
* Creates a clone of the dragged card (otherwise the helper would be destroyed on drop)
* Adjusts the margin so the dragged element snaps nicely into place
* Puts the cloned card inside the slot