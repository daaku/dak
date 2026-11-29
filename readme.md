# <img src="./www/assets/logo.svg" width="24" height="24" alt="Logo"> Dak

Dak is a Lisp like language that transpiles to JavaScript.

<!--exits-->

## Play

If you want to jump in and see what it looks like, explore the
[Dak Tour](https://www.daklang.com/tour/).

## Zen

1. Full access to JavaScript. Be one with the host.
2. No runtime. Participate in the ecosystem.
3. Perfect is the enemy of good. Versions are infinite.
4. Be useful today. Survive to thrive.
5. Be fast. Stay fast.

JavaScript is ubiquitous. It's ecosystem is diverse and populated. Dak attempts
to provide a path to leverage and participate in this ecosystem, as a modern
lisp like language. It is not a Lisp. It's still JavaScript, but wearing a Lisp
outfit. It's not Common Lisp or Scheme, but a bit more like Clojure or Fennel.
It doesn't hide it's true nature, and aims to provide access to every feature
JavaScript has.

[Macros](https://www.daklang.com/tour/macros/) and the programmable aspects of
Dak are what I consider to be it's selling points. It's much easier to achieve
this in a Lisp like language. These are still very much a work-in-progress.
Expect heavy iteration here.

Syntax in JavaScript is quite diverse. Much of it is already supported. What is
missing is probably easy to provide.

## Node

Dak runs on [Node](https://nodejs.org/) 24.2 or newer. Preload
[`bootstrap.mjs`](./src/bootstrap.mjs) to load `.dak` files directly, with
source maps for stack traces and test coverage:

```sh
node --import=./src/bootstrap.mjs --enable-source-maps main.dak
node --import=./src/bootstrap.mjs --enable-source-maps --test \
  --experimental-test-coverage ./test/*.dak
```

For browsers, use the [esbuild](https://esbuild.github.io/) plugin exported
by [`transpiler.dak`](./src/transpiler.dak), as the
[website](./src/website.dak) does.

## Development

```sh
npm ci
npm test            # run tests
npm run coverage    # run tests with coverage for .dak sources
npm run bootstrap   # regenerate src/bootstrap.mjs from src/transpiler.dak
npm run website     # build the website into dist/
```

`src/bootstrap.mjs` is generated: edit `src/transpiler.dak` and run
`npm run bootstrap` (twice, when the change affects code generation).
