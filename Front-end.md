Whenever a card can be chosen (mainly in the Senate phase, but also in the Forum, revenue or probably any other phase), we need to get :

* The ID of the card
* A slot to drop it to

We also need to :

* Filter the cards, so only eligible cards can be dropped on a slot
* Give some kind of helper to quickly show which cards are eligible (for example by greying out those that are not)

For this, we will use jQuery draggable & droppable, and cards being dragged and dropped will be cloned helpers.

The JS code to init is :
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
                    //snap: '.sprite-CardSlot', 
                    helper: 'clone' 
                }); 
            }); 
            $('div[id^="CardSlot"]').droppable( {
                drop: handleDropEvent
            } );
        }