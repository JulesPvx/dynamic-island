A script shows its own content in the island. In More plugins, write one from an example, or import a
`.lua` file. An imported file does not run before the user has seen what it asks for, and it has to be
allowed again if it changes. A file with the `@name` of an installed script updates it and keeps its settings. In the editor, the question comes back only when `@access` changes.

The editor checks the code while you type. Below it are the preview and the log, with the errors and what the script
sends to `print`.

```lua
-- @name Battery
-- @author Camille
-- @description Shows the battery level
-- @access battery

island.on("battery", function(battery)
	island.show{
		icon = "battery",
		title = battery.charging and "Charging" or "Battery",
		text = battery.level .. " %",
		progress = battery.level / 100
	}
end)
```

The comments at the top are read without running the script: `@name`, `@author`, `@description`, `@version` and
`@access`.

## Icon

`@icon` gives the plugin its icon, as an SVG. It can go on in the next comments, up to `</svg>`:

```lua
-- @name Tea
-- @icon <svg viewBox="0 0 24 24">
--   <path d="M4 5h13v3h1a3 3 0 0 1 0 6h-1a4 4 0 0 1-4 4H8a4 4 0 0 1-4-4z"/>
-- </svg>
```

`icon` in `getConfig` does the same, with `icon = [[<svg ...>...</svg>]]`, but is only known once the script has run.

The app draws the icon in one color, that of its place, so what is meant to be seen through must be a hole and not a white
shape. It reads `path`, `rect`, `circle`, `ellipse`, `line`, `polyline`, `polygon` and `g`, with their fill, stroke, opacity
and `transform`. It does not read texts, images, masks, clips, `use` or a `<style>` sheet, and takes at most 16 KB. When
it cannot draw the icon, the plugin keeps the usual one and the log says so.

## Official plugins

More plugins also installs scripts of the public repository
[dynamic-island-plugins](https://github.com/JulesPvx/dynamic-island-plugins). What is merged there is what the developer
checked. Its workflow then writes `index.json` on the branch `catalog`, with the commit and the SHA-256 of each script, and
the app refuses any other content. An update that asks for no more access than before is installed without a question.
`-- @api 2` hides a version from the apps with an older `island.api`.

## Commands

| Command | Does |
| --- | --- |
| `island.show{ ... }` | Shows this content until the next one |
| `island.hide()` | Shows nothing |
| `island.expand()`, `island.collapse()` | Opens or closes the island, only while this script is the one in front |
| `island.on(event, callback)` | Calls back at an event: `"battery"`, `"notification"`, `"notificationRemoved"`, or the name of an Android event |
| `island.every(seconds, callback)` | Calls now, then again and again |
| `island.after(seconds, callback)` | Calls once, later |

`island.show` takes `icon`, `color`, `title`, `subtitle`, `text` (short, for the small island), `progress` (0 to 1)
and `buttons`. The island does the layout. To draw a part yourself, give `compactStart`, `compactEnd` or `expanded`,
see [Content](#content).

```lua
island.show{
	icon = "timer", title = "Tea", text = "3 min",
	buttons = { { text = "Stop", icon = "stop", onClick = function() island.hide() end } }
}
```

## Behavior

These go in the content, next to `title` or `expanded`, in `island.show` and in what `onUpdate` returns:

| Key | Does |
| --- | --- |
| `autoExpand = true` | Opens the island for a new alert |
| `alertId` | A text or a number: another one is a new alert |
| `duration` | Seconds before the content goes away by itself. Only in `island.show` |
| `onSwipeLeft`, `onSwipeRight`, `onLongPress` | Functions for these gestures, on the closed and on the open island |
| `swipeLeftIcon`, `swipeRightIcon` | Names of icons, shown behind the content during a swipe that has a function |
| `bubble` | An element for the small bubble next to the island, instead of `compactStart`. Its size does not change |
| `prefersBubble = true` | Leaves the island to another activity when there is one, and goes in the bubble |
| `showInFullscreen = true` | Stays visible over full-screen apps and while the island is paused. Needs `@access fullscreen` |

**An alert opens the island once.** It is new when `autoExpand` was not in the content just before, also after
`island.hide()` or `nil`, or when `alertId` changes. So a script can update its content every second: an island that
the user closed stays closed until the next alert. An alert behind another activity, or in full screen, waits until it
is in front. It needs something to open: `expanded`, that `island.show` makes itself.

```lua
island.show{
	icon = "bus", title = "Bus 4 is coming", autoExpand = true, alertId = "bus 4", duration = 10,
	swipeLeftIcon = "close", onSwipeLeft = function() island.hide() end
}
```

`duration` counts from the last `island.show`. The content does not go away while the user has the island open or
touches it, and has its full time again afterwards. An island opened by the script still closes by itself, until the
user touches it. The time stops while the island is hidden.

`island.expand()` and `island.collapse()` come after the content, and do nothing without any.

## Access

Say what the script uses in the comments at its top, before any code. The user sees exactly that list, and what is
not in it does not exist for the script.

| `-- @access` | Gives |
| --- | --- |
| `none` | Only shows content |
| `battery` | `island.on("battery", ...)` and `bridge.battery()`, with `level` and `charging` |
| `network:api.example.com` | `bridge.httpGet(url)`, `bridge.http{ ... }` and images from that site, with `https` |
| `network` | The same from any site |
| `broadcast:com.example.EVENT` | `island.on(action, callback)` for that event |
| `notifications:com.example.app` | The [notifications](#notifications) of that app: `island.on("notification", ...)`, `island.on("notificationRemoved", ...)` and `bridge.notifications()` |
| `notifications` | The same for all apps |
| `notifications.act:com.example.app` | Acting on them: `bridge.dismissNotification`, `bridge.openNotification` and `bridge.notificationAction` |
| `notifications.act` | The same for all apps |
| `location` | The precise [location](#location) of the phone: `bridge.location()` |
| `fullscreen` | `showInFullscreen` in the content |
| `full` | Everything below |

Separate several of them with commas or spaces, on one or more lines. With a word that the installed version does not
know, the script does not run.

**Without `@access`, a script has full access**, as before: `luajava` (all the classes of Android and of the island),
`context`, `runOnUI(callback)`, `io`, `os`, `load` and `require`. Nothing limits what it does: the user must trust
who wrote it.

`bridge.httpGet(url)` returns the text of a page, or `nil`. For more, `bridge.http` takes `url`, `method`, `headers`
and `body`, and returns the `status` and the `body` of the answer, or `nil` without an answer:

```lua
local answer = bridge.http{
	url = "https://api.example.com/items", method = "POST",
	headers = { Authorization = "Bearer " .. settings.key }, body = "name=Tea"
}
if answer and answer.status == 200 then print(answer.body) end
```

`bridge.isScreenOn()` is `false` while the phone sleeps, also with the always-on display. Use the network much less then:

```lua
if bridge.isScreenOn() or os.time() >= lastRead + 300 then read() end
```

With limited access, the callback of an event receives a table with `action` and the texts, numbers and booleans of
the event. With full access, it receives the `Intent`. The sender of an event that is not from Android is unknown.

## Notifications

```lua
-- @access notifications:com.example.chat, notifications.act:com.example.chat
island.on("notification", function(n)
	island.show{
		icon = "star", title = n.title, text = n.text,
		buttons = { { text = "Dismiss", onClick = function() bridge.dismissNotification(n.key) end } }
	}
end)
island.on("notificationRemoved", function(n) island.hide() end)
```

`"notification"` is called for each new notification and each of its changes, with this table. `bridge.notifications()`
returns a list of them for those already there, empty while Android has not given access yet.

| Field | Value |
| --- | --- |
| `key` | Its identity: the same after a change |
| `app`, `appName` | The package and the name of its app |
| `title`, `text`, `subText` | Its texts, `nil` when missing |
| `time` | When it was posted, in seconds like `os.time()` |
| `ongoing` | Whether it stays, like a download |
| `summary` | Whether it only sums up a group of others |
| `progress` | From 0 to 1, `nil` without one |
| `actions` | Its buttons: tables with a `title`, and `reply` when the button takes a text |

`"notificationRemoved"` receives only `key` and `app`. When Android connects, the notifications already there also
arrive as `"notification"`. When a lot changes at once, a script only gets the last state of each notification.

| Command | Does |
| --- | --- |
| `bridge.dismissNotification(key)` | Removes it. Not while the phone is locked, nor for one that stays |
| `bridge.openNotification(key)` | Opens it, like a tap |
| `bridge.notificationAction(key, index, replyText)` | Presses a button by its position in `actions`. `replyText` is needed for a button with `reply`, and refused for the others |

They return `true` when it is done, and `false` when it is not possible. Without the access of its app, it is an error.

The user is asked for the notification access of Android when the script is turned on. The notifications of Dynamic
Island itself are never given. If the lock screen of the phone hides private notifications, it hides the content of a
script with `notifications` too. With full access, notifications are only given if the user already allowed them; add
`notifications` next to `full` to ask.

## Location

```lua
-- @access location
island.every(10, function()
	local place, reason = bridge.location()
	if not place then return island.hide() end
	island.show{ icon = "location_on", title = place.latitude .. ", " .. place.longitude }
end)
```

`bridge.location()` answers at once, with `latitude` and `longitude` in degrees, `accuracy` in meters (`nil` when
unknown) and `time`, in seconds like `os.time()`. Without a location it returns `nil` and the reason:

| Reason | Means |
| --- | --- |
| `"permission"` | The user has not allowed it |
| `"off"` | The location of the phone is turned off |
| `"unknown"` | No location for now, or only one of more than 10 minutes: try again a few seconds later |

- Call it again to follow the user. It gives the last known place, and asks Android for a new one when that is older than
  a minute: at most once a minute for all scripts, or every 5 minutes while the phone stays in place, and only while the
  screen is on. The GPS is only used when the rest is not precise enough, at most every 5 minutes.
- Far from where the script is useful, call it less often: the user needs time to get there.
- Look at `accuracy`: a user who only allows the approximate location gives one of about 2,000 meters.
- The user is asked for the permission of Android when the script is turned on. The script also runs without it.
- On Android 10, there is only a location while Dynamic Island itself is open.
- With network access too, the user sees a warning before the script runs. With full access, the location is only given
  if the user already allowed it; add `location` next to `full` to ask.

## JSON

`json.decode(text)` returns the value of a JSON text, and `json.encode(value)` writes one. Both are there for all
scripts. A bad text is an error with its line and column: use `pcall(json.decode, text)` for what comes from a site.

- `null` in an object is like a missing field: `nil`. In a list it is `json.null`, an empty table, so that what follows
  it stays in place. `json.encode` writes `json.null` as `null`.
- A table is a list without holes, or has only texts as keys. An empty table is written `[]`.
- Up to 2 MB, 200,000 values and 64 levels.

## Storage

What a script keeps after a restart. It is there for all scripts, and no other script sees it.

| Command | Does |
| --- | --- |
| `storage.get(key, default)` | Returns the value, or `default` without one |
| `storage.set(key, value)` | Keeps a text, a number, a boolean, or a table that JSON can hold. `nil` removes it |
| `storage.remove(key)` | Removes it |

Up to 64 KB for a script. `storage.get` returns a copy: after a change in a table, set it again. The values stay when
the script is updated, and go when it is deleted or when a script with another `@name` takes its file. They are not in
the backup of the settings. A script with `notifications`, `location` or `full` has values of its own: when an update
adds or drops that access, it starts from nothing, so that it cannot send later what it kept from there.

## Functions of a script

The other way to write a script, needed only for `settings`, the preview and to follow the island. All are optional,
and a script with `onUpdate` should not use `island.show`: the next update replaces it.

| Function | Called |
| --- | --- |
| `getConfig()` | Once at the start: `name`, `author`, `description`, `version`, `icon`, `priority`, `settings` |
| `onUpdate()` | Every `updateInterval` milliseconds (1000 by default), and after an event or a button. Returns the content, or `nil` to show nothing |
| `getTestActivities()` | For the preview in the settings: a table of contents by name |
| `onResume()`, `onPause()` | When the island shows or leaves the script |
| `onExpanded()`, `onCollapsed()` | When the island opens or closes on this script |
| `onHidden()`, `onShown()` | When a full-screen app or a pause hides the island, and when it is back |

`settings` holds the values that the user chose for the `settings` of `getConfig`. Each of these has a `key`, a `type`,
a `label` and a `default`:

| Type | In the settings screen | Value |
| --- | --- | --- |
| `string` | A text field | A text |
| `boolean` | A switch | `true` or `false` |
| `number` | A field, or a slider with `min`, `max`, `step` and `unit` | A number |
| `choice` | A list with one choice, searchable when it is long | A text |
| `choices` | The same with several choices | A table of texts |
| `hours` | Times of the day | A table of texts like `"07:30-09:00"` |

`options` gives the choices: texts, or tables with `value` and `label`. It can also be a function that returns them,
called again after each change, for choices that depend on another setting. `placeholder` is shown while nothing is
chosen.

```lua
{ key = "city", type = "choice", label = "City", options = { "Laval", "Lyon" }, default = "Laval" },
{ key = "lines", type = "choices", label = "Lines", options = function() return linesOf(settings.city) end, placeholder = "All" }
```

## Content

`compactStart`, `compactEnd` and `expanded` each take an element, or just a text. The types are `row`, `column`,
`box`, `text`, `icon`, `image`, `spacer`, `slider`, `progress`, `button`, `ring`, `timer` and `input`. `onClick` is a function, or the name of
one, called with `arg`. `onLongClick` is the same for a long press on the element.

The closed island leaves a margin before `compactStart`: as much as above and below a badge or an icon, and 12 before a
text. Your own `padding` counts in it, it is not added.

The open island leaves a margin of 16 around `expanded`. `margin`, next to `expanded`, changes it: with `margin = 0`,
your backgrounds go to the edge of the island, which cuts them at its round corners. Give `expanded` itself a `background`:
it then also fills the space that the user leaves at the top for the camera.

Every element takes `size`, or `width` and `height`, and `padding`. For its look, it also takes `background` with a
`corner` radius, and then `padding`, or `paddingX` and `paddingY`, is inside the background. In a `row`, an element with
`flex = true` takes the space that is left, and the open island then takes the full width. With numbers, `flex = 2` takes
twice the space of `flex = 1`.

Colors are `"#RRGGBB"`, or names that follow the theme of the island: `red`, `green`, `blue`, `yellow`, `gray`, `muted`
for less important texts, `card` for backgrounds, and `white` for the normal color of texts.

| Element | Takes |
| --- | --- |
| All | `opacity` (0 to 1), `rotate`, `scale`, `border` (its width) with `borderColor`, and `background` with one color, or several for a gradient: `{ "red", "blue" }` |
| `text` | `text`, `textSize`, `color`, `lines`, `bold` or `weight` (100 to 900), `italic`, `textAlign` (`start`, `center`, `end`) |
| `box` | `children`, and `align`: `top`, `bottom`, `start`, `end`, or two of them like `"bottom end"` |
| `icon` | `icon`, `color`. All the [Material Icons](https://fonts.google.com/icons?icon.set=Material+Icons) by their name, like `directions_bus`, and short names: `play`, `music`, `bus`, `battery`, `flashlight` |
| `image` | `url`, a site or the image itself as `"data:image/png;base64,..."` (256 KB for all of them), or `app = "com.example"` for the icon of an installed app |
| `progress` | `value` (0 to 1), `color`, `track` (the color of the rest) |
| `ring` | The same, `thickness`, and `children` in its center |
| `timer` | `to` or `from`, and the same as `text`. See [Time](#time) |
| `input` | `placeholder`, and `onSubmit`, called with the text (500 characters at most). Only in the open island |

A value of the wrong type is ignored, and `condition and element or nil` can be used in `children`.

### Time

These follow the time by themselves: the script shows them once. Times are in seconds, like `os.time()`.

```lua
local ready = os.time() + 180
island.show{
	icon = "coffee", title = "Tea",
	compactEnd = { type = "timer", to = ready, done = "Ready" },
	expanded = { type = "ring", size = 96, from = os.time(), to = ready, reverse = true, children = {
		{ type = "timer", to = ready, format = "{m}:{ss}", textSize = 24 }
	} }
}
```

- `timer` counts down to `to`, or up from `from`. `done` is its text at the end.
- `format` takes `{d}`, `{h}`, `{m}` and `{s}`, or `{mm}` for two digits, with any text around: `"in {m} min"`.
- `ring` and `progress` fill between `from` and `to`, or empty with `reverse = true`.

### Long lists

`scroll` on a `column` of the open island is the height that it takes at most, like `scroll = 300`. The rest is reached
with the finger, and fades at the edge. An element inside with `focus = true` comes into sight, also when it grows.

`island.api` is `2` in an app that knows `scroll`, `margin`, `view`, `enter`, `exit`, `move`, `loop` and `onLongClick`, and
`nil` in an older one, where a long list takes its whole height.

### Animations

Nothing moves unless asked, or when the user turned the animations off.

- `animate = true` makes the changes of value, color and size of an element smooth. A text, an icon or an image that
  changes fades, or takes `animate = "slide"` or `"scale"`.
  `animate` also makes `opacity`, `rotate` (in degrees) and `scale` (1 by default) smooth.
- An element with the same `id` in the closed and the open island moves from one to the other. An `id` can be used once
  in each. In a list that changes, it also tells which element is which.
- `enter` and `exit` are for an element with an `id` that comes in the `children` of another, or that leaves them. Alone,
  `enter` does both. Nothing enters when the island opens, only what comes later.
- `move = true` makes an element go to its new place and size when others come, leave or change.
- `loop` never stops: `"pulse"`, `"blink"`, `"spin"` or `"bounce"`. Keep it for what is worth looking at.

`enter`, `exit` and `viewAnimation` take `"fade"`, `"scale"`, `"slide up"`, `"slide down"`, `"slide left"`,
`"slide right"` or `"none"`, and the first two also take `"expand"`, which makes room little by little. `animate` takes
the same ones, without `"expand"`. A slide says where things go: with `"slide left"`, the new one comes from the right.

An open island that has several screens gives a name to each with `view`, next to `expanded`. When it changes, one takes
the place of the other as `viewAnimation` says, and an element with the same `id` in both moves from one to the other:

```lua
local function list()
	island.show{
		compactStart = { type = "icon", icon = "album" }, view = "list", viewAnimation = "slide right",
		expanded = { type = "row", onClick = "details", children = {
			{ type = "icon", icon = "album", id = "cover", size = 40 }, { type = "text", text = "Discovery", id = "title" }
		} }
	}
end

function details()
	island.show{
		compactStart = { type = "icon", icon = "album" }, view = "details", viewAnimation = "slide left",
		expanded = { type = "column", onClick = list, children = {
			{ type = "icon", icon = "album", id = "cover", size = 120 },
			{ type = "text", text = "Discovery", id = "title", textSize = 24 }, "Daft Punk, 2001"
		} }
	}
end
```

With an app that does not know them yet, these are ignored: the content just changes at once.

## When something goes wrong

- An error in `onUpdate` shows in the island. The last error, also of a button or an event, shows under the script in
  the list, with its line.
- Each script has its own thread, so waiting for the network blocks nothing else.
- A call that never ends is stopped, after about one second of work. Waiting for the network does not count.
- Turning a script off and on starts it again from nothing.
