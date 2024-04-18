> [!CAUTION]
> With the Sonos update announced for May 7, 2024, as reported by <a href="https://www.theverge.com/2024/4/10/24125866/sonos-new-app-features">The Verge</a>, this integration will become deprecated.

# BBC Sounds (Community Edition) for Sonos

In December 2021 <a href="https://support.sonos.com/services/bbc-sounds" target="_blank">BBC Sounds</a> launched in the <a href="https://www.sonos.com/controller-app" target="_blank">Sonos app</a>. Listeners with Sonos speakers in the UK are able to enjoy BBC radio, music mixes and podcasts, using the Sonos app.

Listerners outside the UK have to fall back on the <a href="https://support.sonos.com/services/radio-by-tunein" target="_blank">TuneIn</a>  integration or <a href="https://www.sonos.com/sonos-radio" target="_blank">Sonos Radio</a>, which relys on TuneIn. The <a href="https://www.bbc.co.uk/sounds/help/questions/recent-changes-to-bbc-sounds/shoutcast-closure" target="_blank">BBC streams</a> available on TuneIn occasionally <a herf="https://www.bbc.co.uk/sounds/help/questions/recent-changes-to-bbc-sounds/shoutcast-closure" target="_blank">play an announcement indicating that</a> the streams are outdated and <a href="https://www.bbc.co.uk/sounds/help/questions/recent-changes-to-bbc-sounds/shoutcast-closure" target="_blank">will stop working in mid-2023</a>. There is no way to have the streams updated to get rid of the message.

Besides the alternative of downloading the BBC sounds app for <a href="https://apps.apple.com/app/bbc-sounds/id1380676511" target="_blank">iOS</a>/<a href="https://play.google.com/store/apps/details?id=com.bbc.sounds" target="_blank">Android</a> and transferring it to Sonos via <a href="https://support.sonos.com/article/stream-airplay-audio-to-sonos" target="_blank">AirPlay</a>, <a href="https://support.sonos.com/article/use-bluetooth-on-sonos" target="_blank">Bluetooth</a> or <a href="https://support.sonos.com/article/use-line-in-on-sonos" target="_blank">Line-In</a> (based on the specs of the existing speakers), there are also options to <a href="https://support.sonos.com/article/add-an-internet-radio-station-to-sonos" target="_blank">manually add the desired radio station</a> to Sonos.

**BBC Sounds (Community Edition)** bring back the classic Sonos control in order to listen to your favorite stations, without the hassle of using third-party apps and cast technologies.

<img src="https://raw.githubusercontent.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/main/img/bbc-sounds-community-edition-demo.gif">

---

## Content

- [Installation](https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/wiki#installation)
- [Troubleshooting](https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/wiki#troubleshooting)
- [Frequently Asked Questions](https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/wiki#frequently-asked-questions)

---

## Installation

1.) Get the IP Address of one of your speakers

&nbsp;&nbsp; Sonos App for iOS/Android: `Settings` -> `System` -> `About My System`<br>
&nbsp;&nbsp; Sonos App for macOS: `Sonos` -> `About My System`<br>
&nbsp;&nbsp; Sonos App for Windows: `Help` -> `About My System`

<img src="https://raw.githubusercontent.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/main/img/about_my_system.jpg" alt="About My System" width="236" height="483">

In this example the IP Address of the speaker is `192.168.0.156`. For the following steps, replace the IP Address shown here with the IP Address shown in the app.

2.) Open the custom service descriptor page by opening the web address below with a web browser of your choice:

http://`192.168.0.156`:1400/customsd (Replace the IP Address shown here.)

3.) Fill out all fields as shown below:

**Tip:** For a better view download the <a href="https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/blob/main/customsd_setup.html" target="_blank">HTML file</a> or visit [this](https://smapi.streamurl.link/public-broadcasting/en_GB/setup/) site.

&nbsp;&nbsp; 3.1 SID: Enter `255`<br>
&nbsp;&nbsp; ℹ️ If you already have a CustomSD, then switch to one of 240-253.<br>

&nbsp;&nbsp; 3.2 Service Name (leave blank to erase): Enter `BBC Sounds (Community Edition)`<br>
&nbsp;&nbsp; ℹ️ You can also specify a name of your choice.

&nbsp;&nbsp; 3.3 Secure Endpoint URL: Enter `https://smapi.streamurl.link/public-broadcasting/en_GB/`

&nbsp;&nbsp; 3.4 Polling interval (seconds): Enter `300`

&nbsp;&nbsp; 3.5 Authentication SOAP header policy: Choose `Anonymous`

&nbsp;&nbsp; 3.6a Strings table (optional) - Version: Enter `3`<br>
&nbsp;&nbsp; ⚠️ After an update, this number must be increased. (May differ from screenshot.)<br>
&nbsp;&nbsp; 3.6b Strings table (optional) - Uri: Enter `https://smapi.streamurl.link/public-broadcasting/en_GB/manifest3.json`

&nbsp;&nbsp; 3.7  Container Type: Choose `Music Service`

&nbsp;&nbsp; 3.8  Capabilities - Search: Check the option `Search`

&nbsp;&nbsp; 3.9  Capabilities - Playback event logging during track play: Check the option `Playback event logging during track play`

&nbsp;&nbsp; 3.10  Capabilities - Account logging: Check the option `Account logging`

&nbsp;&nbsp; 3.11a  Capabilities - Extended Metadata: Check the option `Extended Metadata (More Menu, Info & Options)`<br>
&nbsp;&nbsp; 3.11b  Capabilities - Extended Metadata: Check the option `Extended Metadata for radios ("program") and streams ("stream") to support Info View. Requires Extended Metadata Capability.` 

&nbsp;&nbsp; 3.12  Capabilities - Support manifest file: Check the option `Support manifest file`

Press the `submit` button after you have filled in the fields.

The settings should look like this screenshot:

<img src="https://raw.githubusercontent.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/main/img/customsd_setup.jpg" alt="About My System" width="519" height="445">

4.) Add the service as a music service

You will notice that you now have an additional music service to choose from.

<img src="https://raw.githubusercontent.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/main/img/music_service_list.jpg" alt="About My System" width="236" height="483">

<a href="https://support.sonos.com/article/add-a-music-service-to-sonos" target="_blank">Add</a> **BBC Sounds (Community Edition)** as a usual <a href="https://support.sonos.com/article/add-a-music-service-to-sonos" target="_blank">music service</a> to your system.

---

## Troubleshooting

#### When I select BBC Sounds (Community Edition) I get the error message "Unable to Browse".

- Make sure that the [status page](https://status.streamurl.link/public-broadcasting/) has no maintenance work or outages listed.

- The management of stream URLs and the API behind it is subject to constant changes that require adjustments. Certain changes require a re-run of the <a href="https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/wiki#installation" target="_blank">setup</a> via the <a href="https://docs.sonos.com/docs/test-your-service#test-your-service-on-sonos-with-customsd" target="_blank">custom service descriptor page CustomSD</a> with manual increment of the version number. While this happens automatically in the background for common music services, custom services require manual adjustments.
  
  Please run the <a href="https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/wiki#installation" target="_blank">installation</a> again and make sure that the version in step 3.6a matches the release number.

<img title="" src="https://raw.githubusercontent.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/main/img/release_number.jpg" alt="Release Number">

#### I have a station from BBC Sounds (Community Edition) saved in my favorites that suddenly won't play anymore.

- Test if the affected radio station is playable via the usual search and browse function.
  
  - If via search/browse the playback was **successful**, then delete the affected station from your favorites and add it again.
  
  - If via search/browse the playback was **<u>not</u>** **successful**, please report it through this <a href="https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/issues/new" target="_blank">link</a>. 

#### I have a station from BBC Sounds (Community Edition) set up as an alarm and recently I have been woken up only with a chime instead of music.

- Test if the affected radio station is playable via the usual search and browse function.
  
  - If via search/browse the playback was **successful**, then replace the affected station from your alarm with a station from an <a href="https://support.sonos.com/services" target="_blank">official service</a>.
    
    - If the alarm works with a station from an <a href="https://support.sonos.com/services" target="_blank">official service</a>, retry by adjusting the alarm with the desired station.
    
    - If the alarm still fails, then you are experiencing an issue that is not based on the BBC Sounds (Community Edition). In this case get in touch with the <a href="https://en.community.sonos.com/search?q=alarm%20chime" target="_blank">Sonos Community</a> in order to get help.
  
  - If via search/browse the playback was **<u>not</u>** **successful**, please report it through this <a href="https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/issues/new" target="_blank">link</a>.

#### I am not able to add the service to my Sonos S1 system.

- Unfortunately, the service cannot be added to the Sonos S1 system at this time. Upon investigation, it has been determined that the current server operating systems and libraries do not meet the outdated [requirements of the Sonos S1 firmware/app](https://docs.sonos.com/docs/security) by default. Efforts are ongoing to find a solution; however, the current outlook is not promising due to prioritizing stability and security concerns.

---

## Frequently Asked Questions

#### I am located in the UK. Do I get any benefits from using BBC Sounds (Community Edition)?

- The official <a href="https://support.sonos.com/services/bbc-sounds" target="_blank">BBC Sounds</a> integration offers significantly more content and also transmits more information to the Sonos controller about the current program/tracks. Use your advantage and use the official BBC Sounds integration to fully utilize the offering.

#### Does BBC Sounds (Community Edition) work with voice services like Amazon Alexa, Google Assistant or Sonos Voice?

- BBC Sounds (Community Edition) has no association with Sonos, so it must be integrated through the <a href="https://docs.sonos.com/docs/test-your-service#test-your-service-on-sonos-with-customsd" target="_blank">custom service descriptor page (CustomSD)</a>. This makes the integration self-contained and does not use any cloud-based services from Sonos. As there is no partnership, features like Voice Services cannot be integrated.
  
  The development of an Amazon Skills or Google Action is not planned.

#### The BBC provides MPEG DASH streams. Can these also be added to BBC Sounds (Community Edition)?

- This option has already been explored, but it was not possible to get it running on Sonos.

#### There are several radio stations missing in BBC Sounds (Community Edition). Can the missing ones be added?

- BBC Sounds (Community Edition) covers all BBC radio stations which are intended for accessibility outside the UK. The missing radio stations are not available outside the UK.
  
  To test whether there is an error, you can visit the following page and select the desired radio station: <a href="https://www.bbc.co.uk/sounds/stations" target="_blank">https://www.bbc.co.uk/sounds/stations</a>
  
  If you see the banner "*This content is not available in your location."* and you are outside the UK, everything is as expected. If not, please report the error through this <a href="https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/issues/new" target="_blank">link</a>.

#### Can you assign a service logo to the BBC Sounds (Community Edition) integration?

- This option is not available for custom integrations.

#### I have found a bug or there is a problem with BBC Sounds (Community Edition), who do I contact?

- If you have found an error, please consult the <a href="https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/wiki#troubleshooting" target="_blank">Troubleshooting</a> section first. If the error is not listed there, report it through this <a href="https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/issues/new" target="_blank">link</a>. Please **<u>do not</u>** contact the BBC and/or Sonos support. They will not be able to help you in any case.

#### How do I delete BBC Sounds (Community Edition) from my Sonos?

- First, remove the BBC Sounds (Community Edition) as you would do with any regular music service. Use this <a href="https://support.sonos.com/article/remove-a-music-service-account-from-sonos" target="_blank">Article</a> for assistance. 

- Second, run the <a href="https://github.com/public-broadcasting/bbc-sounds-community-edition-for-sonos/wiki#installation" target="_blank">installation</a> procedure again with the difference that you leave <u>all</u> fields blank. If you have previously customized the SID (Step 1), you must do so before submitting the blank form.

- Optional: Stations that were previously saved in the Sonos Favorites/Alarms must be removed manually. This does not happen automatically.

---

This project is not affiliated with the <a href="https://www.bbc.co.uk/sounds" target="_blank">BBC Sounds</a> or <a href="https://www.sonos.com/" target="_blank">Sonos</a>.

All mentioned trademarks are the property of their respective owners.