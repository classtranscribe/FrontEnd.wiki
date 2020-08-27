Here is a brief introduction of the current ClassTranscribe front-end structure.

## Structure
- [App.js](https://github.com/classtranscribe/FrontEnd/tree/master/src/App.js) - Major routes are declared here
- [General Components](https://github.com/classtranscribe/FrontEnd/tree/master/src/components) - General React Components are defined
- [Layout Components](https://github.com/classtranscribe/FrontEnd/tree/master/src/layout) - The basic components for layouting a screen
- [Redux](https://github.com/classtranscribe/FrontEnd/tree/master/src/redux) - Redux states, selectors, and dispatch functions are defined here
- [Azure Application Insights](https://github.com/classtranscribe/FrontEnd/tree/master/src/azure-app-insights) - Configurations for Azure Application Insights
- [Screens](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens) - The major web page screens

    Each screen usually has a `components/` directory containing all the React components used by this screen, and a `controllers/` directory containing scripts and controllers for this screen.
  - [Admin](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/Admin) - Screens for admins
  - [Instructor](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/Instructor) - Screens for instructors
  - [MediaSettings](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/MediaSettings) - Settings for videos
  - [OfferingViewing](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/OfferingViewing) - The homepage
  - [Watch](https://github.com/classtranscribe/FrontEnd/tree/master/src/screens/Watch) - Screen for watching videos

- [utils](https://github.com/classtranscribe/FrontEnd/tree/master/src/utils)
  - [links](https://github.com/classtranscribe/FrontEnd/tree/master/src/utils/links.js) - Pathes to different screens and window's location handlers.
  - [env](https://github.com/classtranscribe/FrontEnd/tree/master/src/utils/env.js) - Environment variable handlers
  - [cthttp](https://github.com/classtranscribe/FrontEnd/tree/master/src/utils/cthttp) - HTTP requests and response handlers for backend API's
  - [user](https://github.com/classtranscribe/FrontEnd/tree/master/src/utils/user) - User/Account information and action handlers
  - [search](https://github.com/classtranscribe/FrontEnd/tree/master/src/utils/search) - Basic search functions
  - [prompt](https://github.com/classtranscribe/FrontEnd/tree/master/src/utils/prompt) - Prompt component creator and controller
  - [user-preference](https://github.com/classtranscribe/FrontEnd/tree/master/src/utils/user-preference) - Contollers for user preference and localStorage
  - [epub-gen](https://github.com/classtranscribe/FrontEnd/tree/master/src/utils/epub-gen) - A ePub file generator for ClassTranscribe

## Next Steps
Please follow this [Contributing Guidelines](https://github.com/classtranscribe/FrontEnd/wiki/Contributing-Guidelines) to contribute the Front-End.