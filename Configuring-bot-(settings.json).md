# Settings.json parameters reference

_Some features contains "enabled" parameters._
## Bot account
`IMPORTANT: Keep "Password" and "Type" fields empty if you using offline account!`
> Username - Email of bot account (If you using offline account enter bot username)

> Password - Password of bot account

> Type - Type of the account (Mojang/Microsoft)

## Server credentials
> IP - Target server ip

> Post - Target server port

> Version - Target server version. Supported versions: `1.8 - 1.18.2 `

## Position
_Where will the bot go after join?_

> X, Y, Z - Target block coordinates

# Utils

## Auto auth
_After joining, the bot will send `/register` and `/login` commands_

> Password - Bot auth password

## Anti AFK
_After joining, the bot will do things to simulate player behaviour_

> Sneak - Bot will be sneak after join

> Jump - Bot will jump all the time

> Hit - Bot will hitting by the hand

> Rotate - Bot will rotate in yaw axis

> Circle walk - Bot will walk circularry in specified radius

## Chat Messages
_Send messages once or cyclically after join_

> Repeat - Enable messages loop

> Repeat delay - Messages send delay (in seconds)

> Messages - Messages list

## Others

> Chat log - Send in console chat messages

> Auto reconnect - Auto reconnect if bot disconnected

> Auto reconnect delay - bot reconnect delay in miliseconds