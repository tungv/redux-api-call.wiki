this document is a work-in-progress

# makeFetchAction()

This function will generate `actionCreator`s and `selector`s for you. Note that no reducer is created in the progress.

## Signature

```js

makeFetchAction = (
  apiName: string,
  endpointFactory: (args: any) => ReduxStandardAPICallingAction,
) => FetchActionOutput

// example
makeFetchAction(
  'MY_TODO_LIST',
  ({ page, limit }) => ({
    endpoint: `/api/v1/todos?page=${page}&limit=${limit}`,
  })
);
```




