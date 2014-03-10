### 0.5

* Migrate from DOMBuilder to React
* Generate `React.DOM` components
* Uncontrolled components, no changes needed to cleaning/validation process
* Build data object from the DOM using `formData()`

### 0.6

???

### Feature Grab-Bag

* Support for partial cleaning/validation
  * One field at a time (for onChange validation)
  * Means of registering dependent fields

* Support for Async validation
  * Simplest use case - is this field unique? Need to do a call and check.
  * `isAsync` or similar per field?
  * Use arity of clean<FieldName>(cb) and clean(cb) to determine if they need async
  * An error to invoke validation on an `isAsync` form/field without a callback

**Client**
* onChange validation - whole form or per-field
  * Form already holds input data & validation state - just have to give it a component function which triggers forceUpdate?
  * New argument at the form and field level that controls turning on  registering an onChange (or suitable event chosen by individual Widgets?)
  * React component creates form, passes callback to update state, form/BoundField manages passing event handler to the input, validates when triggered, tells component when to update... does that sound too easy?
* Make FormSets API more suitable for the client side
  * _forms caches forms on first render
  * Uncontrolled hidden fields don't reflect changes made to a FormSet instance in its management form on next render.
  * Different bound/not-bound behaviour, e.g. where the number of extra forms being displayed is determined. This means you need to do different things to add/remove forms depending on boung status.
    * Would keeping that distinction (needed on the server) and providing new API for the mutable client-side fun which handles the differences do the trick?

**Server**
* Get usage in String template engines working again
  * toString() methods which are only included in a specific build and call Reaact.renderComponentToString, wrapping with React.createClass as neccessary?
  * Stick with server/browser flag or move to separate builds, source never directly used?

**Bonus**
* Version for use with server-side string-based templates. Created an html branch which avoids direct references to React.DOM

Can we externalise the working state of a Form, or just inject it into one form to be used over and over again? Thus is potentially part of the solution for making FormSets play nice with React and with the client in general - what if we only ever create a single form instance and reuse it tweaking a variable indicating a virtual index within the set. We just then need to keep lists of cleanedData and errors which are actually held independently of the workhorse instance.