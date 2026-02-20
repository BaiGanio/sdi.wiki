### Step 1. Understand the problem
The few most important things to agree on the chat design are - is one-on-one chat like Facebook, group chat like Slack, game chat like Discord etc. Is it web, mobile or both. Should it have group chats and what's the limit of the participant. What type of data should the system support - text messages or there will be an attachment like images, files etc. Should we have end-to-end encryption? How long we should keep the data?
#### For simplicity the system will require the following features:
- One-on-one chat with low latency
- Group chat up to 100 people
- Online presence
- Multiple device support - user can log in through several devices
- Push notifications
- DAU - 50 millions
### Step 2. Propose high-level design
The initial design is not so complicated. We have a chat service which receives messages from the clients, find the right recipients and send them the message. Or if they are not online - hold it until they are back.
#### The flow
The sender send an HTTP request to the chat service. This is the most common way for the sender. Simple 'keep-alive' in the header is enough to maintain a persistent connection. The receiver part is a bit complicated.
#### Polling (Wile E. Coyote)
The client repeatedly asks the server: "Do you have any new messages?".
- Client send a request every X seconds.
- Server responds immediately with whatever it has (often nothing).
- Client repeats.
- Waste of resources. Many request for nothing.
#### Long polling (Tasmanian Devil)
The client asks the server for updates and the server holds the connection open until something new happens.
- Client send a request.
- Server waits (about 30 seconds)
- If: 
  - message arrives - server responds immediately
  - timeout - server responds "nothing new"
- Client immediately sends another request.
- Still creates many requests and the server should deal with "hanging" requests.
#### WebSockets (Road Runner)
Client and the server open a persistent, bidirectional connection. Both sides can send messages at any time.
- Client perform a WebSocket handshake.
- Connection stays open.
- Server pushes messages instantly.
- Client send messages instantly
- True real-time, support events, presence and very efficient - one connection per client.

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/chat-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/chat-init.png" />
  </a><br>
  (Figure 12.1 Chat system - initial design)
</p>

### Step 3. Design deep dive




### Step 4. Wrap up
