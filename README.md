# lynx-solidjs-starter

A Lynx + SolidJS starter template.

## Setup

Make sure you have Node.js >=18 installed.

```sh
npm install
```

## Development

```sh
npm run dev
```

## Build

```sh
npm run build
```

This produces a `dist/main.lynx.bundle` file.

## Running

Open the `.lynx.bundle` file using [LynxExplorer](https://lynxjs.org/guide/start/quick-start.html) to preview your app on device.

## Project structure

```
src/
  index.tsx     Entry point — renders the SolidJS app
  index.css     Styles
packages/
  solid/        Custom SolidJS renderer for Lynx (internal package)
rspack.config.js
```
