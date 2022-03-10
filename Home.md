# Welcome to the PWABuilder pwa starter Documentation!

[![Build a PWA with the pwa-starter youtube video](http://img.youtube.com/vi/u3pWKpmic_k/0.jpg)](http://www.youtube.com/watch?v=u3pWKpmic_k "Build a PWA with the pwa-starter!")

The PWABuilder pwa-starter is our opinionated, best practices, production tested starter that we use to build all our PWAs, including [PWABuilder itself](https://blog.pwabuilder.com/posts/introducing-the-brand-new-pwa-builder/). The pwa-starter is a starter codebase, just like create-react-app or the Angular CLI can generate, that uses the PWABuilder team&#39;s preferred front-end tech stack:

- [**lit**](https://lit.dev/): Our framework of choice. Lit gives us a way to write code that feels remarkably familiar to popular frameworks like React but that compiles down to browser native Web Components with a tiny runtime that provides things such as performant asynchronous rendering. Put plainly, Lit provides that great developer experience that we may be used too but without any sacrifice in either load-time performance or runtime performance.
- [**@fluent/web-components**](https://docs.microsoft.com/fluent-ui/web-components/): The Fluent Web Components are a set of UI components, just like [Ionic](https://ionicframework.com/), or the [Material Design Web Components](https://material.io/develop/web). These components help your app achieve the Fluent look and feel, ensuring your PWA feels native on Windows!
- [**Vite**](https://vitejs.dev/): Vite handles bundling our code, generating our Service Worker, and can be configured to do [even more](https://vitejs.dev/guide/features.html) if needed!
- [**Vaadin Router**](https://vaadin.github.io/router/vaadin-router/demo/#vaadin-router-getting-started-demos): For routing, we use the Vaadin router. It is built with web components; has a tiny package size and all the features you expect from modern routers.
- [**TypeScript**](https://www.typescriptlang.org/): TypeScript gives us features such as auto complete in our editors that helps make the development process easier, along with being perfect for working in a team because you can provide types for your APIs, making your code almost self-documenting.

This documentation contains all the info you need for working with the starter, and can be navigated using the table of contents to the right :arrow_right::arrow_right::arrow_right:

## First Steps with the pwa-starter

First, we will need a Github account, which we can create at [GitHub](https://github.com/). Once we have a Github account we can then generate a new app.

Choose the local option:

<br />
<br />
<img src="https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/local-button.png" alt="A screenshot that shows the Local button on the pwa-starter Github repo" width=500 />
<br />
<br />

and then click the copy button:

<br />
<br />
<img src="https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/copy-starter.png" alt="A screenshot that shows the copy button on the pwa-starter Github repo" width=500 />
<br />
<br />

After we have our URL copied, open a terminal (Windows Terminal comes by default in Windows 11, but Powershell or any other terminal on your operating system of choice will work) and type `git clone` followed by the URL we just copied. This will clone a copy of the pwa-starter to our device!

<br />
<br />
<img src="https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/git-clone.png" alt="A screenshot that shows the git clone command" />
<br />
<br />

We can then type `cd insert name of the directory created above` and then `npm install` to install our dependencies. We are now ready to start building!

Check [Getting Started](https://github.com/pwa-builder/pwa-starter/wiki/Getting-Started#developing-our-pwa) to learn more about developing your new app!
