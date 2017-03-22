# Milestones

I'm not going to organize this in a classical "sprint" fashion, because I don't know how much time I'll spend on this,
so scheduling sprints seems counterproductive. Trying to eat the elephant all at once also seems dumb.

## 0: Foundation

Get the framework up and running. It doesn't do anything in particular, but it actually runs. The server is built with
Scala and the Play framework. The client is built with Typescript and React.



## 1: Zero players

The server presents a single game board through an API. The game has the correct starting position for a game, but it's
not possible to make any moves.

The client asks for the game state from the server, and displays it as a board. It doesn't need to accept any user
input, beyond accessing the main page, but if there are multiple possible boards, to exercise the board display, that
would be a bonus.



## 2: One player, one game

The single game presented by the server can now accept moves. We don't care who makes them, but alternating players is
enforced. Think of it as a game-playing scratch pad. There's no reason you couldn't have multiple people poking at it,
and even playing a game, but there would be no way to prevent one person from making multiple moves in a row for both
players.

Rules are validated, and only legal moves are allowed. Validation happens on both the client and server. (Client is
good, but not sufficient; never trust the input.)

Check, checkmate, and draws are detected and enforced.

This means maintaining some amount of state on the server; persistent state would be nice, but something that lives only
as long as the server would be fine.


## 3: One player, multiple games

It still a "game-play scratch pad," only with multiple games and persistent state. From a functionality standpoint, it's
kind of a dumb milestone, but the point is to take a shot at focusing on the persistence/database layer, without having
to worry about anything else.

I'll need some sort of UI for listing the games. It's probably just a list of the available games ... does this mean
that game have a name, or title? I don't have mutiple players, so there's nothing inherent to the game to differentiate
them. This is an interim state, so maybe I don't care.

That said, this might also be a point where I want to start thinking really seriously about deployment.


## 4: Multiple players

At this point, games are between specific players, and only the correct person can make a move.

This is going to be a pretty complicated milestone, if only because it also includes all of the signup and login stuff,
which is probably more involved than the actual gameplay-related logic. (That really boils down to, "Are you the person
allowed to make the next move? If not, go away.")

I'm not going to have any notion of "private" games -- anyone can see a game in progress, but only the person whose
turn it is can affect the game.