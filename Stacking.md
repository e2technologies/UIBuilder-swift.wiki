Stacks are used to "stack" elements vertically or horizontally.  This will
allow more complex views to be easily created.

The stacking logic uses a concept referred to as an *element* that is intended
to wrap the desired layout features of a view.  The *element* has the following
attributes

 - view - The view that this element is focused on.  If no view is set, the element
   will create one
 - margin - The "outside" spacing that is used when this view is added to a parent (default: 0)
 - padding - The "inner" spacing that is used when a view is added to this view (default: 0)
 - height - The height of the view (default: nil)
 - width - The width of the view (default: nil)
 - valign - The vertical alignment of the view (options: top, center, bottom, default: top)
 - halign - The horizontal alignment of the view (options: left, center, right, default: left)

The attributes are set by building the element.  An example for a normal view is shown below

``` swift
let view = UIView()

// Create the element and set the height, width, and alignment of the element
let element = view.element.width(50).height(100).valign(.top).halign(.left)

// Generate the new view
let builtView = element.build()
```

The stacking logic will use the above attributes to calculate the sizing of the different
views as it generates the stack.

There are 3 types of elements

 - UIBuilderView - wraps a normal view so that the above attributes can be defined for it
 - UIBuilderStack - generates a horizontal or vertical stack of views using an array of elements

The standard *UIBuilderView* does not do much by itself.  It will only set the *height* 
and *width* constraints when "build()" is called and return the view.  It is more intended
to provide layout information when the element is used in a stack view.

The *UIBuilderStack* element take an array of *elements* and lays them out vertically or 
horizontally using the rules that were supplied by the elements.  

The stack builder behaves as follows.  

 - Iterates through the elements building each one
 - Chains the elements together vertically by locking the last elements
   bottom edge to the new elements top edge (including margins and padding)
   - The elements are horizontally aligned using the provided rules by locking
     to the appropriate edge (or center) as defined
 - As it iterates through the elements, it will keep track of the height/width
   required by the sub elements
   - If all of the elements have a height defined, then the height is deemed static
     and the builder will set the height if a height has not already been specified.
   - The same thing will happen for the width.

The stack builder uses the same algorithm for both vertical and horizontal by
translating the horizontal axis to look like vertical.  For example, the
"padding" and "margin" are wrapped in a translator that when in horizontal,
the ".left" will return ".bottom". This simplifies the implementation and 
ensures that the horizontal and vertical behave identically. 

The stack builder will also calculate the "height" and/or "width" if it is static
and create a constraint for it if none was already specified.  For example, if
a horizontal stack has 3 elements and each has the width specified as 50px,
then the builder will infer that the width of the entire stack is 150px and
create a constraint for it accordingly.

To illustrate, we'll use an example of creating the American flag with a series
of horizontal and vertical stacks.  The code for this is  below

```swift
import UIKit
import UIBuilder

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        self.view.backgroundColor = UIColor.gray
        
        let stripeHeight: CGFloat = 20
 
        // Build the top side
        let blueSquare = UIView()
        blueSquare.backgroundColor = UIColor.blue
        let blueSquareElement = blueSquare.element.height(7*stripeHeight).width(7*stripeHeight).halign(.left).valign(.top)
        
        var tStripes = [UIBuilderElement]()
        for i in 0..<7 {
            let stripe = UIView()
            stripe.backgroundColor = (i % 2) == 0 ? UIColor.red : UIColor.white
            tStripes.append(stripe.element.height(stripeHeight))
        }

        let topRightStripes = UIBuilder.stack(vertical: tStripes)
        let topHStack = UIBuilder.stack(horizontal: [blueSquareElement, topRightStripes])
        
        // Build the bottom side
        var bStripes = [UIBuilderElement]()
        for i in 0..<7 {
            let stripe = UIView()
            stripe.backgroundColor = (i % 2) == 0 ? UIColor.white : UIColor.red
            bStripes.append(stripe.element.height(stripeHeight))
        }
        let bottomVStack = UIBuilder.stack(vertical: bStripes)
     
        // Combine the top and bottom
        let mainView = UIBuilder.stack(vertical: [topHStack, bottomVStack]).build()
        
        self.view.addSubview(mainView)
        self.view.constrain.leftEdges(mainView).build()
        self.view.constrain.rightEdges(mainView).build()
        self.view.constrain.topEdges(mainView).build()
    }

}
```