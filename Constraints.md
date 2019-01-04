Constraints are created using the "UIBuilderConstraint" class.  The class is 
invoked by using the "constrain" property of a view.  An example of this is 
shown below

``` swift
let parent = UIView()
let child = UIView()

// You must add the child to the parent before applying constraints
parent.addSubview(child)

// Make the child a "50px" x "50px" square ...
child.constrain.attribute(.width).constant(50).build()
child.constrain.attribute(.height).constant(50).build()

// ... Located in the top left corner "10px" from the edges
parent.constrain.from(child).attribute(.left).to(parent).attribute(.left).constant(10).build()
parent.constrain.from(child).attribute(.top).to(parent).attribute(.top).constant(10).build()
```

The class provides some helper methods to simplify this.  Using these, the 
above example can be re-written as follows

``` swift
// Make the child a "50px" x "50px" square ...
child.constrain.width(50).build()
child.constrain.height(50).build()

// ... Located in the top left corner "10px" from the edges
parent.constrain.leftEdges(child, innerSpacing: 10).build()
parent.constrain.topEdges(child, innerSpacing: 10).build()
```

Or to make things even simpler, the view also exposes some helper methods

``` swift
// Make the child a "50px" x "50px" square ...
child.constrainSize(CGSize(width: 50, height: 50))

// ... Located in the top left corner "10px" from the edges
parent.constrainTopLeft(child, innerSpacing: 10)
```

Now for a more complex example.  Lets say you want the following

```
 _________________________________________________________________
|   ___________________   _______________________________________  |
|  |                   | |                                       | |
|  |       View1       | |                                       | |
|  |      Width=50     | |                                       | |
|  |  Height=parent/2  | |                                       | |
|  |                   | |                                       | |
|  |___________________| |                 View3                 | |
|   ___________________  |            Width=parent-50            | |
|  |                   | |             Height=parent             | |
|  |       View2       | |                                       | |
|  |     Width=50      | |                                       | |
|  |  Height=parent/2  | |                                       | |
|  |                   | |                                       | |
|  |___________________| |_______________________________________| |
|__________________________________________________________________|
```

This breaks down as follows

 - View1
   - fixed width of 50px
   - top is locked to parent top
   - left is locked to parent left
   - bottom is locked to parent vertical center
 - View2
   - fixed width of 50px
   - bottom is locked to parent bottom
   - left is locked to parent left
   - top is locked to parent vertical center
 - View3
   - top is locked to parent top
   - bottom is locked to parent bottom
   - right is locked to parent right
   - left is locked to View1 or View2 right
     - this could also be locked to parent+50px

The code for this would look as follows

``` swift
let parent = UIView()
let view1 = UIView()
let view2 = UIView()
let view3 = UIView()

// You must add the child to the parent before applying constraints
parent.addSubview(view1)
parent.addSubview(view2)
parent.addSubview(view3)

// Setup view1
view1.width(50).build()
parent.constrainTopLeft(view1, innerSpacing: 10)
parent.constrain.aboveCenter(view1, topSpacing: 5).build()

// Setup view2
view2.width(50).build()
parent.constrainBottomLeft(view2, innerSpacing: 10)
parent.constrain.belowCenter(view2, bottomSpacing: 5).build()

// Setup view3
parent.constrain.leftRight(leftView: view1, rightView: view3, betweenSpacing: 10).build()
parent.constrain.topEdges(view3, innerSpacing: 10).build()
parent.constrain.rightEdges(view3, innerSpacing: 10).build()
parent.constrain.bottomEdges(view3, innerSpacing: 10).build()
```

## Constraint Methods

The constraint class defines the following methods to build the constraint

 - from - sets the "item" for the constraint (default: the parent view)
 - to - sets the "toItem" for the constraint
 - attribute - sets the attribute for the last "item" or "toItem" that was set in the build chain
 - relation - sets the relation for the constraint (default: .equal)
 - multiplier - sets the multiplier for the constraint (default: 1)
 - constant - sets the constant for the constraint (default: 0)
 - translate - sets if the builder should allow translations(default: false, see "allowTranslate" below)

## Constraint Helpers

The constraint class defines the following helpers that are built on top of the above methods

 - width - Creates a width constraint
 - height - Creates a height constraint
 - leftEdges - Locks the left edge of the view to the parents left edge
 - rightEdges - Locks the right edge of the view to the parents right edge
 - topEdges - Locks the top edge of the view to the parents top edge
 - bottomEdges - Locks the bottom edge of the view to the parents bottom edge
 - centerX - Locks the horizontal center to the parents horizontal center
 - centerY - Locks the vertical center to the parents vertical center
 - rightOfCenter - Locks the views left side to the horizontal center of the parent
 - leftOfCenter - Locks the views right side to the horizontal center of the parent
 - aboveCenter - Locks the views bottom side to the vertical center of the parent   
 - belowCenter - Locks the views top side to the vertical center of the parent
 - leftRight - Locks the right side of the left view to the left side of the right view (side by side)
 - topBottom - Locks the bottom of the top view to the top of the bottom view (above/below)

## UIView Helpers

UIView is extended to provide the following methods

 - constrainSize - Sets the size of the view (width and height)
 - constrainCenter - Centers the view inside of this view
 - constrainLeftCenter - Set the view to be left side, centered vertically
 - constrainRightCenter - Set the view to be right side, centered vertically
 - constrainTopCenter - Set the view to be at the top, centered horizontally
 - constrainBottomCenter - Set the view to be at the bottom, centered horizontally
 - constrainTopLeft - Set the view to be the top/left side
 - constrainTopRight - Set the view to be the top/right side
 - constrainBottomLeft - Set the view to be the bottom/left side
 - constrainBottomRight - Set the view to be the top/right side
 - constrainInside - Constrains to the inside of the view
 
### useMargin

Methods that apply constraints to edges provide an optional parameter named
*useMargin* that when set, the constraint will be applied to the parents margin
rather than the actual edge.

This default value for this is "true" meaning when omitted, the calls will
default to applying the constraint to the margined edge

### allowTranslate

UIView methods that apply constraints to edges provide an optional parameter named
"allowTranslate" that when set, the library will skip clearing the
"translatesAutoresizingMaskIntoConstraints" flag of the views involved in the constraint.
This is necessary when applying constraints to some standard iOS objects such as
the "contentView" of a UITableViewCell.

The default value for this is "false" meaning when omitted, the constraint
builder will default to clearing the "translatesAutoresizingMaskIntoConstraints" flag
for all views involved in the creation of the constraint.

Note that the constraint builder also has a helper called "translate()" that will
set "allowTranslate" to true.

## Further Reading

See the [source code](https://github.com/e2technologies/UIBuilder-swift/blob/master/UIBuilder/Classes/UIBuilderConstraint.swift) 
for more detailed descriptions of the methods.

For more information on creating constraints, please reference the [documentation](https://developer.apple.com/documentation/uikit/nslayoutconstraint).  Even with
a library like this to simplify using constraints, you still need to know what you
are doing.
