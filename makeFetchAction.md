this document is a work-in-progress

# makeFetchAction()

This function will generate `actionCreator`s and `selector`s for you. Note that no reducer is created in the progress.

## Signature

```js

makeFetchAction = (
  apiName: string,
  endpointFactory: (args: any) => APICallingActionDescription,
) => FetchActionOutput

```

### Params

 name | type | required | description
------|------|----------|-------------
apiName | string | yes  | act as an identifier for each API. It is the key in your redux store under `api_calls`
endpointFactory | Function | yes | A function that returns this API [description](#api-calling-action-description), think of it as a request template that is called on every outgoing request for this particular API.

### API Calling Action Description

A plain object that describes your request. It includes (but not limits to) the following keys:

 key | type | required | description
-----|------|----------|---------------------
endpoint | string | yes | your api endpoint address. It can be absolute or relative to your current location. To handle querystring, your might want to use npm package [`query-string`](https://npm.im/query-string) or modern browser API [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams).
method | string | yes | HTTP verb, either `"GET"`, `"POST"`, `"PUT"`, `"DELETE"`, `"PATCH"`, `"OPTIONS"`, `"HEAD"`
credentials | string | no | define how cookie data is attached in the request. Either: `"same-origin"`, `"omit"`, or `"include"`
headers | object | no | Any headers you want to add to your request
body | string | no | Note that a request using the GET or HEAD method cannot have a body
mode | string | no | The mode you want to use for the request. Either `"cors"`, `"no-cors"`, or `"same-origin"`

For detailed specifications of API Calling Action Description, please visit [window.fetch document page](https://developer.mozilla.org/en-US/docs/Web/API/GlobalFetch/fetch#Parameters)

#### Dynamic description
Every value in the description can be a function. When a value is a function, it must be a "selector" (ie, a function that takes redux state) and must return the actual value. This process is done in `middleware`

### Return object
The output of `makeFetchAction()` is an object that includes the following keys, where each of the values is a function

key | type | description
----|------|-------------
`dataSelector` | selector | a function that takes `state` and returns the latest fetch result or null if no success call is made.
`errorSelector` | selector | a function that takes `state` and returns the latest fetch error or null if no failed call is made.
`isFetchingSelector` | selector | a function that takes `state` and returns true if there's an outgoing request for this api.
`actionCreator` | action creator | when invoked, this function will compute an `APICallingActionDescription` and return a `FluxStandardAction` or a "thunk-like" `Action` ([see above](#dynamic-description)). When bound, this will eventually trigger a `fetch` call to server using `middleware`.
`updater` | action creator | (*experimental*) when invoked with a plain object, this will return an `action` that attempt to replace the latest fetch result with that object. Useful for optimistic update.



## Example:
```js
// this will create data selector and action creator for your components to use
const { dataSelector, actionCreator } = makeFetchAction(
  'MY_TODO_LIST',
  ({ page, limit }) => ({
    endpoint: `/api/v1/todos?page=${page}&limit=${limit}`,
  })
);
```
