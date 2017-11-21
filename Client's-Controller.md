As mentioned above, Controller takes orders from the user and interacts with the whole system. Its state depends on what tool is selected (left side in the following figure). For each painting tool it has 3 event handlers:

* Mouse down on the canvas
* Mouse drag on the canvas
* Mouse release

![toolbar](https://github.com/bahriddin/wedraw/blob/master/blob/img/toolbar.png)

When one tool is selected and an event occurred, the controller runs model’s relative method and puts parameters for this tool (figure above, right side). For all tools, these events interact in the same way except select area tool. This is because, with the selected area, type of action depends on the place user clicked related to the selected area. 

![areas](https://github.com/bahriddin/wedraw/blob/master/blob/img/areas.png)

When User clicks the mouse on:
* Area 0: controller will run move action.
* Area 1: horizontal resize action.
* Area 2: vertical resize action.
* Area 3: diagonal resize action.
* Area 4: Unselect action.

The Controller also qualifies system to **create new whiteboard, load existing one, save board or save board as** and **close board** operations. Only the manager is eligible to run those commands except the last one because it is exactly same with clicking “x” button. When the manager clicks any of those buttons from Menu panel, Controller will run AdminModel’s relative methods to send a request to the server. All of these requests are Message object with different types:
* **New** and **Load** operations’ Message type is _LOAD_CANVAS_. Content value of the message for Load operation is canvas name while for New operation it is null.
* **Save** and **Save As** operations will send _SAVE_CANVAS_ type Messages.
* **Close** operation sends Message with _SHUTDOWN_ type. If Manager closes the window, everyone receives _SHUTDOWN_ message. If the simple client closes, the system warns manager and removes username from the panel.