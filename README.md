# Andrii Maltsev

I’m an Android developer based in Germany. At TAB Apps, I built around 20 Android apps from scratch. These days I work on Kotlin Multiplatform apps, their Ktor backends and the occasional puzzle game.

[Google Play](https://play.google.com/store/apps/developer?id=Lvsmsmch) · [LinkedIn](https://www.linkedin.com/in/andrii-maltsev-8199231a8/) · [Lunivo backend](https://github.com/lvsmsmch/ai-chat-app-server)

## Fret · Guitar Chords & Lyrics

As a guitarist, I want to know exactly when to change chords. In [Fret](https://play.google.com/store/apps/details?id=com.lvsmsmch.fret), each chord stays above the right syllable even when you enlarge the lyrics or rotate your phone.

Tap a chord and you can hear it. The app calculates each string’s pitch from the fingering, synthesizes the notes on the device using the Karplus–Strong algorithm and staggers them slightly to mimic a strum.

## Lunivo · AI Character Chat

[Lunivo](https://play.google.com/store/apps/details?id=com.lvsmsmch.aichat) pairs a Kotlin Multiplatform client with a [Ktor and PostgreSQL backend](https://github.com/lvsmsmch/ai-chat-app-server). The client remembers drafts and scroll positions for each conversation. The server streams replies and keeps chats in sync.

One problem I worked on was making *Trending* feel different from *Most popular*. In one test, a character with 300 messages and a burst of recent activity tops *Trending*, while a long-time favorite with 5,000 messages leads *Most popular*.

[App screenshots](https://lunivo.q7apps.online/#screens) · [Ranking logic](https://github.com/lvsmsmch/ai-chat-app-server/blob/main/src/main/kotlin/com/lvsmsmch/aichat/utils/updaters/DiscoverRanking.kt) · [Ranking tests](https://github.com/lvsmsmch/ai-chat-app-server/blob/main/src/test/kotlin/com/lvsmsmch/aichat/discover/DiscoverRankingTest.kt)

## Puzzle games · Defold and Lua

**[Jovibop](https://play.google.com/store/apps/details?id=com.lvsmsmch.pocketcosmos)** ends when two Jupiters collide. In an early version, the board was too small to hold both. I adjusted the planet sizes, checked the geometry with Lua tests and simulated drops in Box2D.

**[Hexaloom](https://play.google.com/store/apps/details?id=com.lvsmsmch.hexadrop)** is a placement puzzle on a hexagonal board. Players clear lines along three axes and score combos by completing several lines in one move.
