Initializing Parse:

    let configuration = ParseClientConfiguration { (configuration) -> Void in
      configuration.server = "http://localhost:1337/" // URL to your parse server
      configuration.applicationId = "maestroBackend" // your application ID
      configuration.clientKey = "qwertyuiop" // supposed to be secret, will change later and remove from github
    }

    

Relevant functions:

- [Fetch objects](http://parseplatform.org/Parse-SDK-iOS-OSX/api/Classes/PFQuery.html#/c:objc(cs)PFQuery(im)findObjectsInBackground)

Ex (hopefully this is actual Swift):

    let query = new PFQuery(className: "lesson")
    query.findObjectsInBackgroundWithBlock {
        (objects: [PFObject]?, error: NSError?) -> Void in
        if(error != nil) {
            print("Error: \(error!) \(error!.userInfo)")
        }else{
            if let objects = objects {
                for object in objects {
                    print("ObjectId: " + object.id)
                    let title = object.objectForKey("title")
                    print("Title: " + title) 
                }
            }
        }
    }

- [Fetch object by ObjectId](http://parseplatform.org/Parse-SDK-iOS-OSX/api/Classes/PFQuery.html#/c:objc(cs)PFQuery(im)getObjectInBackgroundWithId:)

The main object to fetch for the demo is 'lesson'

