## Why use micro-frontends
Traditional development of a monolithic frontend applications have required all developers to collaborate within a single codebase and also ship updates together using a release process. As an application grows over time and more teams are added this can slow the development of the overall system.

One way of alleviating this is to divide the larger monolith into smaller applications. This way each team can develop in isolation and then ship updates on their own timeline. There are many existing tools for frontend developers that do just that. The most common is [Module Federation](https://webpack.js.org/concepts/module-federation/). This tool allows for teams to develop web applications independently and then bring the builds dependencies together at run-time. It works great for hosted web applications. For most teams a tool like this is probably not needed, but when you have multiple teams trying to collaborate and ship updates independently it can offer a lot of autonomy and value.

## Purpose of Portals for Capacitor
These tools work great for the web because web based micro-frontends developers can deploy real time. And each application lives on a different server or directory location so this separation is inherent to the web. But the same can not be said for mobile applications.

Mobile applications (Native or Hybrid) are monoliths by their very nature. They are built, packaged, and released through a single release pipeline straight to an app store or to a Mobile Device Management solution.

What Portals for Capacitor adds is a way for these monoliths to be separated into micro-frontends. It is not a competitor to tools like Module Federation. Portals for Capacitor is complementary. Allowing organizations to break down Capacitor applications into web based Micro-Frontends(MFE). These applications can be developed in isolation and then released independently using AppFlow with over the air LiveUpdates.

**Steps for implementing Portals for Capacitor**
1. Setup Module Federation between your mobile applications. Ensure that it works in a browser.
2. Configure the shell application to work in Capacitor. Ensure that it works in a mobile emulator.
3. Setup AppFlow LiveUpdates so that you can publish updates to each application independently.

### Installation
To get started with Portals for Capacitor the first thing you will need is Ionic Enterprise for you app. If you have not already setup Ionic Enterprise in your app, [follow the one-time setup steps](https://ionic.io/docs/premier-plugins/setup).

Next, install the plugin:
```sh
npm install @ionic-enterprise/capacitor-portals
```

## Using Portals for Capacitor with Module Federation

The first thing you will need to do is choose a web based micro-frontend solution. The most common is Module Federation. After you have chosen and setup module federation between your apps you will need to configure it for how to build for Capacitor. The easiest way to do this is to add an environment variable to your npm build script.

In this case we are setting the variable CAP_BUILD to true.
```javascript
"scripts: {
  "build": "cross-env CAP_BUILD=true nx run-many --target=build --all",
  ...
}
```

This variable is then accessed within your module federation configuration as a way to identify when to use the Capacitor paths for your remotes. You can see below that we have three different MFEs that we are pulling into our primary Capacitor application (`account`, `checkout`, `helpinfo`).
```javascript
const isCapBuild = process.env.CAP_BUILD;

const remotes =
  isCapBuild == null
    // Configuration for when developing locally
    ? {
        account: 'account@http://localhost:3004/remoteEntry.js',
        checkout: 'checkout@http://localhost:3005/remoteEntry.js',
        helpinfo: 'helpinfo@http://localhost:3006/remoteEntry.js',
      }
    // Configuration for when building for capacitor
    : {
        account: `account@account/remoteEntry.js`,
        checkout: `checkout@checkout/remoteEntry.js`,
        helpinfo: `helpinfo@helpinfo/remoteEntry.js`,
      };

module.exports = {
  name: 'shell',
  remotes,
  ...
}
```

## Capacitor Configuration
The next step is to configure capacitor so that it knows where these files exist on the initial application build. You can see that there is configuration for the shell or main application and then config for the MFEs that are separate. the webDir paths are relative your the base directory of the shell application (where this configuration file lives). The names correspond to how you named the directories within the module federation config (`account`, `checkout`, `helpinfo`).
```typescript
const capacitorConfig: CapacitorConfig = {
  appId: 'io.ionic.portals.ecommercewebapp',
  appName: 'Portals Web App',
  webDir: '../shell/build',
  bundledWebRuntime: false,
  plugins: {
    // Portals for Capacitor configuration
    Portals: {
      shell: {
        name: 'shell',
        webDir: './build',
      },
      apps: [
        {
          name: 'account',
          webDir: '../account/build',
        },
        {
          name: 'checkout',
          webDir: '../checkout/build',
        },
        {
          name: 'helpinfo',
          webDir: '../helpinfo/build',
        },
      ],
    },
  },
};
```

After this configuration is complete you should be able to build the shell application and see everything tied together in your native emulator. Easiest way to do this is run `npx cap open ios` and then build in Xcode.

## LiveUpdates
The real power of Portals for Capacitor comes in with AppFlow LiveUpdates. So let's configure a few of the applications we are using. If you are using a mono-repo you will need to add some configuration to your base directory. You can read more about that in [AppFlows docs](https://ionic.io/docs/appflow/cookbook/appflow-config)

First lets add config for the main shell application. Modify the `capacitor.config.ts` file to add the following.
```typescript
    Portals: {
      shell: {
        name: 'shell',
        webDir: './build',
        liveUpdateConfig: {
          appId: "YOUR_APP_ID_IN_APPFLOW",
          channel: "production",
          autoUpdateMethod: "none"
        }
      },
```
- **appId**: Replace `YOUR_APP_ID_IN_APPFLOW` with your own id. (example: `e9597b11`)
- **channel**: By default all releases happen in AppFlow from the `production` channel but you can setup whatever channel you need here.
- **autoUpdateMethod**: Options would be `none` or `background`. You would choose `none` if you want to call the update method on your own, but the most common choice here would be `background` where the updates happen automatically.

After you have made these changes and done a build the application will begin pulling updates from AppFlow using the IDs that you have provided.