## Vite
The build system we use [Vite](https://vitejs.dev/), while being simple to use out of the box, is also very flexible and packed with useful features that can be enabled. It also heavily follows web standards, ensuring your bundle sizes are small and your app stays maintainable.

By default you will get:

- [HMR](https://vitejs.dev/guide/features.html#hot-module-replacement): Your app will automatically reload quickly right after we save new changes to our code
- [TypeScript support](https://vitejs.dev/guide/features.html#typescript)
- [Handles NPM dependencies](https://vitejs.dev/guide/features.html#npm-dependency-resolving-and-pre-bundling)
- [CSS Modules](https://vitejs.dev/guide/features.html#css-modules)
- [Web Workers](https://vitejs.dev/guide/features.html#web-workers)

and more!


## UI Libraries
Any UI library can be used with the PWABuilder pwa-starter! It is important to remember however that your choice of UI toolkit / components will have an effect on overall performance. Because of this, the team recommends choosing UI libraries that are built mainly as CSS classes (such as Bootstrap) or libraries built with Web Components such as the default UI toolkit for this starter, [fluent-components](https://docs.microsoft.com/fluent-ui/web-components/). Other UI libraries that we recommend checking out:

- [Ionic UI Components](https://ionicframework.com/docs/components)
- [Material Components](https://material.io/develop/web)
- [Shoelace](https://shoelace.style/)