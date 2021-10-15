The simplest way to add the typing augmentation is to use a [triple-slash directive](https://www.typescriptlang.org/docs/handbook/triple-slash-directives.html).
For example you can create a global.d.ts in your src folder which contains the following:

```typescript
/* src/global.d.ts */
/// <reference path="../node_modules/@albanian-xrm/early-bound/index.d.ts" />
```