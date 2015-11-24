<img src="images/rec-controller.png" align="right" />
The drawer controller is an advanced inventory routing block and the heart of a drawer network.  It will search for any connected drawer within 12 blocks, and then expose all of those drawers as a large combined inventory. This lets you hook up a single pipe, tube, duct, spark, storage bus, etc. and interact with the entire bank of drawers.

#### Range
<img src="images/scr-controller-range.png" />

A controller has a default range of 12 blocks along any axis.  Thus it can "see" any drawer within a 25x25x25 cube centered around the controller, so long as the drawer is connected directly to the controller or by a chain of other drawers or trim blocks, and the chain is itself fully contained within that bounding cube.  It does not matter if the chain itself is long and winds around.  In this sense, drawers implicitly act as pipes for the storage network.  Trim blocks are an alternative connecting block.

#### Manual Interaction
A controller can be interacted with manually to insert items into connected drawers.  A single right-click with an item will insert that item into the drawer network.  Double right-clicking will attempt to dump your entire inventory into the drawer network, as long as there is a corresponding item already held in one of the destination drawers.

Using a [[Drawer Key]] on a controller will cause all connected drawers to lock or unlock.  Using a [[Concealment Key]] on a controller will cause any connected drawers to show or hide their labels.

#### Automatic Interaction
<img src="images/scr-controller.png" />

Controllers can be hooked up to hoppers, pipes, ducts, storage buses, or any other block that expects to work with a generic IInventory (like a chest).  These external devices and transport blocks will be able to pull any item from the connected drawer network, or insert items into the network.