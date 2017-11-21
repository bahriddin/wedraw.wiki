This part draws objects. For drawing, we have 3 canvases with the same size and in the same position. This helps us to do different operations in different layers.

![Layers](https://github.com/bahriddin/wedraw/blob/master/blob/img/layers.png)

Network layer has the highest priority, which means all changes should be moved to it at the end and all other layers will be cleared. For drawing any object, the Model module should assign a layer. All drawing methods work pretty simply except select area. **SelectArea** method cuts the part from the network and local layers and pastes to the temporary layer and covers with a dashed rectangle. Resizing and moving process will occur in the temporary layer. When user unselects, then we move it to the local layer (clear temporary layer and paste it to the local layer). Moving objects from local layer to the network layer commands are run by Model part.
