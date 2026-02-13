## 1. SpeakHub

ok so SpeakHub is like Discord / TeamSpeak but we building it ourselves from scratch in C++.
the idea is simple — u create a server, invite ur friends, chat with them in text, or hop in voice channel and talk.

for the MVP we not making it fancy. we just need the core stuff working:
- create server
- invite ppl
- text chat
- voice chat (with mute, deafen, speak)
- thats it

but important thing — we not building throwaway code. everything we write now should be solid enough that when we wanna scale it later to thousands of users, we dont need to rewrite the whole thing. the foundation gotta be right from day one.

---

## 2. what the MVP does (and what it doesnt)

### what we building

| feature | what it does |
|---|---|
| **register + login** | username + email + password. email verification required. JWT tokens for staying logged in. |
| **create server** | u make a server, it auto creates `#welcome` text channel and `Voice 1` voice channel for u |
| **invite system** | owner generates invite code like `HUB-A3X9`, friend enters the code and they in |
| **text chat** | real time messages using WebSocket. messages saved in database so u can scroll back |
| **voice chat** | real time voice using Opus codec over UDP. goes thru our SFU server that forwards audio to everyone |
| **voice controls** | mute (stop sending ur voice), deafen (stop hearing others), speak (unmute) |
| **event sounds** | u know the sounds when someone joins or leaves voice channel? yeah those |
| **who's online** | u can see whos online and who's in which voice channel |
| **multiple servers** | u can be in many servers but only in one voice channel at a time |

### what we NOT building yet

- no custom channels (just the default ones for now)
- no screen share / video
- no roles or permissions
- no file uploads
- no notifications
- no server settings
- no friend list / DMs
- no mobile app
- no end to end encryption

we add all this stuff later. the database and architecture already supports it, we just not coding the features yet.

---

## 3. how the whole thing connects together

```
┌──────────────────────────────────────────────────────────────┐
│                     Docker Network                            │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐ │
│  │  PostgreSQL  │  │    Redis    │  │   Voice Service      │ │
│  │  (database)  │  │  (sessions  │  │   (SFU Relay)        │ │
│  │             │  │   + whos    │  │   UDP :5000-5100     │ │
│  │   :5432     │  │   online)   │  │   Control WS :5050   │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬───────────┘ │
│         │                │                     │             │
│         └────────┬───────┘                     │             │
│                  │                             │             │
│           ┌──────┴──────┐                      │             │
│           │   Backend   │◄─────────────────────┘             │
│           │  (API + WS) │                                    │
│           │             │                                    │
│           │  HTTP :8000 │                                    │
│           │  WS   :8001 │                                    │
│           └─────────────┘                                    │
└──────────────────────────────────────────────────────────────┘
        ▲               ▲                    ▲
        │ HTTP/REST     │ WebSocket          │ UDP (voice)
        │               │                    │
┌───────┴───────────────┴────────────────────┴─────────────────┐
│                    SpeakHub Desktop App                       │
│                       (Qt6 / C++)                            │
│                                                              │
│  ┌──────────┐  ┌──────────────┐  ┌─────────────────────┐    │
│  │ REST API │  │  WebSocket   │  │   UDP Audio Engine  │    │
│  │  Client  │  │   Client     │  │  (Opus enc/dec)     │    │
│  └──────────┘  └──────────────┘  └─────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

### so what each thing does

**Backend (the main server)**
- handles everything: register, login, create server, invites, etc
- runs REST API for normal requests (like "give me my servers list")
- runs WebSocket server for real time stuff (like "new message just came in")
- talks to the Voice Service to tell it "hey this user joining voice channel, get ready"

**Voice Service (separate service)**
- this is the SFU (Selective Forwarding Unit) — basically a relay
- when u talk, ur audio goes to this server, then it sends it to everyone else in the channel
- its separate from the main backend on purpose — so later we can run multiple copies of it when we got many users
- designed to work behind load balancer from day one

**PostgreSQL (the database)**
- stores everything permanent: users, servers, channels, messages, invitations (for now)
- all the stuff that needs to survive a restart

**Redis (the fast memory store)**
- stores temporary stuff: who's logged in, whos online, whos in which voice channel
- also handles pub/sub — when something happens, it tells all the servers about it
- way faster than database for stuff that changes every second

---

## 4. tech stack — what we using and why

| what | technology | why we using it |
|---|---|---|
| backend server | **Boost.Beast + Boost.Asio** | its the real deal for C++ networking. async, fast, production ready. gives us full control |
| voice service | **Boost.Asio (UDP)** | same async framework but for UDP voice packets. separate process so it scales on its own |
| audio codec | **Opus** (libopus) | literally what Discord uses. best codec for real time voice. low latency, sounds good even at low bitrate |
| desktop app | **Qt6 (C++)** | gives us everything: UI widgets, WebSocket, UDP sockets, microphone/speaker access. and its cross platform so when we want linux/mac later its easy |
| database | **PostgreSQL 16** + **libpqxx** | solid relational database. libpqxx is the C++ driver for it |
| cache/sessions | **Redis 7** + **hiredis** | super fast in-memory store. perfect for sessions and "whos online" stuff. hiredis is the C driver |
| containers | **Docker + Docker Compose** | everything runs in containers. one command to start everything. same setup for everyone |
| build system | **CMake + Makefile** | CMake compiles the C++. Makefile wraps docker commands |

---

## 5. project structure — how the folders look

```
speakhub/
├── Makefile                    # run "make run" and everything starts
├── docker-compose.yml          # defines all the services
├── .env                        # passwords, ports, secrets
├── .gitignore
│
├── backend/                    # the main API + WebSocket server
│   ├── Dockerfile
│   ├── CMakeLists.txt
│   ├── src/
│   │   ├── main.cpp
│   │   ├── server/
│   │   │   ├── http_server.cpp/.hpp      # REST API (register, login, etc)
│   │   │   └── ws_server.cpp/.hpp        # WebSocket (real time chat + events)
│   │   ├── auth/
│   │   │   ├── auth_controller.cpp/.hpp  # register, login, verify email, refresh token
│   │   │   ├── jwt.cpp/.hpp              # creating and checking JWT tokens
│   │   │   └── password.cpp/.hpp         # hashing passwords with Argon2
│   │   ├── models/
│   │   │   ├── user.cpp/.hpp
│   │   │   ├── server.cpp/.hpp
│   │   │   ├── channel.cpp/.hpp
│   │   │   ├── message.cpp/.hpp
│   │   │   └── invitation.cpp/.hpp
│   │   ├── services/
│   │   │   ├── server_service.cpp/.hpp   # creating servers, managing channels
│   │   │   ├── chat_service.cpp/.hpp     # sending and getting messages
│   │   │   ├── invite_service.cpp/.hpp   # creating and validating invite codes
│   │   │   └── presence_service.cpp/.hpp # tracking who's online via Redis
│   │   ├── db/
│   │   │   ├── connection_pool.cpp/.hpp  # pool of database connections (dont open new one every time)
│   │   │   └── redis_client.cpp/.hpp     # talking to Redis
│   │   └── config/
│   │       └── config.cpp/.hpp           # reads settings from .env
│   ├── include/
│   └── tests/
│
├── voice/                      # the voice relay service (SFU)
│   ├── Dockerfile
│   ├── CMakeLists.txt
│   ├── src/
│   │   ├── main.cpp
│   │   ├── sfu/
│   │   │   ├── relay.cpp/.hpp            # the core: receives audio packet, sends to everyone else
│   │   │   ├── room.cpp/.hpp             # keeps track of who's in which voice room
│   │   │   └── packet.cpp/.hpp           # the format of UDP voice packets
│   │   ├── control/
│   │   │   └── control_ws.cpp/.hpp       # backend tells voice service "user joining" or "user leaving"
│   │   └── config/
│   │       └── config.cpp/.hpp
│   └── tests/
│
├── client/                     # the desktop app (what the user sees)
│   ├── Dockerfile              # builds the app inside Docker, spits out a .exe
│   ├── CMakeLists.txt
│   ├── src/
│   │   ├── main.cpp
│   │   ├── app/
│   │   │   └── application.cpp/.hpp      # app startup and lifecycle
│   │   ├── ui/
│   │   │   ├── main_window.cpp/.hpp      # the main window layout
│   │   │   ├── login_view.cpp/.hpp       # login and register screen
│   │   │   ├── server_list.cpp/.hpp      # left sidebar with ur servers
│   │   │   ├── channel_view.cpp/.hpp     # shows channels and whos in voice
│   │   │   ├── chat_view.cpp/.hpp        # the chat area where messages show up
│   │   │   └── voice_controls.cpp/.hpp   # mute, deafen, disconnect buttons
│   │   ├── network/
│   │   │   ├── api_client.cpp/.hpp       # calls the REST API
│   │   │   ├── ws_client.cpp/.hpp        # WebSocket connection for chat
│   │   │   └── udp_voice.cpp/.hpp        # sends and receives voice over UDP
│   │   ├── audio/
│   │   │   ├── audio_engine.cpp/.hpp     # grabs audio from mic, plays to speakers
│   │   │   ├── opus_codec.cpp/.hpp       # compresses/decompresses voice with Opus
│   │   │   └── sound_events.cpp/.hpp     # plays the join/leave/mute sounds
│   │   └── state/
│   │       └── app_state.cpp/.hpp        # keeps track of app state (which server ur in, etc)
│   ├── resources/
│   │   ├── sounds/                       # the event sound files
│   │   │   ├── user_join.wav
│   │   │   ├── user_leave.wav
│   │   │   ├── mute.wav
│   │   │   └── deafen.wav
│   │   └── icons/
│   └── tests/
│
├── database/
│   ├── Dockerfile
│   └── init/
│       └── 001_schema.sql               # creates all the tables when u first run it
│
└── redis/
    └── redis.conf
```

---

## 6. database tables — what we storing

### how tables relate to each other

```
users ─────┐
            ├──< members >──┤
servers ────┘                │
    │                        │
    └──< channels            │
            │                │
            └──< messages ───┘

users ──< invitations >── servers
```

basically:
- users can be members of many servers (thru the members table)
- servers have channels (text and voice)
- channels have messages
- users can create invitations for their servers

### the actual tables

```sql
-- this is where users go
CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username      VARCHAR(32) UNIQUE NOT NULL,
    email         VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,                  -- we never store actual password, just the hash
    email_verified BOOLEAN DEFAULT FALSE,         -- cant use app until this is true
    verification_token UUID,                      -- the token we send in email
    avatar_url    TEXT,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW()
);

-- servers (like a Discord server)
CREATE TABLE servers (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(100) NOT NULL,
    owner_id    UUID NOT NULL REFERENCES users(id),  -- who created it
    icon_url    TEXT,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- channels inside a server (text or voice)
-- for MVP we auto create #welcome + Voice 1, but the table supports adding more later
CREATE TABLE channels (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    server_id   UUID NOT NULL REFERENCES servers(id) ON DELETE CASCADE,
    name        VARCHAR(100) NOT NULL,
    type        VARCHAR(10) NOT NULL CHECK (type IN ('text', 'voice')),  -- only these 2 types
    position    INTEGER DEFAULT 0,                -- for ordering channels later
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- who is member of which server
CREATE TABLE members (
    user_id     UUID NOT NULL REFERENCES users(id),
    server_id   UUID NOT NULL REFERENCES servers(id) ON DELETE CASCADE,
    role        VARCHAR(20) DEFAULT 'member',     -- for later: admin, moderator, etc
    joined_at   TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (user_id, server_id)              -- one user cant join same server twice
);

-- chat messages
CREATE TABLE messages (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    channel_id  UUID NOT NULL REFERENCES channels(id) ON DELETE CASCADE,
    author_id   UUID NOT NULL REFERENCES users(id),
    content     TEXT NOT NULL,
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    edited_at   TIMESTAMPTZ                       -- null means never edited
);

-- invite codes
CREATE TABLE invitations (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    server_id   UUID NOT NULL REFERENCES servers(id) ON DELETE CASCADE,
    created_by  UUID NOT NULL REFERENCES users(id),
    code        VARCHAR(12) UNIQUE NOT NULL,       -- the code like HUB-A3X9
    max_uses    INTEGER,                           -- null = unlimited
    use_count   INTEGER DEFAULT 0,                 -- how many ppl used it
    expires_at  TIMESTAMPTZ,                       -- null = never expires
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- indexes so queries dont take forever
CREATE INDEX idx_messages_channel ON messages(channel_id, created_at DESC);
CREATE INDEX idx_members_server ON members(server_id);
CREATE INDEX idx_members_user ON members(user_id);
CREATE INDEX idx_channels_server ON channels(server_id);
CREATE INDEX idx_invitations_code ON invitations(code);
```

---

## 7. Redis — the fast stuff we keep in memory

```
# when user logs in we store their refresh token here (expires in 7 days)
session:{user_id}              → refresh_token

# set of all users currently online
presence:online                → { user_id, user_id, ... }

# who is in which voice channel right now
voice:channel:{channel_id}     → { user_id, user_id, ... }

# what is this user doing in voice (are they muted? deafened?)
voice:user:{user_id}           → { channel_id, muted, deafened }

# pub/sub — when something happens, broadcast it to all server instances
pubsub:server:{server_id}      → presence updates, typing indicators
pubsub:voice:{channel_id}      → voice state changes (join, leave, mute)
```

why Redis and not just database? because this stuff changes every second. someone goes online, offline, mutes, unmutes, joins channel, leaves channel... database would be too slow for this. Redis keeps it all in RAM so its instant.

---

## 8. API — what the client talks to

### REST API (normal HTTP requests)

#### auth stuff
```
POST   /api/auth/register          # create account (sends verification email)
POST   /api/auth/verify-email      # verify email with the token from email
POST   /api/auth/login             # login → gives u JWT + refresh token
POST   /api/auth/refresh           # JWT expired? use refresh token to get new one
POST   /api/auth/logout            # kills ur session and clear your token mean you will logout from all sessions (maybe change that idea later, but dont know yet)
```

#### server stuff
```
POST   /api/servers                # create a server (auto makes #welcome + Voice 1)
GET    /api/servers                # get list of servers im in
GET    /api/servers/:id            # get server info + its channels
DELETE /api/servers/:id            # delete server (only owner can do this)
```
#### channels
```
GET    /api/servers/:id/channels   # get channels in a server
```

#### messages
```
GET    /api/channels/:id/messages  # get message history (paginated, not all at once)
```

#### invites
```
POST   /api/servers/:id/invites    # generate invite code
POST   /api/invites/join           # use invite code to join a server
```

#### voice
```
POST   /api/voice/join             # "i wanna join this voice channel" → server gives u UDP address
POST   /api/voice/leave            # leave voice channel
```

### WebSocket events (the real time stuff)

after u connect with ur JWT, messages go back and forth like this:

#### what the client sends to server
```json
{ "op": "chat_message",    "d": { "channel_id": "...", "content": "yoo whats up" } }
{ "op": "typing_start",    "d": { "channel_id": "..." } }
{ "op": "voice_state",     "d": { "muted": true, "deafened": false } }
{ "op": "heartbeat",       "d": { "seq": 42 } }
```

#### what the server sends to client
```json
{ "op": "chat_message",    "d": { "id": "...", "channel_id": "...", "author": {...}, "content": "...", "created_at": "..." } }
{ "op": "typing_start",    "d": { "channel_id": "...", "user": {...} } }
{ "op": "presence_update", "d": { "user_id": "...", "status": "online" } }
{ "op": "voice_state",     "d": { "channel_id": "...", "user_id": "...", "muted": true, "deafened": false } }
{ "op": "member_join",     "d": { "server_id": "...", "user": {...} } }
{ "op": "member_leave",    "d": { "server_id": "...", "user_id": "..." } }
{ "op": "heartbeat_ack",   "d": { "seq": 42 } }
```

heartbeat is just to check the connection is still alive. client sends it every X seconds, server responds with ack.

---

## 9. voice protocol — how audio actually moves

### the UDP packet format

every 20ms each client sends one of these:

```
┌─────────────────────────────────────────────────────────┐
│                    UDP Packet                            │
├──────────┬──────────┬──────────┬────────────────────────┤
│  Header  │  Seq #   │ Timestamp│    Opus Audio Data     │
│  (1 B)   │  (2 B)   │  (4 B)   │   (up to 960 bytes)   │
└──────────┴──────────┴──────────┴────────────────────────┘
```

- **Header** (1 byte): version + packet type (audio, keepalive, or silence)
- **Sequence number** (2 bytes): so we can detect lost packets and put them in order
- **Timestamp** (4 bytes): for syncing audio playback
- **Opus data** (variable): the actual compressed voice audio

### how joining voice works step by step

```
1. u click on "Voice 1" channel
2. client sends POST /api/voice/join { channel_id }
3. backend checks ur actually a member of this server
4. backend tells Voice Service "hey, this user is coming, here's their ID"
5. backend sends back to client: { udp_host, udp_port, ssrc }
   (ssrc = ur unique stream ID so voice service knows which packets are urs)
6. client starts grabbing audio from ur mic
7. audio goes: Mic → Opus compress → UDP packet → send to voice server
8. voice server takes ur packet and sends copies to everyone else in the channel
9. other ppls audio comes back: UDP packet → Opus decompress → plays in ur speakers
10. event sound plays so everyone knows u joined
```

### audio settings
| what | value |
|---|---|
| codec | Opus |
| sample rate | 48,000 Hz |
| channels | mono (1 channel, its voice not music) |
| frame size | 20 ms |
| bitrate | 64 kbps |
| packets per second | 50 (one every 20ms) |

---

## 10. voice service (SFU) — the relay server

this is a separate service from the main backend. its job is simple: receive audio from each person and forward it to everyone else in the same room.

### why its separate

because voice is the heaviest part. when we got 100 voice channels going at the same time, we can just spin up more voice servers without touching the main backend. thats why we designed it this way from day one.

### how it scales

```
                    ┌─────────────────────────────┐
                    │        Load Balancer         │
                    └──────┬──────────┬────────────┘
                           │          │
              ┌────────────┴──┐  ┌────┴────────────┐
              │ Voice Server  │  │ Voice Server     │
              │     #1        │  │     #2           │
              │  rooms: A,B   │  │  rooms: C,D      │
              │  UDP :5000    │  │  UDP :5000       │
              └───────────────┘  └─────────────────┘
```

- each voice server handles some rooms (1 room = 1 active voice channel)
- all users in the same room connect to the same voice server
- need more capacity? just add another voice server container
- Redis keeps track of which room is on which server

### how backend talks to voice service

thru a control WebSocket:

```json
// backend says "this user joining this room"
{ "op": "user_join",  "d": { "room_id": "channel-uuid", "user_id": "...", "ssrc": 12345 } }

// backend says "this user leaving"
{ "op": "user_leave", "d": { "room_id": "channel-uuid", "user_id": "..." } }

// voice service says "nobody in this room anymore, i cleaned it up"
{ "op": "room_closed", "d": { "room_id": "channel-uuid" } }

// voice service says "this user stopped responding, probably disconnected"
{ "op": "user_timeout", "d": { "room_id": "channel-uuid", "user_id": "..." } }
```

---

## 11. the desktop app — what user sees

### UI layout (MVP — simple but functional)

```
┌─────────────────────────────────────────────────────────┐
│  SpeakHub                                    ─  □  ✕   │
├──────┬──────────────┬───────────────────────────────────┤
│      │  # welcome   │                                   │
│  S1  │  🔊 Voice 1  │   [chat messages here]             │
│      │    ├ User A   │                                   │
│  S2  │    └ User B   │   user1: yoo whats up             │
│      │              │   user2: nm u?                     │
│  +   │              │                                   │
│      │              │                                   │
│      │              ├───────────────────────────────────┤
│      │              │  [Type a message...        Send]  │
├──────┴──────────────┴───────────────────────────────────┤
│  🎤 Mute  │  🔇 Deafen  │  📞 Disconnect  │  User Name │
└─────────────────────────────────────────────────────────┘
```

**left bar** = ur servers (S1, S2, etc) + button to create/join new one
**sidebar** = channels in current server + whos in voice
**main area** = chat messages
**bottom bar** = voice controls (mute, deafen, disconnect)
(CAN BE CHANGED LATER BUT THIS IS WHAT WE ARE GOING TO USE FOR NOW)

### how audio flows in the client

```
ur mic → Qt grabs audio → Opus compresses it → UDP sends to voice server
voice server → UDP receives from others → Opus decompresses → plays in ur speakers

someone joins/leaves? → play the sound effect from resources/sounds/
```

---

## 12. Docker + Makefile — running everything

### services in docker-compose

| service | container name | ports | needs |
|---|---|---|---|
| `backend` | `speakhub-backend` | `8000` (HTTP), `8001` (WS) | database, redis |
| `voice` | `speakhub-voice` | `5000/udp`, `5050` (control) | redis |
| `database` | `speakhub-db` | `5432` | — |
| `redis` | `speakhub-redis` | `6379` | — |
| `client` | `speakhub-client` | build only (outputs .exe) | — |

### Makefile commands (same style as VikoAPP)

```makefile
make build          # build all containers
make up             # start everything
make down           # stop everything
make run            # build + start (this is what u use most)
make stop           # same as down
make restart        # stop then start
make clean          # remove containers but keep images
make fclean         # nuke everything (containers + images + volumes)
make re             # nuke + rebuild + start

make build-client   # build the Qt app, puts the .exe in ./build/
make logs           # see whats happening in all services
make logs-backend   # just backend logs
make logs-voice     # just voice service logs
make logs-db        # just database logs
make status         # which services are running

make shell-backend  # get into backend container terminal
make shell-voice    # get into voice container terminal
make shell-db       # open database terminal (psql)
```

### .env file (secrets and config)

```env
#(Fake Just For Better Understanding)

# ports
BACKEND_HTTP_PORT=8000
BACKEND_WS_PORT=8001
VOICE_UDP_PORT=5000
VOICE_CONTROL_PORT=5050
POSTGRES_PORT=5432
REDIS_PORT=6379

# database
POSTGRES_DB=speakhub
POSTGRES_USER=speakhub
POSTGRES_PASSWORD=<put-a-real-password-here>

# auth
JWT_SECRET=<random-secret-key>
JWT_EXPIRY=3600              # 1 hour
JWT_REFRESH_EXPIRY=604800    # 7 days

# email verification
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
SMTP_FROM=noreply@speakhub.app
```

---

## 13. how everything flows — real scenarios

### scenario 1: new user makes their first server

```
1. user opens SpeakHub
2. fills in username, email, password → clicks register
3. gets email with verification link → clicks it
4. now they can login → gets JWT token
5. clicks "+" to create server → types name "My Server"
   → backend auto creates #welcome (text) + Voice 1 (voice)
   → user is now the owner
6. clicks "invite" → gets code like HUB-A3X9
7. sends that code to their friend on whatever (whatsapp, telegram, idk)
```

### scenario 2: friend joins using invite code

```
1. friend registers + verifies email + logs in (same as above)
2. clicks "+" → "join server" → enters HUB-A3X9
3. backend checks the code → its valid → adds friend as member
4. friend now sees "My Server" in their server list
5. clicks on #welcome → can see messages and start chatting
6. everyone already in the server hears "user_join.wav" sound
```

### scenario 3: voice chat session

```
1. user clicks "Voice 1"
2. app sends request to backend "i wanna join this voice channel"
3. backend tells voice service "prepare a room for this user"
4. backend gives client the UDP address + port + their unique ID
5. app starts recording from mic
6. audio path: Mic → compress with Opus → send UDP packets (50 per second)
7. voice server gets packets → sends copies to everyone else in the room
8. other ppls audio arrives → decompress → play thru speakers
9. everyone hears the join sound

user clicks Mute:
  → app stops sending audio
  → tells everyone "im muted now" thru WebSocket
  → mute sound plays

user clicks Deafen:
  → app stops playing incoming audio
  → also mutes automatically (if ur not listening why send audio right)
  → tells everyone

user clicks Disconnect:
  → app stops everything (mic + speakers)
  → tells backend "im leaving"
  → backend tells voice service to remove user
  → everyone else hears the leave sound
```

---

## 14. libraries we need

### backend + voice service
| library | what its for |
|---|---|
| Boost (Beast, Asio, JSON) | HTTP server, WebSocket, async networking, JSON |
| libpqxx | talking to PostgreSQL from C++ |
| hiredis | talking to Redis from C++ |
| libopus | Opus codec (for voice service) |
| argon2 | hashing passwords (way better than bcrypt) |
| OpenSSL | JWT signing + TLS encryption |
| spdlog | logging (so we can see whats happening) |

### client
| library | what its for |
|---|---|
| Qt6 (Core, Widgets, WebSockets, Multimedia, Network) | UI, WebSocket, audio, networking — literally everything |
| libopus | Opus codec |
| nlohmann/json (or Qt's built in JSON) | parsing JSON |

---

## 15. security — how we keep things safe

| thing | how we handle it |
|---|---|
| passwords | Argon2id hashing. we NEVER store actual passwords |
| login tokens | JWT with 1 hour expiry. if someone steals it, it stops working quick |
| refresh tokens | stored in Redis. used to get new JWT without re-logging in. 7 day expiry |
| API traffic | TLS (HTTPS) in production. self-signed cert for dev |
| voice packets | for MVP: identified by SSRC (unique ID). post-MVP: encrypted with DTLS |
| SQL injection | all queries use parameters (prepared statements). never concatenating strings |
| input validation | server checks everything: username length, email format, message size, etc |
| rate limiting | on auth endpoints so nobody can brute force passwords |

---

## 16. whats coming after MVP

we not building these now, but the architecture is ready for all of them:

| phase | what we add |
|---|---|
| **phase 2** | create/delete/rename channels. channel categories. reorder them |
| **phase 3** | roles system (admin, mod, member). permissions per channel |
| **phase 4** | file uploads, image previews, link embeds in chat |
| **phase 5** | voice encryption (DTLS), noise suppression, speaking indicator |
| **phase 6** | screen sharing and webcam |
| **phase 7** | friend list, DMs, user profiles |
| **phase 8** | multiple voice server instances, geographic distribution, push notifs |
| **phase 9** | mobile apps (iOS + Android) |

---

## 17. tldr

we building SpeakHub — a voice + text chat app like Discord but our own.

MVP = create servers, invite friends, text chat, voice chat. thats it. simple but solid.

the important decisions:
- **everything is C++** — Boost.Beast backend + Qt6 desktop app. fast and we got full control
- **voice server is separate** — its its own service so we can scale it independently. load balancer ready from day one
- **database is designed for the future** — generic channels table, roles column in members. when we add features later we dont need to rewrite the database
- **Opus over UDP** — same tech that Discord and TeamSpeak use. best quality at lowest latency
- **Docker + Makefile** — one command to start everything. same setup for everyone on the team

the goal: build it once, build it right. when we go from MVP to full product, we extend — we dont rewrite.

lets go.
