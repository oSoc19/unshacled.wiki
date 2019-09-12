# Welcome to the UnSHACLed wiki!

Here you can find more information concerning the project layout.

# Index
- [List of Components](https://github.com/oSoc19/unshacled/wiki/List-of-Components)
- [Concepts](https://github.com/oSoc19/unshacled/wiki/Concepts): internal model, translating, validating
- [Store](https://github.com/oSoc19/unshacled/wiki/Store)
- [Util](https://github.com/oSoc19/unshacled/wiki/Util)

# General
[Vue.js](https://vuejs.org/) is used to wire the application. It comes with libraries that allow state management and drawing on a canvas. The [VueX](https://vuex.vuejs.org/) state management library is used to maintain a model and keeps components loosely coupled. Data is kept in the store and can only be modified using [mutations](https://vuex.vuejs.org/guide/mutations.html) and [actions](https://vuex.vuejs.org/guide/actions.html). [Konva.js](https://konvajs.org/) is used to easily draw on the canvas via the [Vue Konva](https://github.com/konvajs/vue-konva) library.

# Project structure

This project uses the [VueX](https://vuex.vuejs.org/) state management library.

## `main`
Wires libraries and configuration.

## [Store](https://github.com/oSoc19/unshacled/wiki/Store)
Contains application logic such as the the state which maintains the internal model and methods to access or modify the model.
