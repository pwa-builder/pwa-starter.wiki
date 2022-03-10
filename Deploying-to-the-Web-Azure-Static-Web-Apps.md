# Deploying to the Web with Azure Static Web Apps

Because PWAs are web based applications, we need to publish our PWA to the web! Azure Static Web Apps is a service that makes this very easy and ties in with VSCode! First, follow the directions [here](https://docs.microsoft.com/en-us/azure/static-web-apps/getting-started?tabs=vanilla-javascript#create-a-static-web-app) to start creating your static web app, using custom as the build setup option as that tutorial shows. For the app location prompt, enter `/` . 

<br />
<br />
<img src="https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/static-web-app-slash.png" alt="A screenshot of the input for entering the location of your app code in the Azure Static Web Apps VSCode extension" width=500 />
<br />
<br />

Our setup does production builds in the `dist` directory, so we will enter that as the build output location for our app.

<br />
<br />
<img src="https://github.com/pwa-builder/pwa-starter/blob/main/assets/readme/build-output.png" alt="A screenshot of the input for entering the build output location of our app code  in the Azure Static Web Apps VSCode extension" width=500 />
<br />
<br />

You can then hit enter and VSCode will notify you when your app is live!