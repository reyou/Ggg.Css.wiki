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