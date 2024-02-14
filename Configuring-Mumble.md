Video Tutorial Timestamp:

[![click here for video](https://i.imgur.com/5mdVBjB.jpeg)](https://youtu.be/mMbHiqQQSqk?t=687)

# Settings Menu
Open Mumble, and access settings either with:
- Click `Configure`, then `Settings`, or
- Click the blue cog wheel.

We will takle each section in order, starting with:

# Audio Input
At the top you can change your input device in case you got it wrong during setup.

## Compression
If you want to edit your settings further than what was allowed in the setup, you can here.
- The first bar edits the [Audio Quality](https://github.com/WWYDF/OpenPA/wiki/Setting-Up-Mumble#quality-settings) Settings from the setup.
- The second bar edits the [Device Tuning](https://github.com/WWYDF/OpenPA/wiki/Setting-Up-Mumble#device-tuning) settings from the startup. Up this value if you discover popping or static when playing.

## Audio Processing
Here we can change Noise Suppression. By default `Speex` is enabled. With `Speex`, you can change how much Noise is filtered out. Don't set this too low (left) or you will probably sound like you are underwater.

In my opinion, `RNNoise` sounds better, though can be a little more taxing on your CPU. If you have a decent CPU, go with `RNNoise`, if you don't know what your CPU is, best to just leave it on `Speex`.

You probably shouldn't do `Both` unless you game in an industrial factory.

# Audio Output

## Audio Output
Yes there's a group with the same name as the tab. Whatever.

If you want to make Mumble louder or quieter overall instead of per-user, you can adjust the `Volume` slider here.

## Attenuation
Attenuation is basically the effect of making your system sounds quieter while you speak. In this case, it would lower the volume of your friends while you're speaking, but only for yourself... if that makes sense.

In most cases, you should probably just leave this off.

## **Positional Audio Settings** ⚠️
This section is very important.

1. Make sure BOTH `Enable` and `Headphones` are checked.
2. Copy down the following settings:
- Minimum Distance: 4.0m
- Maximum Distance: 70.0m (Use something higher like 90m if Streaming)
- Minimum Volume: 0%
- Bloom: 35%

Make sure to click `Apply` before closing. Below are the reasonings behind the settings, and what they do if you want to tinker.

Keep in mind that these settings change how YOUR CLIENT percieves the incoming audio from your friends. These settings DO NOT change how THEY hear YOU.

### Minimum Distance
Minimum Distance is how close other players will have to be to your player before being at 100% volume. So if I set this to 4.0m, then my friend will only start dropping in volume past 4 meters.

Example:
- 1m of distance: 100% 
- 2m of distance: 100% 
- 3m of distance: 100% 
- 4m of distance: 100% 
- 5m of distance: 100% 
- 6m of distance: 99%
- 7m of distance: 98%
- and so on...

### Maximum Distance
This is how far away the player can go before reaching their `Minimum Volume`. Basically works in the opposite of how `Minimum Distance` does.

Streamers will want to set this higher than normal players so their viewers can still hear players well. This is because a lot of people watch streams either on Speakers or on Mobile devices, where the audio has to physically travel farther to reach their ears.

To set an example, say your friend is very far away. You can hear him at say 12% of his max volume. For most viewers, this would be practically inaudible. Especially if you have your game audio lowered for OBS.

So in the end, setting it high may be less immersive for you, but would make the world of difference for your viewers. None of this applies if you don't stream btw.

### Minimum Volume
This setting is very important to set to `0%`. This makes it so your friends can be completely inaudible if they are far enough away, thus bringing on the feeling of isolation. If this setting is even `1%`, you will still be able to hear your friends, and I personally don't think that's very immersive. Your choice though.

### Bloom
Say in real life for example, someone is speaking directly to you. Then, they move to slightly to your left. They won't only be audible in your left ear, as your right ear will still be receiving sound waves bouncing off the walls and the side of your face.

Bloom is that effect. When you set it to `0%`, and someone is directly on your left, **no audio** will play in your right headphone. This is a strange effect.

I found that keeping this between `35%` and `75%` was generally pretty good. You can pick and determine which sounds best for you.

## User Interface
Are your eyes burning from the bright interface? Yeah...

### Themes
Here you can select the default `Dark Mode` theme. Click `Apply`, then restart Mumble.

You're welcome.

## **Plugins** ⚠️
This is also very important in order for Mumble to receive the data it needs for Positional Audio.

1. First make sure that `Link to Game and Transmit Position` is checked off (enabled).
2. Scroll down on the list and find `Link` on the left-hand side.
3. Make sure `Enable`, `PA`, and `KeyEvents` are all checked off (enabled) for `Link`.
4. Click `Apply`.

If you want [TalkState](/WWYDF/TalkState) to work, please visit the [TalkState Wiki](/WWYDF/TalkState#installation-guide) in addition to this.


## Disclaimers & Volume Fixes
* Everyone needs to have done these steps, including the mod install in order for this to work. Anyone who hasn't will just be full, normal audio. (Like talking on Discord.)

* If someone's mic is bad or farther away (irl), you can right click on their name in Mumble and click "Local Volume Adjustment" to change their Gain specifically.

* If you want to change the distance you can hear people, change "Maximum Distance". I recommend leaving the others alone.