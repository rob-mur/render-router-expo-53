# Bug with renderRouter with expo 53

## The bug in expo 53

### Context

I ran into this bug when trying to add a renderRouter test to my app.

I am using node 24.1.0 and how I've setup this repo is below, following the expo docs.

Subsequent sections go into trying workarounds

### Setup of unit testing

1. `npx create-expo-app@latest`
2. `npx expo install jest-expo jest @types/jest --dev`
3. Add `jest --watchAll` to package.json
4. Add jest-expo as a preset in package.json
5. `npx expo install @testing-library/react-native --dev`

Step 5. here leads to a crash on dependency resolution

```
npm install --save-dev @testing-library/react-native
npm error code ERESOLVE
npm error ERESOLVE unable to resolve dependency tree
npm error
npm error While resolving: my-app@1.0.0
npm error Found: react@19.0.0
npm error node_modules/react
npm error   react@"19.0.0" from the root project
npm error   peer react@">=18.2.0" from @testing-library/react-native@13.2.2
npm error   node_modules/@testing-library/react-native
npm error     dev @testing-library/react-native@"*" from the root project
npm error   1 more (react-native)
npm error
npm error Could not resolve dependency:
npm error peer react@"^19.1.1" from react-test-renderer@19.1.1
npm error node_modules/react-test-renderer
npm error   peer react-test-renderer@">=18.2.0" from @testing-library/react-native@13.2.2
npm error   node_modules/@testing-library/react-native
npm error     dev @testing-library/react-native@"*" from the root project
npm error
npm error Fix the upstream dependency conflict, or retry
npm error this command with --force or --legacy-peer-deps
npm error to accept an incorrect (and potentially broken) dependency resolution.
npm error
npm error
npm error For a full report see:
npm error /home/rob/.npm/_logs/2025-08-09T08_27_39_584Z-eresolve-report.txt
npm error A complete log of this run can be found in: /home/rob/.npm/_logs/2025-08-09T08_27_39_584Z-debug-0.log
Error: npm install --save-dev @testing-library/react-native exited with non-zero code: 1
```

To me the indication is that react should be version 19.1.1
Doing so solves the crash and allows me to continue, so:

6. Replace react version 19.0.0 with 19.1.1 in package.json
7. Copy in the example index.tsx from https://docs.expo.dev/develop/unit-testing/
8. Create a __tests__ directory with the example HomeScreen-test.tsx
9. Run `npm run test` to check it's working

Got another crash

```
 Incorrect version of "react-test-renderer" detected. Expected "19.1.1", but found "19.0.0".

    Fix it by running:
    npm install -D react-test-renderer@19.1.1

    > 1 | import { render } from "@testing-library/react-native";
        | ^
      2 |
      3 | import HomeScreen, { CustomText } from "@/app/index";
      4 |

      at Object.ensurePeerDeps (node_modules/@testing-library/react-native/src/helpers/ensure-peer-deps.ts:36:3)
      at Object.require (node_modules/@testing-library/react-native/src/index.ts:1:1)
      at Object.require (__tests__/HomeScreen-test.tsx:1:1)
```

Running `rm -rf node_modules && rm package-lock.json && npm install` fixed this.


### Setup of render router testing

1. `npm install @testing-library/jest-native`
2. Create an app.test.tsx using the example on https://docs.expo.dev/router/reference/testing/
3. `import { View } from "react-native";` as this was missing from the docs

After this we can see the bug, in particular that expect(screen) does not have property toHavePathname.

In particular:
   │ └╴󰅚  Property 'toHavePathname' does not exist on type 'JestMatchers<Screen>'. typescript (2339) [18, 18]


On top of this type error, I get a runtime error when running `npm run test` as follows:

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


