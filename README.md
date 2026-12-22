# games-redirect

An easy address for [Farmhouse Games](https://github.com/chrisderham/solitaire): `games.derham.me.uk` opens
`https://chrisderham.github.io/solitaire/`.

The game itself stays at its own address, because an installed copy and its saved games are tied to it. To send this
address somewhere else, change the web address in `index.html` (`404.html` is a copy of it, so any path works too).

The domain needs one DNS record: a CNAME for `games` pointing to `chrisderham.github.io`.
