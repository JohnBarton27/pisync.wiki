PiSync is a tool used to playback media across multiple standalone SBCs (like Raspberry Pis).

The general idea is as follows:
* A central "server" serves as the main controller of all other "clients" on the network
* The "client" SBCs automatically playback media based on media cues from other media playing
  * In this paradigm, you can (via the server) configure Media B on Client 2 to start playing when Media A on Client 1 hits the 0:56 timecode
  * This allows you to play video elements in sync with audio