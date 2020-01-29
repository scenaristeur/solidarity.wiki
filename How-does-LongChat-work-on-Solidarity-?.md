Welcome to the solidarity wiki!

# Workflow

- When page opens, /dist/index.html loads the <app-element></app-element> from /dist/app-base.js.
That app-base.js is a webpack bundled file from the /src/base/app-element.js (see webpackconfig.js)

- The /src/app-element.js imports the other components/elements : 
```
import './main-element.js'
import './side-element.js'
import './inbox-element.js'
import './contacts-element.js'
import './login-element.js'
import './dialog-element.js'
```

those can then be used in the render(){...} function, in the html`...` part as basic html tags : 

```
...
<login-element ?hidden="${this.webId != null}" name="Login"></login-element>
...
<main-element ?hidden="${this.tab != 'main'}" name="Main"></main-element>
<inbox-element ?hidden="${this.tab != 'inbox'}" name="Inbox"></inbox-element>
...
```

So the app-element contains the main-element that contains the chatter-element that contains three elements : 
```
import './chat-line-element.js'
import './chats-element.js'
import './chat-element.js'
```

each element has a firstUpdated(){...} function that can be used to initialize the component.

# How works the LongChat ?
in the chats-element, a webId is declared
```
this.webId = "https://solidarity.inrupt.net/profile/card#me"
```
then the init() function uses the data function from ldflex ('import data from "@solid/query-ldflex";') to read the pod & get publicTypeIndex then it reads the https://solidarity.inrupt.net/settings/publicTypeIndex.ttl to get all public instances, specifically those corresponding to http://www.w3.org/ns/solid/terms#forClass http://www.w3.org/ns/pim/meeting#LongChat.

it fills the this.pod.instances array that is displayed in the render function with a map to loop over each instance, one button for each instance :

```
    ${this.pod.instances.map((i) => html`...`}
```
each instance has a @click attribute that launch the this.open function

that open function uses evejs agent to send a discover object to the 'Chat' evejs agent that is contained in chat-element
```
  this.agent.send("Chat", {action: "discoverChanged", discover: this.discover})
```

in the chat-element, we listen to messages that has 'discoverChanged' action : 
```
    case "discoverChanged":
        app.discoverChanged(message.discover)
        break;
```
discoverChanged launch the this.open() function that launch the this.openLongChat() function that reads the Pod for messages.
As messages are stored by days, we have to check data[folder]['ldp$contains'] for years, then months then days

the showLongChat function get the lastday path and retrieve all subjects and push it to this.documents array.

each document of that array is displayed by the loop 
```
${this.documents.map((d, index) =>
  html`${d.split('#').length > 1 && d.split('#')[1].startsWith('Msg')? html `
  <li class="list-group-item border-bottom-0 p-0">
  <chat-line-element url="${d}"
  chatOwner="${this.chatOwner}"
  .discover="${this.discover}"
  webId="${this.webId}">.</chat-line-element>
  </li>`
  :html ``
}
`)}
```

that create a chat-line-element for each document 
the chat-line-element display the details of each message getting complementary infos in the updateDocument function

;-)










