Welcome to the SketchModularJS wiki!

***

## ### Objective:
To provide a bare bone of JavaScript based tech stack.

***

## ### Genesis of this project, step-wise below:

### Environment configuration and installations
1. **package.json**
    1. project meta data
    2. Dev dependencies
    3. test-case script
2. **Gruntfile.js**
    1. Dependency: ConfigPaths, respective task's js
    2. Load tasks
    3. Register tasks
3. **Grunt Tasks**
    1. Configure task
    2. load  npm


### Code Flow
1. **src\index.html**
    1. meta info in head, and markup in body
    2. script to load "require.js" and on completion, call to "js\Main.js"
2. **src\js\Main.js**
    1. Dependency: Globals
    2. Calls to App.js
3. **src\js\Globals.js**
    1. Dependency: ConfigRequire, handlebars (lib), jquery (lib)
    2. Creates a global object (GlobalsObj) for the app level usage
4. **src\config\ConfigRequire.js**
    1. Dependency: ConfigPaths
    2. configuration of requireJS
5. **src\config\ConfigPaths.js**
    1. setting paths for app & requireJS
6. **src\config\App.js**
    1. Dependency: Callbacks, Modules...



### Test-case flow
1. **todo**
    1. todo




