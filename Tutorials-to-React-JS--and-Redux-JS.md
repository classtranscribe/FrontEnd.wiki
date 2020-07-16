To contribute to ClassTranscribe's Front-End, it is important to acquaint yourself with [React JS](https://reactjs.org/) and [Redux JS](https://react-redux.js.org/). Here are some useful tutorials that can help you get started.
1. [React JS](#getting-started-with-react-js)
2. [Redux JS](#getting-started-with-redux-js)

## Getting Started With React JS
### Core React Documentations
Before you start, please go through the [main concepts](https://reactjs.org/docs/hello-world.html) of React.

Here is a list of noteworthy sections in the Docs:
- [Components and Props](https://reactjs.org/docs/components-and-props.html)
- [State and Lifecycle](https://reactjs.org/docs/state-and-lifecycle.html)
- [Handling Events](https://reactjs.org/docs/handling-events.html)
- [Typechecking With PropTypes](https://reactjs.org/docs/typechecking-with-proptypes.html)
- [Hooks](https://reactjs.org/docs/hooks-intro.html)
    - [useState](https://reactjs.org/docs/hooks-state.html)
    - [useEffect](https://reactjs.org/docs/hooks-effect.html)


### Simple Examples
After reading the docs, we can get started with some simple examples. Here is an [official React tutorial](https://reactjs.org/tutorial/tutorial.html) that could give you some ideas on how React works. But this demo is using Class Component which is **NOT recommended** by principles of [single responsibility](https://medium.com/@roni.shabo/single-responsibility-in-reactjs-9c60e4163862) in React.
The Function Component is [much easier to read and test](https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108).

### YouTube Tutorials (Recommended)
There is a great React JS tutorial on YouTube, [ReactJS Tutorial for Beginners](https://www.youtube.com/playlist?list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3). The first 43 videos in this playlist will give you a concept about the basic usage of React. Starting at the [44th video](https://www.youtube.com/watch?v=cF2lQ_gZeA8&list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3&index=45&t=0s), it begins to talk about using React Hooks in Function Components (which has been used a lot in this front-end).

### Codes in ClassTranscribe
If you want to have a glance at the React code of ClassTranscribe, please check out the following ones (these pages are relatively new, i.e. having a higher quality):
##### Simple Ones (Recommended)
- [src/screens/History](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/History) - Histories browsing page.
- [src/screens/Search](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/Search) - Search courses page.
- [src/screens/Course](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/Course) - The course detail page.
##### Complex Ones
- [src/screens/MediaSettings](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/MediaSettings) - the page used for instructors/staffs to manage medias.
- [src/screens/Watch](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/Watch) - The video watch page.
- [src/screens/Instructor](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/Instructor) - The page used for instructors to manage their courses.

## Getting Started With Redux JS
### Redux JS Tutorials
It is not necessary to read all the documentation of [React-Redux](https://react-redux.js.org/). You can be quickly on board by going through this YouTube tutorial [React Redux Tutorial](https://www.youtube.com/playlist?list=PLC3y8-rFHvwheJHvseC3I0HuYI2f46oAK). It will provide you a brief concept about what is Redux and how to use it in a React App.

### Codes in ClassTranscribe
Also, to know how we are using Redux in ClassTranscribe, please check out this directory [src/redux](https://github.com/classtranscribe/FrontEnd/tree/master/src/redux)

## Next Steps
Please choose one of the following wikis to set up the Front-End on your machine.
- [Run ClassTranscribe Front-End](https://github.com/classtranscribe/FrontEnd/wiki/Run-ClassTranscribe-Frontend-(Frontend-Only,-No-Docker)) (Front-End Only, No Docker)
- [Run Full-Stack ClassTranscribe](https://github.com/classtranscribe/Deployment/blob/master/README.md) (With Docker)