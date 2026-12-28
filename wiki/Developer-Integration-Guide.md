Your Android app can show its own content, notifications, timers and recordings in the island. There are two ways:

| | Who allows it | Use it for |
| --- | --- | --- |
| **Connected app** (recommended) | The user, once, in a dialog | Any app |
| **Broadcast** | The user, with **Integrations > Allow any app**, off by default | Tasker, adb, quick tests |

Both take the same actions and the same extras. Music needs neither: the island reads the media session of your app.

## Connect your app

Declare the island in your manifest, or Android 11 and later hides it from your app:

```xml
<queries>
    <provider android:authorities="fr.julespvx.dynamicisland.trusted" />
</queries>
```

Ask the user once, when they turn on the feature in your app. Start the activity **for a result**: that is how Android tells who asks. If your app is already allowed, it answers at once without showing anything.

```kotlin
private val askForIsland = registerForActivityResult(StartActivityForResult()) { result ->
    val isAllowed = result.resultCode == Activity.RESULT_OK
}

askForIsland.launch(
    Intent("fr.julespvx.dynamicisland.REQUEST_ACCESS").setPackage("fr.julespvx.dynamicisland")
) // Throws ActivityNotFoundException when the island is not installed, or too old.
```

Then call the provider:

```kotlin
private val ISLAND = Uri.parse("content://fr.julespvx.dynamicisland.trusted")

/** Blocks for a short time: call it outside the main thread. Null when the island is not installed. */
fun Context.sendToIsland(action: String, extras: Bundle = Bundle.EMPTY): String? = try {
    contentResolver.call(ISLAND, action, null, extras)?.getString("result")
} catch (e: IllegalArgumentException) {
    null
}

sendToIsland(
    "fr.julespvx.dynamicisland.UPDATE",
    Bundle().apply {
        putString("compact_title", "Driver in 3 min")
        putLong("timeout", 60_000L)
    }
)
sendToIsland("fr.julespvx.dynamicisland.CLEAR")
```

| `result` | Meaning |
| --- | --- |
| `ACCEPTED` | The island received the content |
| `NOT_ALLOWED` | The user did not allow your app, or turned it off |
| `NOT_RUNNING` | The island is not running or still starts, or the action does not exist |
| `TOO_MANY` | More than 10 updates per second for several seconds |

`fr.julespvx.dynamicisland.CHECK_ACCESS` gives the same answers and shows nothing.

The user can also have turned off the timer, recorder or notification island: the content is then accepted but not shown. You only change and clear what your app posted.

## Send a broadcast

The same actions, without an answer. The island does not know who sends them, and says so to the user.

```kotlin
context.sendBroadcast(
    Intent("fr.julespvx.dynamicisland.UPDATE")
        .setPackage("fr.julespvx.dynamicisland")
        .putExtra("compact_title", "Driver in 3 min")
)
```

## Actions

All start with `fr.julespvx.dynamicisland.` and all extras are optional, unless it says otherwise. A button is only shown when you give its intent.

### `UPDATE`: your own content

| Extra | Type | |
| --- | --- | --- |
| `compact_title` | String | Text of the small island. Your app's name without it |
| `compact_icon` | Bitmap | Its icon |
| `expanded_view` | RemoteViews | The open island. Without it, the island does not open |
| `timeout` | Long | Milliseconds before it goes away. Without it, it stays until `CLEAR` |

`CLEAR` removes it.

### `NOTIFICATION_POST`: a notification

| Extra | Type | |
| --- | --- | --- |
| `key` | String | Its identity, to update or remove it later |
| `title`, `message` | String | Its texts |
| `icon` | Bitmap | Its icon |
| `intent_click` | PendingIntent | Sent when the user opens it |
| `action_1_title`, `action_1_intent` | String, PendingIntent | A button. The same with `2` and `3` |
| `intent_reply`, `remote_input_key` | PendingIntent, String | Both are needed for a reply field. The text arrives in `RemoteInput`, under this key |
| `package_name` | String | Broadcasts only: the app it comes from |

`NOTIFICATION_REMOVE` removes the one with this `key`. Without a key, a connected app removes all of its own.

### `TIMER_UPDATE`: a timer

| Extra | Type | |
| --- | --- | --- |
| `is_running` | Boolean | `false` when paused |
| `base_time` | Long | Running, **required**: when it ends, as `System.currentTimeMillis()` |
| `remaining_ms` | Long | Paused: the milliseconds left |
| `label` | String | Its name |
| `intent_pause`, `intent_resume`, `intent_stop`, `intent_add_1m` | PendingIntent | Its buttons |

`TIMER_CLEAR` removes it. The island counts by itself: only send changes.

### `RECORDER_UPDATE`: a recording

| Extra | Type | |
| --- | --- | --- |
| `is_paused` | Boolean | `true` when paused |
| `base_time` | Long | Recording: when it started, as `System.currentTimeMillis()` |
| `duration` | Long | Paused: the milliseconds recorded |
| `intent_pause`, `intent_resume`, `intent_stop` | PendingIntent | Its buttons |

`RECORDER_CLEAR` removes it.
