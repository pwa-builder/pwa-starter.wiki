# Welcome to the PWABuilder pwa-starter Documentation!

- [Get Started](https://github.com/pwa-builder/pwa-starter/wiki/Getting-Started/)
- [Developing your PWA](https://github.com/pwa-builder/pwa-starter/wiki/Development-Workflows/)
- [Recommended Developer tools](https://github.com/pwa-builder/pwa-starter/wiki/Recommended-Dev-Environment/)
- [Deploying with Azure Static Web Apps](https://github.com/pwa-builder/pwa-starter/wiki/static-web-apps/)
- [Packaging for app stores with PWABuilder](https://github.com/pwa-builder/pwa-starter/wiki/packaging/)
- [Sample Apps](https://github.com/pwa-builder/pwa-starter/wiki/sample-apps)
- [Resources](https://github.com/pwa-builder/pwa-starter/wiki/resources/)

[![Build a PWA with the pwa-starter youtube video](http://img.youtube.com/vi/u3pWKpmic_k/0.jpg)](http://www.youtube.com/watch?v=u3pWKpmic_k "Build a PWA with the pwa-starter!")

The PWABuilder pwa-starter is our opinionated, best practices, production tested starter that we use to build all our PWAs, including [PWABuilder itself](https://blog.pwabuilder.com/posts/introducing-the-brand-new-pwa-builder/). The pwa-starter is a starter codebase, just like create-react-app or the Angular CLI can generate, that uses the PWABuilder team&#39;s preferred front-end tech stack:

- [**lit**](https://lit.dev/): Our framework of choice. Lit gives us a way to write code that feels remarkably familiar to popular frameworks like React but that compiles down to browser native Web Components with a tiny runtime that provides things such as performant asynchronous rendering. Put plainly, Lit provides that great developer experience that we may be used too but without any sacrifice in either load-time performance or runtime performance.
- [**@fluent/web-components**](https://docs.microsoft.com/fluent-ui/web-components/): The Fluent Web Components are a set of UI components, just like [Ionic](https://ionicframework.com/), or the [Material Design Web Components](https://material.io/develop/web). These components help your app achieve the Fluent look and feel, ensuring your PWA feels native on Windows!
- [**Vite**](https://vitejs.dev/): Vite handles bundling our code, generating our Service Worker, and can be configured to do [even more](https://vitejs.dev/guide/features.html) if needed!
- [**Vaadin Router**](https://vaadin.github.io/router/vaadin-router/demo/#vaadin-router-getting-started-demos): For routing, we use the Vaadin router. It is built with web components; has a tiny package size and all the features you expect from modern routers.
- [**TypeScript**](https://www.typescriptlang.org/): TypeScript gives us features such as auto complete in our editors that helps make the development process easier, along with being perfect for working in a team because you can provide types for your APIs, making your code almost self-documenting.

This documentation contains all the info you need for working with the starter, and can be navigated using the table of contents to the right :arrow_right::arrow_right::arrow_right:
