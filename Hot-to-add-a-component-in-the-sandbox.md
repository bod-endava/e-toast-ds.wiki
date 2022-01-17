## Test Quickly Tour CSS component

It is mandatory have the style components in the `packages/css` project to reflect the changes in the sandbox

1- Add the simple component with your styles created in the `packages/sandbox/src/App.js` file:

```js
const YourComponent = ({ content }) => {
  return <div className="eds-avatar">
    {content}
  </div>
}
```

2- Consume you component in `packages/sandbox/src/App.js` file as show below:

```js
 <section>
    <h1>YourComponent</h1>
    <YoutComponent content="Aa"/>
 </section>
```

Check the last part next [PR#53](https://github.com/bod-endava/e-toast-ds/pull/53) as reference