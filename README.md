# The Music Room

Downloads of the Music Room app, and how to make plug-ins, looks and themes for it.

## Get the app

From the [latest release](https://github.com/Dbreen101/musicroom/releases/latest):

- **Mac**: *Music.Room.GR.Apple.Silicon.zip* for Macs from late 2020 on, or
  *Music.Room.GR.Intel.zip* for older ones (Apple menu → About This Mac → Chip).
  Unzip it, drag *Music Room GR* to Applications, and open it. The first time,
  macOS stops it: System Settings → Privacy & Security → Open Anyway.
- **Windows** (10 or 11): *Install.Music.Room.GR.Windows.exe*. If the browser says
  it isn't commonly downloaded, choose Keep. If Windows says it protected your PC:
  More info → Run anyway. Press Install, and the app opens by itself.
  (*Music.Room.GR.Windows.zip* is what the app uses to update itself; you don't
  need it.)

Once it is installed, the app tells you when there is a new version and updates
itself: press **Update now**.

## Make things for it

The Music Room works like Ableton: the app is finished, and you add to it with
plug-ins, looks for your music room, your own look of the app, and themes. The
app takes each in with its own buttons.

- [docs/MAKERS.md](docs/MAKERS.md): how it works, and what each can do.
- [workshop/](workshop): the folder to make them in with Claude Code (also on
  every release as *Music.Room.workshop.zip*). It keeps Claude from building a
  new app instead.
- [docs/PLUGINS.md](docs/PLUGINS.md) and [docs/THEMES.md](docs/THEMES.md): the
  details.
- [plugins/](plugins): the plug-ins that come with the app. To have yours come
  with it too, send a pull request that adds your folder here.

## The code

The app's own code isn't public at the moment. The Music Room is free software
under the GNU Affero General Public License, version 3 ([LICENSE](LICENSE)): if
you have the app and would like the source code of your version, open an issue
on this page.
