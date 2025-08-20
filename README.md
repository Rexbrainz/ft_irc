
<h1>The Project is an IRC Server that works with irssi as its reference client</h1>

Done by <strong>@Rexbrainz</strong>, <strong>@Thopterek</strong>, and <strong>@cuhlig</strong>.

<h2>Following rules required in 42 school with sweet additions from us</h2>

We also made a bonus that uses the DCC protocol used by irssi, allowing bot to transfer chosen files and act as client.

Following the IRC protocol, we were able to create our IRC server, which handles the following:

Handles multiple connections at the same time, without blocking sockets

Handles various IRC commands per the subject and bonus
* PASS / USER / NICK: to register the user with all of the informations
* PRIVMSG: allowing for private message and group chats
* Operations related to channels and its operators:
  * JOIN: allowing to create (first person) or join existing channel
  * INVITE: inviting another user to channel
  * TOPIC: changing the channel descritption
  * KICK: ban a connected client from a channel
  * MODE, with varius sub modes setting (prefix +) and removing them (prefix -):
     * i: channels is set to invite only
     * t: allowing non operators to change topic
     * k: using the password to join the channel
     * o: give operator privilage to another user (usage of MODE)
     * l: limiting the number of clients on channel
* Bot that handles the file transfer and gets all needed information for DCC
* Setting up environment through docker with irssi for ease of use.

<h5>Makefile instructions</h5>

* make: to compile the server
  * ./ircserv <em>port-number-to-be-used-by-server</em> <em>server-password-required-to-connect</em>
* make bot: to compile the bot
  * ./ircbot, and then go through shown instructions to set it up:
      * choosing the name for the bot and channel he will create
      * file to transfer or txt file which content you want to receive in private message
      * description that will help understand to other users what they receive
* make irssi-docker: to start the docker with installed irssi
  * make new-term: using running docker to create new terminals with irssi
* make clean-docker / make fcleanbot / make fclean: to cleanup after use

<h6>Used reference</h6>

[RFC 2813, talking about the IRC server protocol](https://datatracker.ietf.org/doc/html/rfc2813)

[RFC 2812, describing the IRC client protocol](https://www.rfc-editor.org/rfc/rfc2812.html)

[More modern take on client protocol, with some proper updates](https://modern.ircdocs.horse/)

If you would like to make this project or similiar choose your reference client wisely.

If you are going to choose the irssi [go for the source code, and good luck!](https://github.com/irssi/irssi)
