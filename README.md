# object-cursor-stream

de-duped keypath stream

[![Build Status](http://img.shields.io/travis/urbanairship/object-cursor-stream/master.svg?style=flat)](https://travis-ci.org/urbanairship/object-cursor-stream)
[![npm install](http://img.shields.io/npm/dm/object-cursor-stream.svg?style=flat)](https://www.npmjs.org/package/object-cursor-stream)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Furbanairship%2Fobject-cursor-stream.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Furbanairship%2Fobject-cursor-stream?ref=badge_shield)

## Example

```javascript
var cursorStream = require('object-cursor-stream')

var cursor = cursorStream('pokemon.name')

cursor.write({pokemon: {type: 'chansey', name: 'Dr. Chansey'}}) // 'Dr. Chansey'
cursor.write({pokemon: {type: 'pikachu', name: 'Dr. Chansey'}}) // *nothing emitted*
cursor.write({pokemon: {type: 'pikachu', name: 'Prof. Oak'}}) // 'Prof. Oak'
cursor.write({pokemon: {type: 'pikachu'}}) // undefined

var cursor2 = cursorStream('pokemon.name', 'Spike')

cursor2.write({pokemon: {type: 'chansey', name: 'Dr. Chansey'}}) // 'Dr. Chansey'
cursor2.write({pokemon: {type: 'pikachu', name: 'Dr. Chansey'}}) // *nothing emitted*
cursor2.write({pokemon: {type: 'pikachu', name: 'Prof. Oak'}}) // 'Prof. Oak'
cursor2.write({pokemon: {type: 'pikachu'}}) // 'Spike'
```

## API

`cursorStream(keypath[, fallback]) -> DuplexStream`

* `keypath` is a string representing a path to the data you want from the
  written data.
* `fallback` is an optional argument that will be emitted if the data at
  `keypath` is `undefined`.

## License

This project is licensed under the Apache License, Version 2.0. See
[LICENSE][license] for the full license.

[license]: ./LICENSE


[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Furbanairship%2Fobject-cursor-stream.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Furbanairship%2Fobject-cursor-stream?ref=badge_large)