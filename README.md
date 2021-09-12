![example](https://me.qr.ax/random/afq1-12.png)

# ActualForceQuit
It's almost admirable how macOS does everything in its power to ensure every app is gracefully quit. "Give the app a chance to explain itself", the system says, "just a minute to work things out!"

"How would you feel if I turned _you_ off all of a sudden?", it asks judgingly.

The thing is, _Apple_, that you already had a command for that kind of stuff. A command called **"Quit"**. This is **"Force Quit"** and it has a purpose. If I tell you to do that, it means I don't give a flying flubber about how the app feels about being shut down. You make those memory addresses available, and you do it now!

This script is for those who fondly remembers the swiftness of Mac OS back in the 80's/early 90's. It might not have been very stable, but when you pressed Cmd-Opt-Esc it _shut the frigging application down_ (or at least froze up entirely, screeching loudly until you pulled the plug. Point is, it _tried_!). Today you can enter "kill -9 <PID>" in a terminal to achieve the same result, and that is what this script does for you.

I start it with keyboard shortcut Cmd-Opt-§ using BetterTouchTool. Which is a macOS essential, do check it out if you haven't!

## How to quit
`$ swift ActualForceQuit.swift`
or compile it with
`$ swiftc ActualForceQuit.swift`
which gives you a binary that doesn't take 5 seconds to start.
