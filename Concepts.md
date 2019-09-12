# Contents
1. [General](#General)
2. [Internal Model](#Internal-Model)

# General
[Vue.js](https://vuejs.org/) is used to wire the application. It comes with libraries that allow state management and drawing on a canvas. The [VueX](https://vuex.vuejs.org/) state management library is used to maintain a model and keeps components loosely coupled. Data is kept in the store and can only be modified using [mutations](https://vuex.vuejs.org/guide/mutations.html) and [actions](https://vuex.vuejs.org/guide/actions.html). [Konva.js](https://konvajs.org/) is used to easily draw on the canvas via the [Vue Konva](https://github.com/konvajs/vue-konva) library.

# Internal Model
The internal model used is based on SHACL in JSON-LD format. An example:
```json
[
  {
    "@id": "AddressShape",
    "https://2019.summerofcode.be/unshacled#path": [
      {
        "@id": "http://example.org/ns#address"
      }
    ],
    "https://2019.summerofcode.be/unshacled#class": [
      {
        "@id": "http://example.org/ns#PostalAddress"
      }
    ]
  },
  {
    "@id": "http://example.org/ns#ClassExampleShape",
    "@type": ["https://2019.summerofcode.be/unshacled#NodeShape"],
    "https://2019.summerofcode.be/unshacled#property": [
      {
        "@id": "AddressShape"
      }
    ],
    "https://2019.summerofcode.be/unshacled#targetNode": [
      {
        "@id": "http://example.org/ns#Bob"
      }
    ]
  }
]
```

### Translation
Existing shape files need to be translated to the internal model before use. This translation consists of two steps:
1. [Parse](#Parsing-and-serialization) to JSON-LD: the internal model structure is based on SHACL in JSON-LD format.
2. [Translate](#Convert-terminology) SHACL specific terminology to interal terminology.

#### Parsing and serialization
Classes responsible for parsing or serialization are in `src/parsing`. Parsing can be done from various formats such as Turtle or N3 to a JSON-LD object via the `parserManager` which is responsible for assigning a compatible parser. The same holds for the `serializerManager` which allows to serialize from JSON-LD to other formats.

#### Convert terminology
Replacing specific terminology with our own is the responsibility of the `translatorManager` in `src/translation` e.g. `http://www.w3.org/ns/shacl#and` becomes `https://2019.summerofcode.be/unshacled#and`.


Translate between internal uris and SHACL uris. `TranslatorManager` is responsible for choosing the correct translator e.g. `ShaclTranslator` translates from and to SHACL.

## Project structure

### `main`
Wires libraries and configuration.

### `store`
Contains application logic such as the the state which maintains the internal model and methods to access or modify the model.

#### State
Globally shared data accessible by components in the application. This data can be modified through mutations and accessed via getters (see below).

#### Mutations
Mutations are responsible for changing the global state. They should only be called by actions and not used directly in components.

#### Actions
Methods that expose changes to the global state. Components that wish to change the state should rely on actions which in turn call mutations.

#### Getters
Expose objects in the state.

### Translation
Responsible for translating URIs from SHACL or ShEx to URIs used in the model. Translation from and to SHACL uses the `shaclTranslator` which in turn relies on the `shaclDictionary`. The `translatorManager` is responsible for assigning a translation job to the correct translator.
Note: makes use of [traverse](#Traverse) helper function

### Validation
Validates RDF data using the shapes in the editor. SHACL data is validated by the `shaclValidator` which produces a SHACL report. The `validatorManager` assigns the correct validator to a job. Currently no unified reporting is supported (ShEx and SHACL produce different types of report). Adding such support should be done in the `validatorManager` by introducing a translation step from SHACL/ShEx report to a unified report.

### Util
Contains helper functions used throughout the project.

#### Dictionaries
<dl>
  <dt><strong>extensionToFormat</strong></dt>
  <dd>Returns the corresponding media type for a file extension e.g. "ttl" to "text/turtle".</dd>
  <dt><strong>languages</strong></dt>
  <dd>Contains shape constraint languages such as SHACL and ShEx. Used to ensure no string mismatches happen.</dd>
  <dt><strong>terminology</strong></dt>
  <dd>Contains all existing terms. Classes and predicates such as NodeShape, properties, ...</dd>
</dl>

#### Konva configuration
Contains all the configuration objects.
These are used to determine the colors, position, stroke... in konva figures.
#### Traverse
<dl>
  <dt><strong>traverse(o, func, ...args)</strong></dt>
  <dd>Helper function to traverse over an object and apply a function. Can be used to rename properties of an object or change values of certain properties.</dd>
</dl>

#### Vocabulary
Contains functions to determine possible options when adding new shapes or constraints.
<dl>
  <dt><strong>Vocabulary#isClass(uri)</strong></dt>
  <dd>Returns whether uri is a class.</dd>
  <dt><strong>Vocabulary#isPredicate(uri)</strong></dt>
  <dd>Returns whether uri is a predicate.</dd>
  <dt><strong>Vocabulary#isInDictionary(id)</strong></dt>
  <dd>Returns whether id is a known term. Used to distinguish between model uris and external uris.</dd>
  <dt><strong>Vocabulary#listType(predicate, state)</strong></dt>
  <dd>Returns an array with possible values for @List of predicate</dd>
  <dt><strong>Vocabulary#possiblePredicates(subject)</strong></dt>
  <dd>Returns an array with possible predicates for a given subject.</dd>
  <dt><strong>Vocabulary#possibleObjects(predicate)</strong></dt>
  <dd>Returns an array with possible objects for a given predicate.</dd>
</dl>
