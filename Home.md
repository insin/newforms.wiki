## Development

### 0.5 (released)

* Migrate from DOMBuilder to React
* Generate `React.DOM` components
* Manual validation, no changes needed to cleaning/validation process
* Build data object from the DOM using `formData()`
* Make FormSet API more suitable for the client side

### 0.6 (in-development version)

* Support for partial cleaning/validation
* Interactive validation - whole form or per-field

### Feature Grab-Bag

**Everywhere**
* Disabled/hidden fields
  * Add Field properties for hiding a field entirely or rendering its widget as disabled.
  * Validation/cleaning should skip over disabled/hidden fields
  * Pro: Enables future dynamic use of these, as fields are always present rather than being added or deleted in the constructor
    * Removes the need to construct a new form instance for dynamic fields in correct order.
* Support for Async validation
  * Simplest use case - is this field unique? Need to do a call and check.
  * `isAsync` or similar per field?
  * Use arity of clean<FieldName>(cb) and clean(cb) to determine if they need async
  * An error to invoke validation on an `isAsync` form/field without a callback

**Client**
* Controlled components
  * Would allow users to use updateData to update the displayed form values
  * The necessary onChange handling for this is already in place in form._handleFieldChange
  * Controlled components were backed out in https://github.com/insin/newforms/commit/8e1b834611e1de77a39e854d19c3d4893339a703
    * Could re-add the value/defautValue flipping and allow a form to be created with controlled: true
* Is there a common approach that could be used to tweak particular field or widget properties on the fly?
  * Dynamic hidden/disabled fields
  * Dynamic field choices
  * These would be reacting to a change in...?
    * initial/data
    * cleanedData
    * any additional state the user needs to pass in
      * Example: Showing/hiding form fields based on external controls/state.

**Server**
* Get usage in String template engines working again
  * toString() methods which are only included in a specific build and call Reaact.renderComponentToString, wrapping with React.createClass as neccessary?
  * Stick with server/browser flag or move to separate builds, source never directly used?

**Bonus**
* Version solely for use with server-side string-based templates. Created an html branch which avoids direct references to React.DOM

Can we externalise the working state of a Form, or just inject it into one form to be used over and over again? Thus is potentially part of the solution for making FormSets play nice with React and with the client in general - what if we only ever create a single form instance and reuse it tweaking a variable indicating a virtual index within the set. We just then need to keep lists of cleanedData and errors which are actually held independently of the workhorse instance.