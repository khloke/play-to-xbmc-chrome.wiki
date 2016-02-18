# Update 1.7.8.1
* Note: The new YouTube UI has broken support for context menus on the video, and it has proven to be a very huge pain in the ass to fix. I'm working on it.
* Added Quasar client support (Thanks to phuonglm)
* Added support for Cda.pl (Thanks to maciej-rosiek)
* Removed references to XBMC in the settings. (Thanks to joshuahenson)
* Added support for .m4v video files.
* Fixed an issue with query strings on video links.

# Update 1.7.7.2
* Note: The new YouTube UI has broken support for context menus on the video, and it has proven to be a very huge pain in the ass to fix. I'm working on it.
* Fixed context menus on user page and subscription page (Possibly every other page where it didn't work.
* Fixed support for Yle Areena & ruutu.fi (Thanks to amergin for this fix)
* Fixed an issue where the seeker would occasionally move at an incorrect speed, or have an incorrect time to the video.

# Update 1.7.7.1
* Thanks to everyone who donated!! You guys are the best!!
* Fixed support for ARD Mediathek & ZDF Mediathek (Thanks to DerGoTo for this fix)
* Fixed SVG Anchors (Thanks to Le Wang for this fix)

# Update 1.7.7.0
* Added support for torrenter for torrent streaming.

# Update 1.7.6.0
* Added support for mp4upload.com (Thanks to inv3rse)
* Fixed YouTube playlist support.

# Update 1.7.5.1 - 1.7.5.4
* Make "Pause on Play" work when using the "Play Now" button on YouTube
* Fixed an issue with enabling/disabling multi hosts.
* More fixes for Vessel.
* Fix debug logging toggle
* Add more logging to help pinpoint problem with Vessel
* Fixed a bug where the "Play Now" context menu button wouldn't work.

# Update 1.7.5.0
* Added support for SVTPlay.se
* Added a "Resume" context menu button for YouTube. This will play the video on Kodi and resume from where you stopped on the browser. (Code work by siezon)
* Fixed CSP errors (Code work by wader)
* Videos on YouTube, Vessel and AnimeLab will auto pause when sent to Kodi.

# Update 1.7.4.0
* Fixed support for Lynda.com. Only support HTML5 player. Please change this in your Lynda.com site preferences.
* Added support for Vessel
* Added support for kmediatorrent add-on (Thanks to zewelor)
* Fixed support for TwitchTV past broadcasts where only some broadcasts work
* Added support for streamcloud (Thanks for BakeRolls)
* Added Vimeo support using bromix's Vimeo add-on (Thanks to zewelor)

# Update 1.7.3.0
* Added support Lynda.com.
* Added support for Dailymotion Live. (Still depends on whether your add-on works for you, if it doesn't, then this doesn't either D:)
* Added support for urgant.ru and kino-live.org (Many thanks to usrenmae for the work!)
* Finally, update XBMC logo to Kodi logo.
* Did you know? You can control Kodi by using your keyboard! Just open up the Play to Kodi extension, and use the Up/Down/Left/Right/Backspace/Enter keys to navigate on Kodi. Additionally, you could also use the I (for Info) and C (for Context Menu) keys.

# Update 1.7.2.0
* Added support to play Twitch TV past broadcasts.
* Fixed support for Soundcloud.

# Update 1.7.1.4
* Fixed a cosmetic issue where the time indicators would be positioned wrongly when multi host is not enabled.

# Update 1.7.1.3
* Fixed a bug where Twitch live videos cannot be played when there is an underscore in the URL. (Thanks to Andre for the patch!)

# Update 1.7.1.2
* Fixed a bug where the Google API would be called regardless if embedded videos were found. (Patch by ZergRael, thanks!)

# Update 1.7.1.1
* Fixed a bug with Soundcloud support where music sent to XBMC/Kodi would not play.

# Update 1.7.1.0
* Added support embedded YouTube videos. The 'Play Now', '+Queue' & '+Favourite' buttons will work when there's 1 embedded video on the page. If there's more than 1 embedded video, they will turn into dropdown buttons.
* Added support for sopcast and acestream links. (Code work by Alon Vlaadji, hurrah!)
* Added AnimeLab to the list of supported sites.
* Added context menus to YouTube's player. Works for embedded videos too.
* Added a configuration option to use Pulsar instead of XBMCTorrent for torrent and magnet links.

# Update 1.7.0.2
* Fixed a problem with context menus where magnet links are not being detected.

# Update 1.7.0.1
* Fixed a problem with context menus where links were only detected at the end of the page load, causing links that were loaded dynamically later to be ignored.

# Update 1.7.0.0
* There isn't much to offer feature-wise in this release. It's mostly background work. I've modularised the support for different sites so it's easier for other people to add support for their site. It's quite the rewrite so if you run into any problems for a supported site, please email me at khloke@gmail.com!
* Added context menu support for youtu.be URL links.
* Fixed an issue with youtube playlists where playlists with more than 25 items will only have 25 items queued to XBMC.
* The play time is now showed on the remote.

# Update 1.6.1.0:
* Fixed an issue where showing an image on XBMC while screensaver (dim) is running will not wake XBMC.
* Added support for Finnish Web TV Services: Yle Areena, Katsomo and Ruutu. (Code work by Joonas Suominen, thank you!)

# Update 1.6.0.1:
* ixed a number of bugs with the time scroller.

# Update 1.6.0.0:
* I'd first like to thank everyone who donated, you guys are awesome! I swear it went to the coffee! Below are some of the stuff I did with the extra awake hours thanks to the caffeine.
* Added a time-scroller to the remote!
* Added context menu support for Vimeo links
* Made it possible to use the 'Play Now' and '+Queue' buttons when a page is a direct link to a video/audio file.
* Fixed a bug where if you keep the remote open, queue something, let it finish and queue something again, it will restart the previous video and add the current video to the end of the queue.

# Update 1.5.1.0:
* With all the Chrome Extension adware news around, I thought I'd make this clear. I will never put ads in this extension, even if no one ever donates.
* Added context menu support for direct video links!! (Let me know if I missed any file extensions via email)
* Added support for Freeride.se videos.
* Added support for ARD Mediathek videos. (Code work was done by Sebastian Monzel, everyone say thanks!)

# Update 1.5.0.0:
* Added context menus to show images on XBMC (Beta). This feature on XBMC is a little unstable and images like Gif is not supported.
* Added context menus to play and queue direct links to music files. Supported extensions are: 'mp3', 'ogg', 'midi', 'wav', 'aiff', 'aac', 'flac', 'ape' and 'wma'.
* Added support for MyCloudPlayers.com (Many thanks to cuckoo for the code work).
* Added a donation page to the option tabs. If you like my work, consider buying me a coffee so I could spend more hours awake working on Play to XBMC.

# Update 1.4.3.0:
* Added support for XBMCtorrent. You can now use the context menus to play magnet links. For more information on XBMCtorrent, click HERE.

# Update 1.4.2.1:
* Fixed a bug where Vimeo urls that ends with a # would be detected as invalid.
* Allow context menus on Google redirected YouTube URLs.

# Update 1.4.2.0:
* Fixed a bug with Twitch.tv where certain URL patterns are not correctly validated and therefore, leaving the 'Play' button disabled.
* Added ability to queue entire Soundcloud sets as a playlist in XBMC.
* Added support to play Khan Academy videos.
* Added support for Hulu videos, with a catch. You must install the unofficial Hulu plugin by BlueCop. Find out more by clicking HERE. (Many thanks to Yulius for this)

# Update 1.4.1.0:
* Show a tooltip to inform the user that the extension has been updated.
* Changelist now available in the options menu. If you haven't seen this list before, I recommend that you go through this list once. You might find a feature that you've been waiting for.
* Added support for Twitch.tv, but there's a catch: Only live streams supported. I can't seem to find a way to play non-live videos with the Twitch.TV plugin on XBMC. Will add it in once I have an idea.

# Update 1.4.0.0:
* Support for context menus on YouTube links have now been added. This is probably the second most requested feature after YouTube playlists. Context menus for other supported sites are coming, I just can't wait to bring you this update first :)
* Fixed a bug where the buttons do not activate for Vimeo videos under a group.

# Update 1.3.4.2:
* Added support for the other playlist page. (Thanks to Mark Cunningham for codework)

# Update 1.3.4.0:
* Added support for YouTube playlists (Many thanks to Shlomi for doing the codework). Probably one of the most requested features, click on the dropdown menu to Queue entire YouTube playlists.
* Added support for key bindings (Arrow keys, Backspace, Enter, I and C). With the extension popup open, you can use the listed keys to navigate XBMC.

# Update 1.3.3.0:
* Added support for LiveLeak videos

# Update 1.3.2.0:
* Added support for MixCloud* (Works with SoundCloud in the same playlist. Read more below)

# Update 1.3.1.0
* Added support for multiple XBMC hosts and easy switching

# Update 1.3.0.1:
* Minor bug fixes

# Update 1.3.0.0:
* Added support for eBaumsWorld and SoundCloud* (SoundCloud works in a different playlist, more details below)
* Added the ability to set the Repeat Mode on XBMC. Enable this in the settings.
* Added the ability to play something next
* Added the ability to remove the currently playing item from the playlist
* Show the total number of items in the current playlist and the position it is currently in.

\* Because XBMC handles audio and video content with different players, they also go into different playlists. That also means that you can't mix audio (MixCloud/SoundCloud) and video (YouTube etc) contents in the same queue.

# Update 1.2.6.1:
* Added support for DailyMotion. Again, this requires the DailyMotion plugin to be installed on XBMC
* Fixed the 'Skip' and 'Previous' not working on newer versions of XBMC (v12+)
* Last time I tested, I couldn't get a single CollegeHumor video to play, this is an issue with the plugin on XBMC, which is no longer supported.