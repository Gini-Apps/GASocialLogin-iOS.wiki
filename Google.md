## Developer account
### Step 1: Create application

* Go to [Google](https://developers.google.com/identity/sign-in/ios/start-integrating)
* Get an OAuth client ID by Press "CREATE AN OAUTH CLIENT ID"(for new project) or "GET AN EXISTING OAUTH CLIENT ID" (for existing project).
* Add a URL scheme to your project.

## Xcode project
## Xcode project

### Step 1: Add sub-pod to pod file 
Add the google sub-pod to your project pod file
```
pod 'GASocialLogin/Google'
```
### Step 2: Add google to the configure method

* Import GASocialLogin
* Create GAGoogleLoginConfiguration with the google clientIdentifier
* Add the GAGoogleLoginConfiguration to GASocialLogin.configure(using:) method  
* Implement the GASocialLogin application didFinishLaunchingWithOptions
* Implement the GASocialLogin application open url with options

```swift
import GASocialLogin

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool 
{
        // Override point for customization after application launch.
        let googleConfiguration = GAGoogleLoginConfiguration(clientIdentifier: "your-app-clientIdentifier")

        GASocialLogin.configure(using: [googleConfiguration])
        GASocialLogin.application(application, didFinishLaunchingWithOptions: launchOptions)
        
        return true
}

func application(_ app: UIApplication, open url: URL, options: [UIApplicationOpenURLOptionsKey : Any] = [:]) -> Bool
{
        return GASocialLogin.application(app, open: url, options: options)
}   
```
### Step 3: Use connect with google
To use connect with google implement the GASocialLogin googleLoginService loginWithGmail

```swift
GASocialLogin.shard.googleLoginService?.loginWithGmail(viewController: self) { (result) in
    
     // do something  with  result  
}
```