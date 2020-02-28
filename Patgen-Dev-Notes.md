## General Comments Re. the Pattern AST

* In Rust, AST nodes should always be added via constructors, *not* direct struct literal creation
  * Good app note here on how to enforce that: https://words.steveklabnik.com/structure-literals-vs-constructors-in-rust
  * The constructor should append the new node to the AST immediately upon creation – code triggering a cycle must not have to think about whether it should be appended to a currently open reg transaction vs. the top-level, the node constructors will deal with that.
  * This will avoid multiple change points if a node struct field is added
* However, most AST node creation should be done by API methods, e.g. my_pin.drive(), vs. creating a Pin action node directly, though the latter will always be available throughout the Rust domain.
* AST nodes are immutable upon construction
* The AST itself should be thought of as immutable except for the following permitted mutations:
  * New nodes can (of course) be appended
  * New nodes can be inserted, e.g. before_last_cycle
  * Nodes can be deleted
* The above exceptions are removed and the AST is fully immutable once the frontend pattern definition stage is complete and backend generation (rendering) begins
* All mutations (e.g. clean up, optimizations, compressions) are then done by processing (walking) the AST and outputting a new one.
* Only the master AST needs to be kept in static memory, derivatives could be ephemeral and would generally be discarded as processing moves onto the next stage AST. That said, the system will support derivative AST storage…

## AST Storage

* A new mutable static should be added here similar to DUT, propose it is called TESTS - https://github.com/Origen-SDK/o2/blob/master/rust/origen/src/lib.rs#L36
  * Name chosen instead of ‘PATTERNS’ since this could/should grow to include things that are not strictly in the pattern domain and it is more like a representation of the current test – e.g. could include pin force/measure nodes, etc.
  * Propose to have a separate one for test programs in future, e.g. FLOWS to avoid borrow issues

## Node Definitions and APIs

## Python Domain

## API and App Coding-Style Comments
