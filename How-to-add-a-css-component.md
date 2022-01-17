## Creating Your CSS Component

Note: the word `yourcomponent` is a placeholder. Please override it with the name of your respective component:
***

1- Create the folder `packages/css/src/atoms/yourcomponent`.

2- Create the file `packages/css/src/atoms/yourcomponent/_index.scss` and add your respective styles.

3- Includes the component path in the next file `packages/css/src/etoast.scss`:

```javascript
@use "utility" as utils;
@use "./globals/colors" as colors;
@use "./atoms/avatar/index" as avatar;
@use "./atoms/buttons/index" as button;
@use "./atoms/checkbox/index" as checkbox;
@use "./atoms/radio/index" as radio;
@use "./atoms/yourcomponent/index" as yourcomponent;
```

4- Add your component in the `packages/css/src/theme.config` file:

```
# Theme Config
# Use this file to change component themes

avatar     : default
button     : default
checkbox   : default
yourcomponent: default
```

5- Add the styles of your component in the default theme adding changes in the `packages/css/src/themes/default/yourcomponent/index.scss` file.

6- Compile you change running the command `npm run build:css` in a terminal located in the `e-toast-ds` path

Check this [PR#53](https://github.com/bod-endava/e-toast-ds/pull/53) as reference
