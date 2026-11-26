# wgo

wgo (What's Going On) lets you organise personal events from a conversation with Claude. wgo.fyi gives each event one link: guests open it to see the details and reply going, maybe or can't go, with no app or account.

## Use it

Ask Claude to plan something, for example "make an event for my birthday dinner, Saturday 7pm at Dishoom Shoreditch, and give me the link". Claude makes the event and replies with a link to share and an add-to-calendar link. You can also ask it to:

- find a date that works, with a poll your guests vote on;
- show who's coming;
- move, change or cancel an event, from any later conversation.

The first time Claude makes or changes something, wgo asks you to connect it: a one-time approval in your browser, with no account. You can disconnect it any time from [Your events](https://wgo.fyi/me) on wgo.fyi.

## What's included

- The wgo connector, at `https://api.wgo.fyi/mcp`.
- A `plan-event` skill that tells Claude how to use it: time zones, polls, guest lists and confirming before deleting.

## Data

The plugin sends the event details you ask for (title, time, place, description and proposed poll times) to wgo.fyi through `api.wgo.fyi`. Connecting links Claude to the browser you approve it in, so it can see and change the events made through it there. Events are visible to anyone with their link and never listed publicly. The plugin itself stores nothing. See the [wgo privacy policy](https://wgo.fyi/privacy) and [wgo.fyi/agents](https://wgo.fyi/agents).

## Install in Claude Code

```
/plugin marketplace add Ayomi-gh/wgo-plugin
/plugin install wgo@wgo
```
