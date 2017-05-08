**Note**: These are old steps from before the plugin generator was updated to include the plugins needed for Steal to work, so you can skip the part about missing DoneJS dependencies.

Before you start, make sure you have the latest DoneJS:

```
npm install -g donejs@alpha
```

## First step:

Create an empty directory:

```
mkdir donejs-plugin-example && cd donejs-plugin-example
```

## Second step:

Generate a DoneJS plugin:

```
donejs add plugin donejs-plugin-testing && cd donejs-plugin-testing
```

## Third step:

Install some random third-party npm dependency that you want to use:

```
npm install --save codemirror
```

## Fourth step:

Add missing DoneJS dependencies:

```
npm i --save canjs/can-component#master canjs/can-define#master
```

Add missing DoneJS devDependencies:

```
npm i --save-dev stealjs/steal-less#master canjs/steal-stache#master
```

Add in `package.json`:

```json
  "steal": {
    ...
    "plugins": [
      "steal-less",
      "steal-stache"
    ]
  },
```

## Fifth step:

Generate component with same name as plugin:

```
donejs add component donejs-plugin-testing
```

Answer `Y` to all questions about overwriting.

## Sixth step:

Edit `src/donejs-plugin-testing.stache`:

```html
<textarea>var thing = 'thing';</textarea>
```

Edit `src/donejs-plugin-testing.less`:

```less
donejs-plugin-testing {
	display: block;
}

.CodeMirror { height: auto; border: 1px solid #ddd; }
```

Edit `src/donejs-plugin-testing.js`:

```
import Component from 'can-component';
import DefineMap from 'can-define/map/';
import './donejs-plugin-testing.less';
import view from './donejs-plugin-testing.stache';

import 'codemirror/lib/codemirror.css';
import CodeMirror from 'codemirror';
import 'codemirror/mode/javascript/javascript';
import 'codemirror/addon/edit/matchbrackets';

export const ViewModel = DefineMap.extend({
  editor: 'any'
});

export default Component.extend({
  tag: 'donejs-plugin-testing',
  ViewModel,
  view,
	events: {
		inserted(el, ev) {
			this.editor = CodeMirror.fromTextArea(el.childNodes[0], {
				lineNumbers: true,
				mode: "javascript",
				matchBrackets: true
			});
		}
	}
});
```

## Eighth step:

Add in `package.json`:

```
  "steal": {
    ...
		"meta": {
			"codemirror": {
				"format": "global",
				"exports": "CodeMirror"
			}
		}
  },
```

This is necessary because CodeMirror exports a global. [More information](https://stealjs.com/docs/config.meta.html).

## Finally

Run:

```
donejs develop
```

Now, visit <http://localhost:8080/src/donejs-plugin-testing.html>.