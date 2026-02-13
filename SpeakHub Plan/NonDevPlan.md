## What is SpeakHub?

SpeakHub is a desktop app where people can talk to each other — like Discord or TeamSpeak.

u open the app, make an account, create a "server" (basically a group), invite ur friends, and then u can:
- **text chat** — type messages and everyone in the group sees them instantly
- **voice chat** — talk with ur mic like a phone call but with multiple ppl at once

thats the core idea. simple. a place where people connect, chat, and talk (Speak Hub)

---

## Why Build This?

Discord exists right? TeamSpeak too. so why make another one?

because we building it **from scratch, our way**. we control everything:
- how it works
- where the data goes
- how it scales
- what features we add

its like the difference between renting an apartment and building ur own house. yeah renting works, but when u build it urself u decide everything.

---

## What Can Users Do? (The First Version)

the first version (we call it "MVP" — basically the minimum working version) lets users do these things:

### 1. Create an Account
- pick a username, enter email, create password
- u get an email to verify its really u
- after that u can log in

### 2. Create a Server
- think of a server like a group chat room on steroids
- when u create one it comes with:
  - a **text channel** called `#welcome` — where ppl type messages
  - a **voice channel** called `Voice 1` — where ppl talk with mic
- ur the owner of this server

### 3. Invite Friends
- u generate an invite code (something like `HUB-A3X9`)
- send that code to ur friend however u want (whatsapp, email, text, whatever)
- they enter the code in their app and boom — they in ur server

### 4. Text Chat
- click on `#welcome` channel
- type messages
- everyone in the server sees them immediately (real time, no refresh needed)
- messages are saved so u can scroll back and see old ones (depends on our servers later we can discuss this)

### 5. Voice Chat
- click on `Voice 1` channel
- ur mic turns on and u can talk
- everyone in the voice channel hears u
- u hear everyone else
- controls:
  - **Mute** — turns off ur mic (u can still hear others)
  - **Deafen** — turns off ur speakers AND mic (full silence mode)
  - **Disconnect** — leave the voice channel

### 6. Sound Effects
- when someone joins a voice channel → u hear a join sound
- when someone leaves → leave sound
- when someone mutes/unmutes → u hear that too
- same idea as Discord's sounds

### 7. Multiple Servers
- u can be in many servers at the same time
- but u can only be in one voice channel at a time (just like Discord)

---

## What Does It Look Like?

```
┌─────────────────────────────────────────────────────────┐
│  SpeakHub                                    ─  □  ✕   │
├──────┬──────────────┬───────────────────────────────────┤
│      │  # welcome   │                                   │
│  S1  │  🔊 Voice 1  │   [chat messages here]             │
│      │    ├ User A   │                                   │
│  S2  │    └ User B   │   Ahmed: yo whats good             │
│      │              │   Sara: hey! just got here          │
│  +   │              │                                   │
│      │              │                                   │
│      │              ├───────────────────────────────────┤
│      │              │  [Type a message...        Send]  │
├──────┴──────────────┴───────────────────────────────────┤
│  🎤 Mute  │  🔇 Deafen  │  📞 Disconnect  │  User Name │
└─────────────────────────────────────────────────────────┘
```

- **left bar**: ur servers. click one to open it. the "+" lets u create or join a new server
- **sidebar**: shows the channels (text and voice). under voice channels u can see who's in there
- **big area**: the chat. messages show up here. type at the bottom to send one
- **bottom bar**: voice controls. mute urself, deafen, or disconnect from voice

its not gonna look super fancy in the first version — the goal is to make it **work**. we make it pretty later.

---

## What We're NOT Building Yet

the first version is focused on the basics. these things come later:

| not yet | why later |
|---|---|
| making custom channels | MVP has just #welcome + Voice 1. custom channels need more UI work |
| screen sharing / video | heavy feature, need to nail voice first |
| admin roles / permissions | first version = everyone is equal in a server |
| sending files / images | just text for now |
| notifications | desktop notifications come later |
| friend lists / DMs | u chat in servers for now, not private messages |
| phone app | desktop only first (Windows). mobile comes way later |

the important thing is: the system is **designed** to support all of this. we just dont build the buttons and features yet. when we do add them later, we dont need to start over.

---

## How It Actually Works (Simple Version)

imagine 3 friends: Arcan, Markik, and Mykolas.

### Step 1: Arcan creates the server
1. Arcan opens SpeakHub, makes an account, verifies his email
2. creates a server called "The Squad"
3. app automatically gives the server a text channel and a voice channel
4. Arcan gets invite code: `HUB-A3X9`
5. Arcan sends the code to Markik and Mykolas on WhatsApp or any other Social platform

### Step 2: Friends join
1. Markik and Mykolas make their accounts and verify email
2. they enter the code `HUB-A3X9` in the app
3. now they can see "The Squad" server
4. everyone hears the join sound when they enter

### Step 3: They chat
- Markik types "hey everyone" in #welcome → Arcan and Mykolas see it instantly
- Mykolas replies "yooo" → everyone sees it
- messages are saved, so if someone joins later they can scroll up and read

### Step 4: They hop on voice
1. Arcan clicks Voice 1 → his mic turns on → others see he's in voice
2. Markik clicks Voice 1 → he can hear Arcan, Arcan can hear him
3. Mykolas joins too → now all 3 can talk like a group call
4. Markik clicks Mute → he can hear but they cant hear him
5. Mykolas clicks Deafen → total silence, he hears nothing and sends nothing
6. Arcan clicks Disconnect → he leaves voice, the other 2 hear the leave sound

thats it. thats the app.

---

### Docker (the magic box)
- all of the above (server, voice server, database, Redis) runs inside "containers"
- think of containers like separate boxes that each run one thing
- benefit: one command starts everything. every developer on the team has the exact same setup. no "it works on my computer but not yours" problems

---

## The Plan Going Forward

### first we build the MVP (this document)
- create/join servers
- text chat
- voice chat with mute/deafen
- invite friends with codes
- event sounds

### then we improve it step by step if improved
1. **more channels** — let users create their own text and voice channels
2. **roles + permissions** — admin, moderator, member. control who can do what
3. **files + images** — send pictures, files, links with previews in chat
4. **better voice** — noise cancellation, voice encryption, "speaking" indicator
5. **video** — screen sharing, webcams
6. **social features** — friend lists, direct messages between 2 people
7. **scale it up** — handle thousands of users at once across multiple servers worldwide
8. **web app** — bring it to Web + creating website
9. **mobile app** — bring it to phones (iOS + Android)

each step builds on the previous one. nothing gets thrown away. the foundation from the MVP carries all the way through.

---

## Quick Summary

**SpeakHub** = a voice and text chat app we building from scratch.

**first version** = create servers, invite friends, chat, voice call. keep it simple, make it work.

**the tech** = built in C++ (fast programming language). desktop app for Windows first. everything runs in Docker containers so the setup is easy and the same for everyone.

**the key thing** = we building it properly from day one. the structure supports all the features we wanna add later. when we go from basic version to full product, we just add on top — we dont rebuild.

thats the plan. simple app, solid foundation, grow from there.
