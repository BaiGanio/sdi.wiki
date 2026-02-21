### Step 1. Understand the problem
The few most important things to agree on the chat design are - is one-on-one chat like Facebook, group chat like Slack, game chat like Discord or other creature. Is it web, mobile or both. Should it have group chats and if yes - what's the limit of the participants. What type of data should the system support - text messages or there will be attachments like images, files etc. Should we have end-to-end encryption? How long we should keep the data?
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
  - message arrives - server responds immediately.
  - timeout - server responds "nothing new".
- Client immediately sends another request.
- Still creates many requests and the server now should deal with the "hanging" ones.
#### WebSockets (Road Runner)
Client and the server open a persistent, bidirectional connection. Both sides can send messages at any time.
- Client perform a WebSocket handshake.
- Connection stays open.
- Server pushes messages instantly.
- Client send messages instantly
- True real-time. Support events, presence and is very efficient - one connection per client.

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/chat-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/chat-init.png" />
  </a><br>
  (Figure 12.1 Chat system - initial design)
</p>

### Step 3. Design deep dive
#### Stateless service (S1, S2, S7)
Traditional services connected via HTTP. They stay behind load balancer, which routes to the correct ones based on the request path.
#### Stateful service (S25, S32, S88)
Each client maintains persistent connection via web socket with the chat server - thus why.
#### Third-party integration (S3)
Push notifications are crucial for chat applications. They should inform the user even if it's offline. 
#### Scalability
Besides raising a red flag, the proposal of single server setup might suit the design well in the beginning. It doesn't matter if no technologist will accept this. Each journey starts with that, everything else comes after. Modern cloud server on Azure could provide up to 16 TB of RAM. If each connection consumes 10 KB - this means about 50 GB or RAM. More than enough to support the whole app at once. 
> Such choice might lead to unrealistic result. Single server is the single point of failure. But it's a good starting point.   
#### Storage
Usually two type of databases are recommended to be in use:
- Relational
  - Stores generic data such as user profile, settings, friends etc.
- Key-Value store
  - Provides low latency for accessing data and scales easily horizontally.
> Availability and scalability are achieved with data sharding and replication.   

#### Data model

<table>
  <tr>
    <th colspan="2">message (direct message)</th>
    <th colspan="2">group_message</th>
  </tr>

  <tr>
    <th>field</th>
    <th>type</th>
    <th>field</th>
    <th>type</th>
  </tr>

  <tr>
    <td>message_id</td>
    <td>bigint</td>
    <td>channel_id</td>
    <td>bigint</td>
  </tr>

  <tr>
    <td>message_from</td>
    <td>bigint</td>
    <td>message_id</td>
    <td>bigint</td>
  </tr>

  <tr>
    <td>message_to</td>
    <td>bigint</td>
    <td>user_id</td>
    <td>bigint</td>
  </tr>

  <tr>
    <td>content</td>
    <td>text</td>
    <td>content</td>
    <td>text</td>
  </tr>

  <tr>
    <td>created_at</td>
    <td>timestamp</td>
    <td>created_at</td>
    <td>timestamp</td>
  </tr>
</table>


<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/chat-final.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/chat-final.png" />
  </a><br>
  (Figure 12.1 Chat system - initial design)
</p>


### Step 4. Wrap up
