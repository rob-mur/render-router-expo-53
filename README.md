# Bug with renderRouter with expo 53

## A Work(ing)around

From the base reproduction branch I've tried following the workaround [here](https://github.com/AndreasJJ/jest-expo-router-repro/tree/expo53)

1. Copy their jest-setup.ts
2. Copy their jest.config.js
3. Remove from package.json the jest preset as it conflicts
4. Added their babel.config.js
5. `npm install @react-native-async-storage/async-storage`


This does fix the typescript error - my lsp now has no issue with the app.test.tsx file.

However, the runtime error is still there, i.e. 

```
Cannot find module 'expect/build/matchers' from 'node_modules/expo-router/build/testing-library/expect.js'

    Require stack:
      node_modules/expo-router/build/testing-library/expect.js
      node_modules/expo-router/build/testing-library/index.js
      node_modules/expo-router/testing-library.js
      __tests__/app.test.tsx

    > 1 | import { renderRouter, screen } from "expo-router/testing-library";
        | ^
      2 | import { View } from "react-native";
      3 |
      4 | it("my-test", async () => {

      at Resolver._throwModNotFoundError (node_modules/jest-resolve/build/resolver.js:427:11)
      at Object.require (node_modules/expo-router/src/testing-library/expect.ts:1:1)
      at Object.require (node_modules/expo-router/src/testing-library/index.tsx:1:1)
      at Object.<anonymous> (node_modules/expo-router/testing-library.js:1:52)
      at Object.require (__tests__/app.test.tsx:1:1)
```

I tried `npm install "@testing-library/react-native"` to see if that would help but unfortunately not. I then tried taking the exact pacakge.json from their repro.

This DID make the tests pass - but why? I took a diff of my files before and after to investigate.

## Differences

The first one that speaks out to me is that they've managed to keep react 19.0.0, unlike what I had. So I'll take the approach of trying to downgrade my react back to 19.0.0 and then piecemeal taking bits from the working config to see what is required.

- Downgrade to react 19.0.0 => resolution error
- Pin async-storage 2.1.2 => resolution error
- React native pin 0.79.2 => resolution error 
- Downgrade @types/jest to major version 29 (using ^29.5.12) => resolution error
- Downgrade expo router to ~5.0.6 => resolution error
- Manually adding react-test-renderer into the config even if can't do an install => fixes the bug and tests pass!

## Conclusion

Whilst there is a Deprecation warning for react-test-renderer in the [docs](https://docs.expo.dev/develop/unit-testing/), renderRouter seems to not work with expo 53 _unless_ it is there.
