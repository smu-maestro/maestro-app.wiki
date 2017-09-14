Initializing Parse:
```swift
let configuration = ParseClientConfiguration { (configuration) -> Void in
    configuration.server = "http://maestro.gdn/parse" // URL to your parse server
    configuration.applicationId = "maestro" // your application ID
    configuration.clientKey = "orange" // supposed to be secret, will change later and remove from github
}
```
    

Relevant functions:

- [Fetch objects](http://parseplatform.org/Parse-SDK-iOS-OSX/api/Classes/PFQuery.html#/c:objc(cs)PFQuery(im)findObjectsInBackground)

Ex (hopefully this is actual Swift):

```swift
let query = new PFQuery(className: "lesson")
query.findObjectsInBackgroundWithBlock { (objects: [PFObject]?, error: NSError?) -> Void in
    if(error != nil) {
            print("Error: \(error!) \(error!.userInfo)")
    } else {
        if let objects = objects {
            for object in objects {
                print("ObjectId: " + object.id)
                let title = object.objectForKey("title")
                print("Title: " + title) 
            }
        }
    }
}
```

- [Fetch object by ObjectId](http://parseplatform.org/Parse-SDK-iOS-OSX/api/Classes/PFQuery.html#/c:objc(cs)PFQuery(im)getObjectInBackgroundWithId:)

(TODO: Snippets on this)

Yay data!

A lesson has the following attributes:
- title: string (friendly name for the lesson)
- number: string (lol. irrelevant rn)
- content: array (the actual content of the lesson)

An item in content can either be a content or a quiz. A content has the following attributes:

- type: string ("content" for content)
- text: string (the text for the card)
- image: string (fully qualified URL of an image)

A quiz has the following attributes:

- type: string ("quiz" for quiz)
- question: string (the question for the card)
- image: string (fully qualified URL of an image)
- answers: array (array of answers and whether or not they are right)

An answer object has the following attributes:

- answer: string (the text of the answer)
- correct: boolean (whether or not the answer is right)

Here is an example lesson in JSON: 
```json
{ title: 'Lesson 2',
  number: '2',
  content: 
   [ { type: 'content',
       text: 'Rhythm in music is defined by beat values. These symbols represent different proportions of duration. A whole note is divided into half notes, which are then divided into quarter notes, etc. Each level in the beat tree is exactly half the duration of the note it stems from.',
       image: 'http://localhost:1337/static/lesson_2/card0.jpg' },
     { type: 'content',
       text: 'A slight addition to the note tree is the concept of “dotting.” When you put a dot after a note, you add half its duration to the beat value. Therefore, dotting a quarter note adds an eighth note to it. A dotted whole note is a whole note plus a half note. You take the value of the next beat down on the beat tree and add it.',
       image: 'http://localhost:1337/static/lesson_2/card1.png' },
     { type: 'content',
       text: 'Just as there are beats to denote the sound of a note, there must be a symbol for the absence of music, or a “rest.” A rest means no notes are played, and it follows its own tree. A good way to remember a whole rest versus a half rest is “a whole (full) gentleman takes his hat off, whereas only half a gentleman keeps his hat on his head.” Or a hole goes in the ground (the whole rest block goes below the line).',
       image: 'http://localhost:1337/static/lesson_2/card2.png' },
     { type: 'content',
       text: 'Another annotation to music that does not affect how it is read, but you will see in music is “barring.” With beat values of 8th and below, one can group the notes using a bar, as seen above. With barred 16th notes, there is merely another line in the bar. ',
       image: 'http://localhost:1337/static/lesson_2/card3.jpg' },
     { type: 'quiz',
       question: 'What is this beat?',
       image: 'http://localhost:1337/static/lesson_2/quiz0.png',
       answers: [Array] },
     { type: 'quiz',
       question: 'What is this rest?',
       image: 'http://localhost:1337/static/lesson_2/quiz1.gif',
       answers: [Array] },
     { type: 'quiz',
       question: 'How many eighth notes are in this beat?',
       image: 'http://localhost:1337/static/lesson_2/quiz2.gif',
       answers: [Array] } ],
  createdAt: 2017-09-12T20:53:03.857Z,
  updatedAt: 2017-09-12T20:53:03.857Z }
```

Since answers show up as arrays here, here's what an answer array looks like:

```json
[ { answer: 'Whole note', correct: false },
  { answer: 'Half note', correct: false },
  { answer: 'Quarter note', correct: true },
  { answer: 'Eighth note', correct: false } ]
```


