Use the `shim` option as follows:

```js
require.config({
    paths: {
        'sigma': 'path/to/sigma.require'
    },
    shim: {
        'sigma': {
            exports: 'sigma'
        }
    }
});
```

source: <https://github.com/jacomyal/sigma.js/issues/396>