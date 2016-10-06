this document is a work-in-progress

# makeFetchAction()

This function will generate `actionCreator`s and `selector`s for you.

## Signature

```js

makeFetchAction = (
  apiName: string,
  endpointFactory: (args: any) => ReduxStandardAPICallingAction,
  selectors: ?SelectorDescriptor,
) => FetchActionOutput

```


