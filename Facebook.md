# Facebook

## Developer account

### Step 1: Create application

* Go to [Facebook](https://developers.facebook.com/)
* Create application by tap on Add a New App button.
* Fill Display Name field and press Create App ID button.

### Step 2: Create and configure test application

* Create test application by tap on Create Test App button.
* Change Test App Name if needed and press Create Test App button.
* App ID on Basic Settings tab is one of parameters that are needed for using by FacebookProvider.
* Press Add Platrorm button and choose iOS.
* Fill Bundle ID field by string from Bundle Identifier field of Xcode project's target.
* Press Save Changes button.

## Xcode project

### Step 1: Add sub-pod to pod file 
Add the facebook sub-pod to your project pod file
```
pod 'GASocialLogin/Facebook'
```
### Step 2: Use framework

* Import GASocialLogin
* Call to facebook login

```swift
import GASocialLogin
        
GASocialLogin.GAFacebookLoginService.shard.loginUser(from: self) {  (result) in
// do something  with  result
}

```