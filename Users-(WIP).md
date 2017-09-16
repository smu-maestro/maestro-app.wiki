# Creating Users

To create a user, use the following:

```swift
var user = PFUser()
user.username = "my username/email here"
user.password = "top secret password"
user.email = "optional if we don't have separate username/email"

user.signUpInBackgroundWithBlock {
  (succeeded: Bool, error: NSError?) -> Void in
  if let error = error {
    let errorString = error.userInfo["error"] as? NSString
    // Show the errorString somewhere and let the user try again.
  } else {
    // Hooray! Let them use the app now.
  }
}
```

# Logging In

You're on your own for this one. The docs are too shitty for my lack of Swift knowledge.
