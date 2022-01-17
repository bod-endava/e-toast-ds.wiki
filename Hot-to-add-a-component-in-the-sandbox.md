## Instructions

It is mandatory have the style components in the `packages/css` project to reflect the changes in the sandbox

1- Add the simple component with your styles created in the `packages/sandbox/src/App.js` file:

```js
const AvatarDemo = ({ content }) => {
  return <div className="eds-avatar">
    {content}
  </div>
}
```

2- Consume you component in `packages/react-sandbox/src/App.js` file as show below:

```js
 <section>
    <h1>Avatar</h1>
    <AvatarDemo content="Aa"/>
 </section>
```