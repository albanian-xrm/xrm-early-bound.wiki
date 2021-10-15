First you install the package using one of the following commands:
```
yarn add -D @albanian-xrm/early-bound@8
```

```
yarn add -D @albanian-xrm/early-bound@9
```

```
npm install --save-dev @albanian-xrm/early-bound@8
```

```
npm install --save-dev @albanian-xrm/early-bound@9
```


The simplest way to add the typing augmentation is to use a [triple-slash directive](https://www.typescriptlang.org/docs/handbook/triple-slash-directives.html).
For example you can create a global.d.ts in your src folder which contains the following:

```typescript
/* src/global.d.ts */
/// <reference path="../node_modules/@albanian-xrm/early-bound/index.d.ts" />
```