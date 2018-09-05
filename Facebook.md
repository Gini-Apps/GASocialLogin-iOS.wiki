# Facebook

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
### Step 2: Use framework

* Import GASocialLogin
* Call to facebook login

```swift
import GASocialLogin
        
GASocialLogin.GAFacebookLoginService.shard.loginUser(from: self) {  (result) in
// do something  with  result
}

```