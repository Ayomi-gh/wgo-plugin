# wgo

wgo (What's Going On) lets you organise personal events from a conversation with Claude. wgo.fyi gives each event one link: guests open it to see the details and reply going, maybe or can't go, with no app or account.

## Use it

Ask Claude to plan something, for example "make an event for my birthday dinner, Saturday 7pm at Dishoom Shoreditch, and give me the link". Claude makes the event and replies with a link to share and an add-to-calendar link. You can also ask it to:

- find a date that works, with a vote your guests answer, then settle it;
- make an event repeat, such as a weekly quiz, and add, move or cancel single dates;
- plan stops along the way, such as drinks before dinner;
- show who's coming, and keep the address for guests you approve;
- ask friends along to a gig or show you're going to;
- invite a co-host;
- send your guests an update, such as running late, which reaches them as a notification;
- move, change or cancel an event, from any later conversation, with a message and link to send the group when it changes.

The first time Claude makes or changes something, wgo asks you to connect it: a one-time approval in your browser, with no account. You can disconnect it any time from [Your events](https://wgo.fyi/me) on wgo.fyi.

## What's included

- The wgo connector, at `https://api.wgo.fyi/mcp`.
- A `plan-event` skill that tells Claude how to use it: time zones, date votes, repeating events, stops, guest lists, approving guests, co-hosts, announcements and confirming before posting or deleting.

## Data

The plugin sends the event details you ask for (title, time, place, stops, description, proposed dates and announcements) to wgo.fyi through `api.wgo.fyi`. Connecting links Claude to the browser you approve it in, so it can see and change the events made through it there. Events are visible to anyone with their link and never listed publicly. The plugin itself stores nothing. See the [wgo privacy policy](https://wgo.fyi/privacy) and [wgo.fyi/agents](https://wgo.fyi/agents).

## Install in Claude Code

```
/plugin marketplace add Ayomi-gh/wgo-plugin
/plugin install wgo@wgo
```
