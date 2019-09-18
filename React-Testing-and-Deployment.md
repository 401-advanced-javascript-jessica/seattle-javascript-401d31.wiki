Shallow Rendering API
Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components.

ShallowWrapper API
.find(selector) => ShallowWrapper
Find every node in the render tree that matches the provided selector.

.findWhere(predicate) => ShallowWrapper
Find every node in the render tree that returns true for the provided predicate function.

.filter(selector) => ShallowWrapper
Remove nodes in the current wrapper that do not match the provided selector.

.filterWhere(predicate) => ShallowWrapper
Remove nodes in the current wrapper that do not return true for the provided predicate function.

.hostNodes() => ShallowWrapper
Removes nodes that are not host nodes; e.g., this will only return HTML nodes.

.contains(nodeOrNodes) => Boolean
Returns whether or not a given node or array of nodes is somewhere in the render tree.

.containsMatchingElement(node) => Boolean
Returns whether or not a given react element exists in the shallow render tree.

.containsAllMatchingElements(nodes) => Boolean
Returns whether or not all the given react elements exists in the shallow render tree.

.containsAnyMatchingElements(nodes) => Boolean
Returns whether or not one of the given react elements exists in the shallow render tree.

.equals(node) => Boolean
Returns whether or not the current render tree is equal to the given node, based on the expected value.

.matchesElement(node) => Boolean
Returns whether or not a given react element matches the shallow render tree.

.hasClass(className) => Boolean
Returns whether or not the current node has the given class name or not.

.is(selector) => Boolean
Returns whether or not the current node matches a provided selector.

.exists([selector]) => Boolean
Returns whether or not the current node exists, or, if given a selector, whether that selector has any matching results.

.isEmpty() => Boolean
Deprecated: Use .exists() instead.

.isEmptyRender() => Boolean
Returns whether or not the current component returns a falsy value.

.not(selector) => ShallowWrapper
Remove nodes in the current wrapper that match the provided selector. (inverse of .filter())

.children() => ShallowWrapper
Get a wrapper with all of the children nodes of the current wrapper.

.childAt(index) => ShallowWrapper
Returns a new wrapper with child at the specified index.

.parents() => ShallowWrapper
Get a wrapper with all of the parents (ancestors) of the current node.

.parent() => ShallowWrapper
Get a wrapper with the direct parent of the current node.

.closest(selector) => ShallowWrapper
Get a wrapper with the first ancestor of the current node to match the provided selector.

.shallow([options]) => ShallowWrapper
Shallow renders the current node and returns a shallow wrapper around it.

.render() => CheerioWrapper
Returns a CheerioWrapper of the current node's subtree.

.renderProp(key)() => ShallowWrapper
Returns a wrapper of the node rendered by the provided render prop.

.unmount() => ShallowWrapper
A method that un-mounts the component.

.text() => String
Returns a string representation of the text nodes in the current render tree.

.html() => String
Returns a static HTML rendering of the current node.

.get(index) => ReactElement
Returns the node at the provided index of the current wrapper.

.getElement() => ReactElement
Returns the wrapped ReactElement.

.getElements() => Array<ReactElement>
Returns the wrapped ReactElements.

.at(index) => ShallowWrapper
Returns a wrapper of the node at the provided index of the current wrapper.

.first() => ShallowWrapper
Returns a wrapper of the first node of the current wrapper.

.last() => ShallowWrapper
Returns a wrapper of the last node of the current wrapper.

.state([key]) => Any
Returns the state of the root component.

.context([key]) => Any
Returns the context of the root component.

.props() => Object
Returns the props of the current node.

.prop(key) => Any
Returns the named prop of the current node.

.key() => String
Returns the key of the current node.

.invoke(propName)(...args) => Any
Invokes a prop function on the current node and returns the function's return value.

.simulate(event[, data]) => ShallowWrapper
Simulates an event on the current node.

.setState(nextState) => ShallowWrapper
Manually sets state of the root component.

.setProps(nextProps[, callback]) => ShallowWrapper
Manually sets props of the root component.

.setContext(context) => ShallowWrapper
Manually sets context of the root component.

.getWrappingComponent() => ShallowWrapper
Returns a wrapper representing the wrappingComponent, if one was passed.

.instance() => ReactComponent
Returns the instance of the root component.

.update() => ShallowWrapper
Calls .forceUpdate() on the root component instance.

.debug() => String
Returns a string representation of the current shallow render tree for debugging purposes.

.type() => String|Function|null
Returns the type of the current node of the wrapper.

.name() => String
Returns the name of the current node of the wrapper.

.forEach(fn) => ShallowWrapper
Iterates through each node of the current wrapper and executes the provided function

.map(fn) => Array
Maps the current array of nodes to another array.

.reduce(fn[, initialValue]) => Any
Reduces the current array of nodes to a value

.reduceRight(fn[, initialValue]) => Any
Reduces the current array of nodes to a value, from right to left.

.slice([begin[, end]]) => ShallowWrapper
Returns a new wrapper with a subset of the nodes of the original wrapper, according to the rules of Array#slice.

.tap(intercepter) => Self
Taps into the wrapper method chain. Helpful for debugging.

.some(selector) => Boolean
Returns whether or not any of the nodes in the wrapper match the provided selector.

.someWhere(predicate) => Boolean
Returns whether or not any of the nodes in the wrapper pass the provided predicate function.

.every(selector) => Boolean
Returns whether or not all of the nodes in the wrapper match the provided selector.

.everyWhere(predicate) => Boolean
Returns whether or not all of the nodes in the wrapper pass the provided predicate function.

.dive([options]) => ShallowWrapper
Shallow render the one non-DOM child of the current wrapper, and return a wrapper around the result.

Static Rendering API
Use enzyme's render function to generate HTML from your React tree, and analyze the resulting HTML structure.

render returns a wrapper very similar to the other renderers in enzyme, mount and shallow; however, render uses a third party HTML parsing and traversal library Cheerio. We believe that Cheerio handles parsing and traversing HTML extremely well, and duplicating this functionality ourselves would be a disservice.

## Full Rendering API (mount(...))
Full DOM rendering is ideal for use cases where you have components that may interact with DOM APIs or need to test components that are wrapped in higher order components.

Full DOM rendering requires that a full DOM API be available at the global scope. This means that it must be run in an environment that at least “looks like” a browser environment. If you do not want to run your tests inside of a browser, the recommended approach to using mount is to depend on a library called jsdom which is essentially a headless browser implemented completely in JS.

Note: unlike shallow or static rendering, full rendering actually mounts the component in the DOM, which means that tests can affect each other if they are all using the same DOM. Keep that in mind while writing your tests and, if necessary, use .unmount() or something similar as cleanup.