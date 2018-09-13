
## Developer account

### Step 1: Create application

* Go to [Facebook](https://developers.facebook.com/)
* Create application by tap on Add a New App button.
* Fill Display Name field and press Create App ID button.

## Xcode project

### Step 1: Add sub-pod to pod file 
Add the facebook sub-pod to your project pod file
```
pod 'GASocialLogin/Facebook'
```
### Step 2: Add facebook to the configure method

* Import GASocialLogin
* Create GAFacebookLoginConfiguration with the facebook URLScheme
* Add the GAFacebookLoginConfiguration to GASocialLogin.configure(using:) method  
* Implement the GASocialLogin application didFinishLaunchingWithOptions
* Implement the GASocialLogin application open url with options

```swift
import GASocialLogin

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool 
{
        // Override point for customization after application launch.
        let facebookConfiguration = GAFacebookLoginConfiguration(facebookURLScheme: "your-app-facebookURLScheme")

        GASocialLogin.configure(using: [facebookConfiguration])
        GASocialLogin.application(application, didFinishLaunchingWithOptions: launchOptions)
        
        return true
}

func application(_ app: UIApplication, open url: URL, options: [UIApplicationOpenURLOptionsKey : Any] = [:]) -> Bool
{
        return GASocialLogin.application(app, open: url, options: options)
}   
```
### Step 3: Use connect with facebook
To use connect with facebook Implement the GASocialLogin facebookLoginService login user

```swift
GASocialLogin.shard.facebookLoginService?.loginUser(from: self) {  (result) in
    
     // do something  with  result  
}
```