# Online chat template

The old BGT online chat template, rebuilt on NVGT: the same shape as before (a name, a menu, a
connection, a chat buffer with two channels, a message of the day read from a file on the server,
join and leave sounds, a server information key), with the parts underneath replaced. It requires
an engine with the `password_*` functions. `blinddevs/nvgt` `main` at `c7d6ed58` or later has them;
plain upstream 0.90.0-dev does not, so the template will not compile against it.

What is different from the original:

- **No bgt_compat.** The engine's own `network` object carries the traffic, `show_window` opens the
  window, the string and clipboard functions are the engine's, and the BGT shim is not included at
  all.
- **A password.** Names have accounts. A password is checked with SCRAM-SHA-256 over Argon2id, the
  engine's own password hashing, which means it is never sent, in clear or hashed, and the accounts
  file holds nothing that can be replayed as a login.
- **Encryption.** Every packet after login is encrypted and signed. The engine's network object
  cannot do this itself; this template does it on the payload. What that does and does not protect
  is set out below, in plain words, because the difference matters.
- **The shared menu module.** `include/dynamic_menu_pro.nvgt` from this repository, not a copy of
  the class inside the game.
- **Cues instead of file names.** The old server told clients which file to play, so a server could
  ask a client to play anything on its disk. It now sends a word ("chat", "join", "leave",
  "welcome") and the client decides what that word plays.

## Running it

You need an NVGT that has the `password_*` functions: blinddevs/nvgt `main` at `c7d6ed58` or newer.
The released 0.90.0-dev build of 15 December 2026 does **not** have them, and the template will not
compile against it. Build the engine from that branch, or wait for a release that carries it. Run both programs from the
`templates/online_chat/` directory, because sounds and the accounts file are found relative to where
you start them:

```
nvgt server/server.nvgt
nvgt client/client.nvgt
```

Nothing else has to be installed. The menu module this uses (`dynamic_menu_pro`, the class these
games carried as `m_pro.nvgt`) is in `include/` so the template builds on its own; it is the copy
from sightless-coders/nvgt-libs, MIT, and you can replace it with a newer one without touching
anything else.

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
include/dynamic_menu_pro.nvgt  the menu, from sightless-coders/nvgt-libs
shared/crypto.nvgt          HMAC-SHA256 and the sealed packet
shared/password.nvgt        the engine's Argon2id calls, base64, and the stored hash format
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

Two published schemes, nothing invented. The password is turned into 32 bytes by **Argon2id**
(RFC 9106) through the engine's `password_derive`, and those 32 bytes are the input to
**SCRAM-SHA-256** (RFC 7677) without channel binding, which is unchanged: ClientKey, ServerKey,
StoredKey, the proofs and the session key are exactly what the RFC says.

Argon2id is the part that matters for a stolen accounts file. It is memory hard, so guessing is
expensive in a way a plain hash such as SHA-256 can never be, and every hash carries a fresh salt
and the cost it was made with.

1. The client sends the name.
2. The server looks the name up and reads the salt and the three cost numbers out of the hash it has
   stored, and sends them with a fresh 24 byte nonce. For a name it has never seen it invents a salt,
   names the cost from `config.nvgt`, and says the account will be created.
3. The client derives the 32 bytes with `password_derive` on exactly the salt and cost it was given,
   and sends a proof built from them. The password never crosses the network, in any form, and the
   derived bytes are never stored anywhere.
4. The server checks the proof, then sends its own proof back, which the client checks. That last
   step is how the client knows it is talking to the server that knows the password rather than to
   something pretending to be it.
5. For a new name the client also sends the hash to store, made with `password_hash` at the cost the
   server named. The account is written only after that player has proved they know the password it
   came from, so a registration that stops half way leaves nothing behind.

The accounts file holds, per account, one line: the name and that one hash string, which is what
`password_hash` returns and what `password_verify` reads. There is no password in it and nothing that
can be replayed to log in as that player. Someone who reads it can pretend to be the server to that
player, which is a different problem and is covered below.

**Raising the cost does not lock anyone out.** The cost lives inside each stored hash, so the server
always challenges with the cost that account was made at. When a player logs in with a hash cheaper
than `config.nvgt` now asks for, the server asks for a fresh one after the login and replaces the
record. That is the only moment it can be done, because only the client still has the password. It
happens once, silently, and the player sees nothing.

`tests/online_chat_selftest.nvgt` checks that a hash verifies with the right password and not a wrong
one, that `password_derive` is deterministic and changes with the salt and the cost, that the stored
string parses back into the parts it was made from, and that the whole exchange works from a stored
hash and nothing else. The Argon2id implementation itself is the engine's, covered by its own case
suite.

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
  the hash to store before any session key exists. An eavesdropper on that one packet gets what the
  accounts file would have given them: the ability to impersonate the server to that player, not to
  log in as them.
- **The accounts file is the crown jewel.** Keep it out of other people's hands. It cannot be used
  to log in as your players, but it can be used to impersonate your server to them.
- **Metadata is visible.** Addresses, packet sizes and timing are not hidden, and a server can be
  flooded like any other.
- **A modified client is still a modified client.** Everything a client says is checked by the
  server, but the client itself belongs to the player.

The one thing the old template got right is kept: the server builds every chat line from its own
list of who is connected, so a player cannot type someone else's name and have it look like them.

## Sound

The nine cue files the original template shipped are in `client/sounds/`: `chat.ogg`,
`online.ogg`, `offline.ogg`, `welcome.ogg`, `bufferbeep.ogg`, `menuclick.ogg`, `menuedge.ogg`,
`menuenter.ogg` and `menumusic.ogg`. They are the same files, kept so the template sounds like the
one it replaces. Replace them with your own or change the paths in `config.nvgt`.

`SOUNDS_ENABLED = false` runs it silently, and every cue is skipped if its file is missing, so the
template starts either way.

One thing to know: a machine with no audio output device cannot run the client at all, because
NVGT's menu module creates a sound object as soon as it runs and the engine throws when there is no
device. The client asks for a sound object before it starts the menu and, if that fails, says so and
exits instead of dying with an engine exception. A server needs no audio device.

## Tests

The selftest and loopback files are kept for the fork engine. They require an NVGT build with the
`password_*` functions; `blinddevs/nvgt` `main` at `c7d6ed58` or later has them. For now, run these
tests manually against a build of that engine using the commands below. CI for these tests is not
wired up yet.

Two headless scripts, both run with the NVGT you built the template with:

```
nvgt tests/online_chat_selftest.nvgt
nvgt tests/online_chat_loopback.nvgt
```

`online_chat_selftest.nvgt` runs 83 checks. Against published vectors: SHA-256 of "abc", HMAC-SHA256
cases 1 to 3 from RFC 4231, and base64 from RFC 4648. Against the engine: that a hash verifies with
the right password and not a wrong one, that `password_derive` is deterministic and changes with the
salt and the cost, that a stored hash parses back into the salt, cost and tag it was made from, and
that a hash made at a cheaper cost is flagged for a rehash. Then the sealed packet checks, and the
whole login exchange both ways, including a wrong password, a proof offered for a different name, a
new account that is created and logged into again, and the rehash upgrade.

`online_chat_loopback.nvgt` starts the real server and real clients in one process and talks to them
over 127.0.0.1: 29 checks, two logins, an account created on disk, a chat message delivered, an
action delivered, a wrong password refused, a duplicate name refused, join and leave messages, server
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

The menu is `include/dynamic_menu_pro.nvgt`, the M Pro 2.8 class these games carried, with its bugs
fixed and its blocking fade replaced. It is the copy from sightless-coders/nvgt-libs (MIT).

