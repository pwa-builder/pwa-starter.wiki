Prefer a video to reading? Check out our video tutorial [here](https://youtu.be/XOBxYADHerA).

## Getting started with a local dev environment

First, we will need to install Git and a NodeJS environment on our device. For Windows, we can follow these docs: [Set up NodeJS on native Windows | Microsoft Docs](https://docs.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows).

Once we have Git and Node installed, we are now ready to grab a copy of the starter! First, we will need a Github account as we did above, which wecan create at [GitHub](https://github.com/) . Once we have a Github account we can then visit the code repository for the PWABuilder pwa-starter [here](https://github.com/pwa-builder/pwa-starter) .

Now, choose the local option:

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

We can then type `cd insert name of the directory created above` and then `npm install` to install our dependencies.

At this point we should have our dependencies installed, which means we are ready to start our development server! To do this, type `npm run dev` in the terminal, this will start the dev server and open our app in our default browser!
