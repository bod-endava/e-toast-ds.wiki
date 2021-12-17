The front-end challenge is about the development of a design system for Endava (a.k.a e-toast). A design system is the single source of truth which groups all the elements that will allow the teams to design, realize and develop a product. The main goal of this challenge is recognize the importance of the benefits that offer a design system while your get familiar with the different dynamics that you will face in any software project.

## Resources
- [e-toast dev-week 2021 overview](https://endava-my.sharepoint.com/personal/edith_chaparro_endava_com/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fedith%5Fchaparro%5Fendava%5Fcom%2FDocuments%2FRecordings%2FDevWeek%20Recordings%2FDevweek%20%2D%20E%2DTOAST%5F%20A%20design%20system%20for%20Endava%2D20211123%5F105948%2DMeeting%20Recording%2Emp4&parent=%2Fpersonal%2Fedith%5Fchaparro%5Fendava%5Fcom%2FDocuments%2FRecordings%2FDevWeek%20Recordings&ct=1639759368545&or=Teams%2DHL)
- [e-toast components state excel](https://endava-my.sharepoint.com/:x:/p/sergio_benitez/EVH929tszLpJrs0KVDp8kVUBE0W89v_ewnXTKA371iw1Lg?e=akRLRm)
- [Figma designs](https://www.figma.com/file/pE9M8v1JeYF2j7LGHRAaea/Library-Endava?node-id=0%3A1)

## First task: Environment setup
When you enter as developer in a project you have two types of projects: start a project from scratch, or, start to work on a legacy project. Most of the time you will be face the second case. For legacy project you always will have to setup the project in your local environment, and we want to execute this step in the challenge.

So the first step of this challenge will download the next projects:

* [e-toast-ds](https://github.com/bod-endava/e-toast-ds)
* [e-toast-react](https://github.com/bod-endava/e-toast-react)

And read the follow the instructions of the README.md files.

### Goals
* Get the `sandbox` running in your local environment
* Get the `css-doc-page` running (a.k.a tostaditas) in your local environment
* Get the `e-toast-react` running in your local environment

## Second task: Develop your CSS and test them in the sandbox
The core in the architecture of `e-toast` is `css`. So given a design you will start to implement the styles to create an atom for the design system. Please, review the folder structure of the [css project](https://github.com/bod-endava/e-toast-ds/tree/develop/packages/css) and add your atom to the project. Currently the project have some atoms already created, you can use them as reference. For check your result, please add a component in the sandbox project. This component should consume the styles that you created previously.

### Goal
* Get your own component available in the `sandbox` project.

## Third task: Document your CSS
We have all been there, searching for a new pattern, UI element, or method. You remember seeing it before somewhere but can't quite remember where, or you've got a great idea that you can't quite realize, or you want to try out a new library. When the documentation doesn't live up to the software it's based on, it drags the whole product down. So, you will documented your atom following the guides specified in the [css-doc-page project](https://github.com/bod-endava/e-toast-ds/tree/develop/packages/css-doc-page). Our big recommendation is left a preview of the component in the doc.

### Goals
* Get the documentation of your own component in the `css-doc-page` project.

## Fourth task: Develop your React/Vue/Angular component
There are three library/frameworks for building web applications that every frontend developer has heard about: React, Vue.js, and Angular. React is a UI library, Angular is a fully-fledged front-end framework, while Vue.js is a progressive framework.

They can be used almost interchangeably to build front-end applications, but they’re not 100 percent the same, so it makes sense to compare them and understand their differences. Each framework is component-based and allows the rapid creation of UI features.

For this challenge we encourage you to create a web component using the technology you are least comfortable with. For each project we are using storybook to document the web component. So go ahead and make your choice.

### Goal
* Get your own component available in the `e-toast-react` or `e-toast-vue` or `e-toast-angular` project.

## Fifth task: Use case with your component
It's time to use your component. The last step of the challenge is create a demo (e.g. a login, a menu or a form) using the component you create. We invite you to make a composition with the another components that are part of the library.

### Goal
* Create a demo using your component