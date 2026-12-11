# Changelog

## 1.1.0
- Favorites: star button in the viewer header and a Favorites tab (*Preferences → Gallery → Show Favorites*). Items stay
  in their own folder; only a name list is kept in the config.
- Volume button next to the press effect: click for the slider, double-click to mute/unmute. Level and mute persist
  across restarts.
- Zoom out below fit size (down to 25 %).
- Fix: the zoom bar and arrows now hide after wheel zooming and when the pointer leaves the viewer.
- Fix: the drag ghost is a small thumbnail centred on the pointer instead of a large image offset from it.
- Fix: Space-hold on a live image no longer breaks on X11 key auto-repeat.

## 1.0.0
- Drag a gallery tile or the viewed item onto the desktop, a file manager or any app (a live image hands over its
  still and its video). *Preferences → Gallery → Drag items out* turns it off.
- Right-click the media in the viewer → *Open Item Location* (or *Open in Application…*).
- Fix: the app no longer fails to open when the saved library folder is missing (e.g. an unplugged drive). It uses
  the default folder, says so, and goes back to the saved one when it reappears.
- Double-click a live image in the viewer to autoplay and loop it; click (or Space) to stop. Fullscreen on a live
  image stays on F / F11 / the header button.
- Hold Space to play a live image like press-and-hold; double-tap Space to autoplay and loop.
