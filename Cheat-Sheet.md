> Feel free to copy & paste code below.

This documentation will describe some common usage of SwiftyPlayer.

## Initialization

Use `Player` for audio playback, use `VideoPlayer` for video playback

``` Swift
let player = Player()

let player = VideoPlayer()
```

## Playback with a `URL`

``` Swift
let url = URL(string: "https://example.com/audio.mp3")!
if let playable = PlayableItem(itemResources: [.medium: url]) {
    player.play(item: playable)
}
```

When the PlayableItem is initialized, the parameter needs to be passed in a dictionary, `[PlayableQuality: ResourceConvertible]`. `PlayableQuality` provides three types:

``` Swift
extension PlayableQuality {

    public static let low = PlayableQuality(rawValue: 0)

    public static let medium = PlayableQuality(rawValue: 500)

    public static let high = PlayableQuality(rawValue: 999)

}
```

You can customize the resource quality like using UILayoutPriority, just use:

``` Swift
let newValue: UInt = 777
let newQuality = PlayableQuality(rawValue: newValue)
```

## PlayerDelegate

SwiftyPlayer uses PlayerDelegate to callback player events, the following delegate methods are defined in `PlayerDelegate`.

1. This method is called when the player changes its state.

``` Swift
func player(_ player: Player, didChangeStateFrom from: PlayerState, to state: PlayerState)
```

`PlayerState` defines the following player state:

``` Swift
public enum PlayerState {
    case buffering
    case playing
    case paused
    case stopped
    case waitingForConnection
    case failed(PlayerError)
}
```

2. This method is called when the player is about to start playing a new item.

``` Swift
func player(_ player: Player, willStartPlaying item: PlayableItem)
```









