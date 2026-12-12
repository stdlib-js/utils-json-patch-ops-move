<!--

@license Apache-2.0

Copyright (c) 2026 The Stdlib Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

-->


<details>
  <summary>
    About stdlib...
  </summary>
  <p>We believe in a future in which the web is a preferred environment for numerical computation. To help realize this future, we've built stdlib. stdlib is a standard library, with an emphasis on numerical and scientific computation, written in JavaScript (and C) for execution in browsers and in Node.js.</p>
  <p>The library is fully decomposable, being architected in such a way that you can swap out and mix and match APIs and functionality to cater to your exact preferences and use cases.</p>
  <p>When you use stdlib, you can be absolutely certain that you are using the most thorough, rigorous, well-written, studied, documented, tested, measured, and high-quality code out there.</p>
  <p>To join us in bringing numerical computing to the web, get started by checking us out on <a href="https://github.com/stdlib-js/stdlib">GitHub</a>, and please consider <a href="https://opencollective.com/stdlib">financially supporting stdlib</a>. We greatly appreciate your continued support!</p>
</details>

# move

[![NPM version][npm-image]][npm-url] [![Build Status][test-image]][test-url] [![Coverage Status][coverage-image]][coverage-url] <!-- [![dependencies][dependencies-image]][dependencies-url] -->

> Apply a [JSON Patch][json-patch] ([RFC 6902][rfc-6902]) `move` operation to a document immutably.

<!-- Section to include introductory text. Make sure to keep an empty line after the intro `section` element and another before the `/section` close. -->

<section class="intro">

The `move` operation removes the value at a location specified by a `from` [JSON Pointer][json-pointer] ([RFC 6901][rfc-6901]) and adds it to a target location specified by a `path` JSON Pointer. The operation is functionally identical to a `remove` operation on the `from` location, followed immediately by an `add` operation at the target location with the value that was just removed.

-   The `from` location must exist.
-   The `from` location must not be a proper prefix of the `path` location (i.e., a value cannot be moved into one of its children).
-   As the `add` operation is applied after the `remove` operation, array indices in `path` refer to the array **after** the value has been removed.

</section>

<!-- /.intro -->

<!-- Package usage documentation. -->

<section class="installation">

## Installation

```bash
npm install @stdlib/utils-json-patch-ops-move
```

Alternatively,

-   To load the package in a website via a `script` tag without installation and bundlers, use the [ES Module][es-module] available on the [`esm`][esm-url] branch (see [README][esm-readme]).
-   If you are using Deno, visit the [`deno`][deno-url] branch (see [README][deno-readme] for usage intructions).
-   For use in Observable, or in browser/node environments, use the [Universal Module Definition (UMD)][umd] build available on the [`umd`][umd-url] branch (see [README][umd-readme]).

The [branches.md][branches-url] file summarizes the available branches and displays a diagram illustrating their relationships.

To view installation and usage instructions specific to each branch build, be sure to explicitly navigate to the respective README files on each branch, as linked to above.

</section>

<section class="usage">

## Usage

```javascript
var move = require( '@stdlib/utils-json-patch-ops-move' );
```

#### move( document, from, path )

Applies a [JSON Patch][json-patch] `move` operation to a document immutably.

```javascript
var doc = {
    'foo': 'bar',
    'baz': 'qux'
};
var out = move( doc, '/baz', '/boo' );
// returns { 'foo': 'bar', 'boo': 'qux' }

var bool = ( doc === out );
// returns false
```

The function accepts the following arguments:

-   **document**: source JSON document (an object or an array).
-   **from**: [JSON Pointer][json-pointer] string referencing the location of the value to move.
-   **path**: [JSON Pointer][json-pointer] string referencing the target location.

When moving an array element within the same array, the target index refers to the array after the element has been removed.

```javascript
var doc = {
    'foo': [ 'all', 'grass', 'cows', 'eat' ]
};
var out = move( doc, '/foo/1', '/foo/3' );
// returns { 'foo': [ 'all', 'cows', 'eat', 'grass' ] }
```

</section>

<!-- /.usage -->

<!-- Package usage notes. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->

<section class="notes">

## Notes

-   The function does **not** mutate the input document. Only objects and arrays along the `from` and `path` locations are shallow-cloned. All other subtrees retain their original references (structural sharing).
-   When `from` and `path` are equal, the function returns the input document.
-   The parent of the target location must exist after the value has been removed. Otherwise, the function throws an error. When the target location specifies an array index, the index must not be greater than the number of elements in the array. Otherwise, the function throws a `RangeError`.
-   `__proto__`, `constructor`, and `prototype` reference tokens are rejected in order to prevent prototype pollution.

</section>

<!-- /.notes -->

<!-- Package usage examples. -->

<section class="examples">

## Examples

<!-- eslint no-undef: "error" -->

```javascript
var move = require( '@stdlib/utils-json-patch-ops-move' );

var doc = {
    'foo': 'bar',
    'arr': [ 1, 2, 3 ],
    'obj': {}
};

var out = move( doc, '/foo', '/obj/foo' );
// returns { 'arr': [ 1, 2, 3 ], 'obj': { 'foo': 'bar' } }

out = move( doc, '/arr/0', '/arr/-' );
// returns { 'foo': 'bar', 'arr': [ 2, 3, 1 ], 'obj': {} }

out = move( doc, '/arr/2', '/arr/0' );
// returns { 'foo': 'bar', 'arr': [ 3, 1, 2 ], 'obj': {} }

out = move( doc, '/obj', '/a~1b' );
// returns { 'foo': 'bar', 'arr': [ 1, 2, 3 ], 'a/b': {} }

out = move( doc, '/arr', '' );
// returns [ 1, 2, 3 ]
```

</section>

<!-- /.examples -->

<!-- Section to include cited references. If references are included, add a horizontal rule *before* the section. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->

<section class="references">

## References

-   [RFC 6902 - JavaScript Object Notation (JSON) Patch][rfc-6902]
-   [RFC 6901 - JavaScript Object Notation (JSON) Pointer][rfc-6901]

</section>

<!-- /.references -->

<!-- Section for related `stdlib` packages. Do not manually edit this section, as it is automatically populated. -->

<section class="related">

</section>

<!-- /.related -->

<!-- Section for all links. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->


<section class="main-repo" >

* * *

## Notice

This package is part of [stdlib][stdlib], a standard library for JavaScript and Node.js, with an emphasis on numerical and scientific computing. The library provides a collection of robust, high performance libraries for mathematics, statistics, streams, utilities, and more.

For more information on the project, filing bug reports and feature requests, and guidance on how to develop [stdlib][stdlib], see the main project [repository][stdlib].

#### Community

[![Chat][chat-image]][chat-url]

---

## License

See [LICENSE][stdlib-license].


## Copyright

Copyright &copy; 2016-2026. The Stdlib [Authors][stdlib-authors].

</section>

<!-- /.stdlib -->

<!-- Section for all links. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->

<section class="links">

[npm-image]: http://img.shields.io/npm/v/@stdlib/utils-json-patch-ops-move.svg
[npm-url]: https://npmjs.org/package/@stdlib/utils-json-patch-ops-move

[test-image]: https://github.com/stdlib-js/utils-json-patch-ops-move/actions/workflows/test.yml/badge.svg?branch=main
[test-url]: https://github.com/stdlib-js/utils-json-patch-ops-move/actions/workflows/test.yml?query=branch:main

[coverage-image]: https://img.shields.io/codecov/c/github/stdlib-js/utils-json-patch-ops-move/main.svg
[coverage-url]: https://codecov.io/github/stdlib-js/utils-json-patch-ops-move?branch=main

<!--

[dependencies-image]: https://img.shields.io/david/stdlib-js/utils-json-patch-ops-move.svg
[dependencies-url]: https://david-dm.org/stdlib-js/utils-json-patch-ops-move/main

-->

[chat-image]: https://img.shields.io/badge/zulip-join_chat-brightgreen.svg
[chat-url]: https://stdlib.zulipchat.com

[stdlib]: https://github.com/stdlib-js/stdlib

[stdlib-authors]: https://github.com/stdlib-js/stdlib/graphs/contributors

[umd]: https://github.com/umdjs/umd
[es-module]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules

[deno-url]: https://github.com/stdlib-js/utils-json-patch-ops-move/tree/deno
[deno-readme]: https://github.com/stdlib-js/utils-json-patch-ops-move/blob/deno/README.md
[umd-url]: https://github.com/stdlib-js/utils-json-patch-ops-move/tree/umd
[umd-readme]: https://github.com/stdlib-js/utils-json-patch-ops-move/blob/umd/README.md
[esm-url]: https://github.com/stdlib-js/utils-json-patch-ops-move/tree/esm
[esm-readme]: https://github.com/stdlib-js/utils-json-patch-ops-move/blob/esm/README.md
[branches-url]: https://github.com/stdlib-js/utils-json-patch-ops-move/blob/main/branches.md

[stdlib-license]: https://raw.githubusercontent.com/stdlib-js/utils-json-patch-ops-move/main/LICENSE

[json-patch]: https://datatracker.ietf.org/doc/html/rfc6902

[json-pointer]: https://datatracker.ietf.org/doc/html/rfc6901

[rfc-6902]: https://datatracker.ietf.org/doc/html/rfc6902

[rfc-6901]: https://datatracker.ietf.org/doc/html/rfc6901

</section>

<!-- /.links -->
