The box model refers to the composition of elements on a page. When you specify the
height or width of an element, you’re setting the content size—any padding, border, and
margin will be added to that.

![](https://i.imgur.com/pBRSphO.png)

Applying **box-sizing: border-box** to an element changes the box model to a more pre-
dictable behavior. Setting height or width will control the size of the entire element,
including its padding and border.

![](https://i.imgur.com/84911dg.png)

Just because a feature is not supported in a particular browser doesn’t mean you
can’t use it. You can often provide **fallback** behavior for the older browsers as an
acceptable compromise.

The rules of the cascade are considered in this order. Figure 1.3 shows how they’re
applied at a higher level.

![](https://i.imgur.com/9w1u9om.png)

**Pseudo-class selectors** (for example, :hover ) and **attribute selectors**
(for example, [type="input"] ) each have the same specificity as a class selec-
tor. The universal selector ( * ) and combinators ( > , + , ~ ) have no effect on
specificity.

### Two rules of thumb
As you may know, there are two common rules of thumb for working with the cascade.
Because these can be helpful, here’s a reminder:

1. **Don’t use IDs in your selector**. Even one ID ratchets up the specificity a lot. When
you need to override the selector, you often don’t have another meaningful ID
you can use, so you wind up having to copy the original selector and add
another class to distinguish it from the one you are trying to override.

2. **Don’t use !important**. This is even more difficult to override than an ID, and once
you use it, you’ll need to add it every time you want to override the original declaration—and then you still have to deal with the specificity.

These two rules can be good advice, but don’t cling to them forever. There are exceptions where they can be okay, but never use them in a knee-jerk reaction to win a specificity battle.