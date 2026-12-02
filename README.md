<h1 align="center">@hypernym/tsconfig</h1>

<p align="center">Hypernym's internal config for TypeScript.</p>

<p align="center">
  <a href="https://github.com/hypernym-studio/tsconfig">Repository</a>
  <span>|</span>
  <a href="https://www.npmjs.com/package/@hypernym/tsconfig">Package</a>
  <span>|</span>
  <a href="https://github.com/hypernym-studio/tsconfig/releases">Releases</a>
  <span>|</span>
  <a href="https://github.com/hypernym-studio/tsconfig/discussions">Discussions</a>
</p>

<br>

<pre align="center">pnpm add -D @hypernym/tsconfig</pre>

<br>

## Usage

```ts
// tsconfig.json

{
  "extends": "@hypernym/tsconfig"
}
```

## Custom Setup

```ts
// tsconfig.json

{
  "extends": "@hypernym/tsconfig",
  "compilerOptions": {
    "types": ["node"],
    "paths": {
      "@": ["./src"],
      "@/*": ["./src/*"]
    }
  }
}
```

## License

Developed in 🇭🇷 Croatia.

Copyright © Ivo Dolenc.

Licensed under the [MIT](LICENSE.txt) License.
