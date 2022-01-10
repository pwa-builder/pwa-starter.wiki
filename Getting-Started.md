Prefer a video to reading? Check out our video tutorial [here](https://youtu.be/XOBxYADHerA).

# Getting Started

This is one of the areas web development really shines, setting up our development environment to build a PWA only requires a Web Browser and a Github Account! However, I will also show how you can get started with a local development environment too.

## Getting started with a local dev environment

You can also start building your app locally on your device instead of running your dev environment in Github Codespaces, although the setup is more involved and will take more time if you do not already have a web development setup on your device.

First, you will need to install Git and a NodeJS environment on your device. Luckily, Windows makes it very easy to install and setup these tools [Set up NodeJS on native Windows | Microsoft Docs](https://docs.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows).

Once you have Git and Node installed, you are now ready to grab a copy of the starter! First, you will need a Github account as we did above, which you can create at [GitHub](https://github.com/) . Once you have a Github account you can then visit the code repository for the PWABuilder pwa-starter [here](https://github.com/pwa-builder/pwa-starter) .

Now, instead of choosing the Codespaces option you can follow the direction on the local option:

![A screenshot that shows the Local button on the pwa-starter Github repo](https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/local-button.png)

You should then tap the copy button:

![A screenshot that shows the copy button on the pwa-starter Github repo](https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/copy-starter.png)

After you have your URL copied, open your terminal (Windows Terminal comes by default in Windows 11, but Powershell or any other terminal on your operating system of choice will work) and type `git clone` followed by the URL you just copied. This will clone your copy of the pwa-starter to your device!

![A screenshot that shows the git clone command](https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/git-clone.png).

You can then type `cd insert name of the directory created above` and then `npm install` to install our dependencies.

At this point you should have your dependencies installed, which means we are ready to start our development server! To do this, type `npm run dev` in the terminal, this will start the dev server and open your app in your browser!

If you want to run in https rather than http, there are a few more steps. First you'll need to [generate a local cert for your internal network using mkcert](https://github.com/FiloSottile/mkcert#installation).

The developer web server bundled with our front end is Modern Web, which takes a configuration file called `web-dev-server.config.mjs`. We ship the file with the name `web-dev-server.config.mjs.https` so Modern Web doesn't try to use https by default; so next rename the file to `web-dev-server.config.mjs`. Edit this file with your values and then type `npm run dev`. Some mobile browsers will still complain a little, but just go to advanced and say you want to continue anyway.

## Getting started in the cloud ☁️

Ever built an app or even wrote code without installing ANTYHING? We are going to do just that today using [Github Codespaces](https://github.com/features/codespaces)! The first thing you will need is a Github account, which you can create at [GitHub](https://github.com/) . Once you have a Github account you can then visit the code repository for the PWABuilder pwa-starter, which is hosted on Github [here](https://github.com/pwa-builder/pwa-starter) . At this point, you should be looking at the code repo for the starter:

![A screenshot of the Github repo page for the PWABuilder pwa-starter](https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/pwa-starter-overview.png)

![A screenshot that shows the Use this template button on the pwa-starter Github repo page](https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/use-this-template.png)

Since this is a template repo, we can tap the &quot;Use this template&quot; button, which will then prompt you to create a repo on your account. Just follow the instructions and enter the name of your app and you will have your codebase to start developing on!

![A screenshot that shows the screen for creating a new repository from the pwa-starter on Github](https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/new-repo-from-starter.png)

Just to review what happened here: We just created a Github repository for our app, complete with all the common dev tools discussed above already set up (framework, router, build system etc) and code to help get you started building your app by just tapping a few buttons on Github 😊

Now just one more step before we can start writing code, lets create our developer environment. Github Codspaces enables you to create a full developer environment right within your browser. It includes the full version of Visual Studio Code with extension support and all the common runtimes you would need, including Node, which we will be using for our app. To create our Codespace, tap the green &quot;code&quot; button and then choose Codespaces. You can then tap the &quot;New Codespace&quot; button to start generating a Codespace.

![A screenshot that shows the New codespace button on Github.](https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/codespace-button.png)

Once it is done generating you should see VSCode running right in your browser of choice!

![A screenshot of your Codespace running in the Microsoft Edge web browser](https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/vscode-in-browser.png)

You can now [open the terminal in VSCode](https://code.visualstudio.com/docs/editor/integrated-terminal#:~:text=In%20Visual%20Studio%20Code%2C%20you%20can%20open%20an,the%20Ctrl%2B%60%20keyboard%20shortcut%20with%20the%20backtick%20character.) and type `npm install` to install our dependencies.

At this point you should have your dependencies installed, which means we are ready to start our development server! To do this, type `npm run dev` in the terminal, this will start the dev server and open your app in your browser!
