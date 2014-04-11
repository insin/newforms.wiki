## Development

### 0.5 (released)

* ☑ Migrate from DOMBuilder to React
* ☑ Generate `React.DOM` components
* ☑ Manual validation, no changes needed to cleaning/validation process
* ☑ Build data object from the DOM using `formData()`
* ☑ Make FormSet API more suitable for the client side

### 0.6 (in-development version)

* ☑ Support for partial cleaning/validation
  * ☑ The user shouldn't have to pass prefixed field names to `setData()`/`updateData()` - add a `prefixed` option, defaulting to `false`
* ☑ Interactive validation - whole form or per-field
  * ☐ Allow registration of multiple event handlers - `'auto'` validation should also add `onBlur` validation to text fields so the user gets feedback when leaving a required field if they didn't change anything.
* ☑ Controlled components
* ☑ Get FormSets working again in 0.6
  * ☐ Some state to indicate that `emptyPermitted` no longer applies would be useful for highlighting required fields in extra forms once the user has made a change.
* ☐ New API for updating `form.data` without triggering validation, for controlled components
  * ☑ Add `validate` and `clearErrors` options to `updateData()`, both defaulting to `true`
  * ☐ Add `validate` option to `setData()`
    * Always blow away errors, as `data` is replaced wholesale
  * Should we also add an option for this to reset form to an "initial" state, overwriting `initial` as well as `data` and flipping `isBound` back to false? Can then use `changedData()` and `hasChanged()` against the updated data.
  * ☐ More file input problems - can't change the value (in all browsers) due to security restrictions!
    * Keep a number somewhere which is used only in file input `key` attrs and increment it when an attempt is made to update a file input, to force React to recreate it?
      * `form.fields` is effectively part of Form instance state, as it's deep-cloned from `form.baseFields` - could add an own property to `FileField` for this.
      * After prototyping, may need to introduce (more) special case API: `Field.prototype.renderKwargs()`
* ☐ Rename `form.isBound` - it's always used as `!form.isBound`
  * The concept of being bound doesn't make much sense once you start updating `form.data` on a field-by-field basis.
  * `initialRender`/`initialDisplay`/`isInitial`? - it stops validation being triggered when displaying initial data, which may be empty or even invalid.
* ☐ Add docs about creating your own React Field component to do the rendering if you need to hook into the component lifecycle (e.g. using an existing jQuery datepicker with date fields)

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
* FileFields need an overhaul on the client side - there are a growing number of Widget.prototype flags which could _potentially_ be used by custom Widgets, but in the core library are only there for special handling of FileFields.
  * See https://github.com/insin/newforms/wiki/Client-side-FileField-Enhancements
  * Need to get a better picture of what typical file input usage is in React apps - I doubt many people will be using them in <forms>s submitted via POST, but that's the original use case this API was designed around.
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
  * Version solely for use with server-side string-based templates? Created an html branch which avoids direct references to React.DOM

**Bonus**
* Theoretically, it should be easy to persist form state should the user refresh or accidentally navigate away - put `form.data` in `localStorage` in the `onStateChange` callback, pass it as `initial` if present when creating initial component state, clear it after successfully using `form.cleanedData`.
  * Investigate and document - any helpers which could be provided?

Can we externalise the working state of a Form, or just inject it into one form to be used over and over again? Thus is potentially part of the solution for making FormSets play nice with React and with the client in general - what if we only ever create a single form instance and reuse it tweaking a variable indicating a virtual index within the set. We just then need to keep lists of cleanedData and errors which are actually held independently of the workhorse instance.