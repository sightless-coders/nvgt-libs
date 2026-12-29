# Online chat template

The old BGT online chat template, rebuilt on NVGT: the same shape as before (a name, a menu, a
connection, a chat buffer with two channels, a message of the day read from a file on the server,
join and leave sounds, a server information key), with the parts underneath replaced.

What is different from the original:

- **No bgt_compat.** The engine's own `network` object carries the traffic, `show_window` opens the
  window, the string and clipboard functions are the engine's, and the BGT shim is not included at
  all.
- **A password.** Names have accounts. A password is checked with SCRAM-SHA-256, which means it is
  never sent, in clear or hashed, and the accounts file holds nothing that can be replayed as a
  login.
- **Encryption.** Every packet after login is encrypted and signed. The engine's network object
  cannot do this itself; this template does it on the payload. What that does and does not protect
  is set out below, in plain words, because the difference matters.
- **The shared menu module.** `include/dynamic_menu_pro.nvgt` from this repository, not a copy of
  the class inside the game.
- **Cues instead of file names.** The old server told clients which file to play, so a server could
  ask a client to play anything on its disk. It now sends a word ("chat", "join", "leave",
  "welcome") and the client decides what that word plays.

## Running it

You need NVGT 0.90.0-dev or newer. The template lives inside nvgt-libs and includes the menu module
by relative path, so run it from here:

```
nvgt templates/online_chat/server/server.nvgt
nvgt templates/online_chat/client/client.nvgt
```

Start the server first. Then start two clients, or one client on another machine after changing
`SERVER_HOST` in `config.nvgt`. Both programs keep their working directory, so `accounts.dat` and
`motd.svr` are made and read next to wherever you started the server from; run the server from
`server/` unless you pass full paths.

The first client to log in with a name creates that account with the password it was given. The
second time the same name logs in, the same password is required.

Client keys:

| Key | What it does |
| --- | --- |
| slash | say something. Enter sends, escape cancels. |
| comma, period | previous and next line in the buffer; with shift, the top and bottom |
| left bracket, right bracket | previous and next buffer |
| shift C | copy the line you are on |
| shift M | mute or unmute the buffer you are on |
| F1 | server information |
| F2 | the message of the day |
| escape | disconnect and go back to the menu |

A line typed with a leading slash is a command: `/who`, `/motd`, `/serverinfo`, `/me`, `/help`,
`/quit`.

## Making it your own game

`config.nvgt` is the file to edit. It holds the game name, the host and port, the client limit, the
number of channels, whether new accounts are allowed, the password hashing work factor, the two
server file names and every sound path. Everything else is in a module you can leave alone or
replace.

Where to go next, in the order most games want:

1. **Rename it.** `GAME_NAME` in `config.nvgt`.
2. **Point the client at your server.** `SERVER_HOST` and `SERVER_PORT`.
3. **Close registration** once your players have accounts: `ALLOW_NEW_ACCOUNTS = false`.
4. **Add a command.** Client side, add a case to `run_command()` in `client/client.nvgt`. Server
   side, add a branch to `handle_command()` in `server/chat_server.nvgt` and send the answer with
   `send_system()` or `send_chat()`. A command is a word and the rest of the line; nothing is
   escaped, so a chat line can contain any character a player can type.
5. **Add a channel.** Raise `MAX_CHANNELS`, give it a number in `shared/wire.nvgt`, and seal
   messages on it the way the chat channel does. The server already routes by channel.
6. **Replace the chat with game state.** `chat_client.send_chat()` and the `say` command are the
   model: seal a line, send it on a channel, read it back in `handle_packet()`.

Files, in the order they are worth reading:

```
config.nvgt                 everything you might change, in one place
shared/crypto.nvgt          HMAC-SHA256, PBKDF2, and the sealed packet
shared/auth.nvgt            the login exchange, both sides
shared/wire.nvgt            the line format, name rules, the chat line
server/chat_server.nvgt     connections, logins, commands, broadcasts
server/accounts.nvgt        the accounts file
client/chat_client.nvgt     the client's connection and login, with no interface in it
client/client.nvgt          the menu, the keys and the buffers
```

The network code never blocks: `tick()` reads what has arrived, deals with it and returns, so the
main loop keeps its own pace and the interface stays responsive while a slow login is happening.

## How the password is checked

This is SCRAM-SHA-256 (RFC 7677) without channel binding, and PBKDF2-HMAC-SHA256 (RFC 8018) for the
hashing, implemented on top of the engine's `string_hash_sha256` because NVGT has no password
hashing of its own. Both are checked against their published test vectors in
`tests/online_chat_selftest.nvgt`; if either implementation drifts, that test fails.

1. The client sends the name.
2. The server sends the account's salt, its work factor and a fresh 24 byte nonce. For a name it has
   never seen it sends a new salt and says the account will be created.
3. Both sides turn the password into a key with PBKDF2. The client sends a proof built from that key
   and the nonce; the password itself never crosses the network, in any form.
4. The server checks the proof against the two keys it stored, then sends its own proof back, which
   the client checks. That last step is how the client knows it is talking to the server that knows
   the password rather than to something pretending to be it.

The accounts file holds, per account: the name, the salt, the work factor and two derived keys. It
does not hold the password, and it does not hold anything that can be replayed to log in as that
player. Someone who reads it can pretend to be the server to that player, which is a different
problem and is covered below.

The work factor is per account and is stored with it, so you can raise `PBKDF2_ITERATIONS` and old
accounts keep working with the number they were made with. 30000 iterations took about 0.6 of a
second on the machine this was written on.

## What the encryption does, and what it does not

The engine's `network` class carries bytes. It does not encrypt them: it is ENet, with no TLS under
it and no key of its own, so `set_decryption_key` in the old wrapper did nothing unless the script
did the encryption itself, and it never did. There is no flag in NVGT that turns on encryption for
the network object.

So this template encrypts each packet itself, with the key both sides agreed during login:

- AES-256-CBC through `string_aes_encrypt`, with a random 16 byte value in front of every message,
  because the engine derives its initialization vector from the key alone and would otherwise
  encrypt the same sentence to the same bytes every time;
- an HMAC-SHA256 tag over the ciphertext, checked before anything is decrypted, so a packet that was
  altered in flight is thrown away rather than trusted;
- a different key for every session, so a key captured today does not open tomorrow's session.

That is real encryption of the conversation. It is not TLS, and these are the things it does not do:

- **No certificate.** The client cannot know it is talking to your server before it uses the
  password. It can tell afterwards: a server that does not know the password cannot produce the
  final proof, and the client stops there without sending a message. But someone who can intercept
  the very first connection can stand in the middle, let the login happen, and then read everything
  from that point on. The password itself stays secret; the conversation does not. If that matters
  to you, put the whole thing behind a TLS tunnel (WireGuard, an SSH port forward, a TLS proxy) or
  add a server key the client checks against one it already has.
- **No forward secrecy.** One key per session, made from the password. If someone records a session
  and later learns the password, they can decrypt the recording.
- **The registration packet is in the clear.** When a brand new account is created, the client sends
  the two keys to store before any session key exists. An eavesdropper on that one packet gets what
  the accounts file would have given them: the ability to impersonate the server to that player, not
  to log in as them.
- **The accounts file is the crown jewel.** Keep it out of other people's hands. It cannot be used
  to log in as your players, but it can be used to impersonate your server to them.
- **Metadata is visible.** Addresses, packet sizes and timing are not hidden, and a server can be
  flooded like any other.
- **A modified client is still a modified client.** Everything a client says is checked by the
  server, but the client itself belongs to the player.

The one thing the old template got right is kept: the server builds every chat line from its own
list of who is connected, so a player cannot type someone else's name and have it look like them.

## Sound

The template ships without sound files. `SOUNDS_ENABLED = false` in `config.nvgt` runs it silently,
and that is the default state of a fresh copy: every cue is skipped if its file is missing, so it
starts and plays either way. Drop `.ogg` files into `client/sounds/` with the names in `config.nvgt`
(`chat.ogg`, `online.ogg`, `offline.ogg`, `welcome.ogg`, `bufferbeep.ogg`, `menuclick.ogg`,
`menuedge.ogg`, `menuenter.ogg`, `menumusic.ogg`) and the sounds come back with no code change.

One thing to know: a machine with no audio output device cannot run the client at all, because
NVGT's menu module creates a sound object as soon as it runs and the engine throws when there is no
device. The client asks for a sound object before it starts the menu and, if that fails, says so and
exits instead of dying with an engine exception. A server needs no audio device.

## Tests

Two headless scripts, both run with the NVGT you built the template with:

```
nvgt templates/online_chat/tests/online_chat_selftest.nvgt
nvgt templates/online_chat/tests/online_chat_loopback.nvgt
```

`online_chat_selftest.nvgt` checks the security code against published vectors: SHA-256 of "abc",
HMAC-SHA256 test cases 1 to 3 from RFC 4231, and PBKDF2-HMAC-SHA256 with 1, 2 and 4096 iterations
plus a 40 byte key. It also checks that a sealed packet opens, that a different key cannot open it,
that the same message sealed twice gives different packets, that a changed or truncated packet is
rejected, and it walks the whole login exchange both ways, including a wrong password, a proof
offered for a different name, and a new account that is created and then logged into again.

`online_chat_loopback.nvgt` starts the real server and real clients in one process and talks to them
over 127.0.0.1: two logins, an account created on disk, a chat message delivered, an action
delivered, a wrong password refused, a duplicate name refused, join and leave messages, server
information, and a check that the accounts file holds no password.

What these cannot check is anything that needs a screen reader, a speaker, a real keyboard or two
machines: how the menu sounds and speaks, whether the buffer navigation feels right, whether a
client on your network can reach a server on another one, and whether the latency over the internet
is tolerable. Those need you, a server and two machines.

## Credit

The original template this was rebuilt from is the old BGT online chat: client and server, a chat
buffer with two channels, a message of the day, join and leave sounds. Its network wrapper was
**Amir Ramezani's** `net` class, which sat on BGT's network object; it is not used here, because
NVGT's own `network` object does the same job directly.

The menu is `include/dynamic_menu_pro.nvgt` from this repository, which is the M Pro 2.8 class these
games carried, with its bugs fixed and its blocking fade replaced.
