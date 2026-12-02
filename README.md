## Apps

### 1. APKMirror Installer

- **Package:** `com.apkmirror.helper.prod`
- **Version:** `3.0.2`
- **Icon:** https://www.apkmirror.com/wp-content/themes/APKMirror/ap_resize/ap_resize.php?src=https%3A%2F%2Fdownloadr2.apkmirror.com%2Fwp-content%2Fuploads%2F2020%2F03%2F5e765ec7d18ff.png&w=96&h=96&q=100
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0011.apk)

## What does this app do?

APKMirror Installer is a helper app that installs regular APK files as well as `.apkm`, `.xapk`, `.apks`, and `.apk+` app bundles that Android can't install on its own. It works on phones, tablets, and Android TV.

## What else can it do?

- See what's inside a file before installing: version, minimum Android version, architectures, screen densities, languages, and whether it's compatible with your device.
- Install only what you need. The splits matching your device are selected automatically, and you can change the selection to save space.
- Find out why an installation failed. If an APK won't sideload, start the installation from APKMirror Installer to see the exact reason.
- Verify `.apkm` files against APKMirror's cryptographic signature.
- Install games and apps that include OBB data files.
- Browse, search, sort, and filter files in the built-in file explorer, including SD cards and USB drives.
- **Send to TV:** Send a file from your phone or tablet to your Android TV over Wi-Fi and install it there.
- Choose your installation method: standard, Shizuku, or root.
- Use it in dark mode, with Material You colors, in dozens of languages.

## What are split APKs?

At Google I/O 2018, Google introduced App Bundles, which Google Play has required for new apps since 2021. We recommend [this Android Police post](https://www.google.com/url?q=https%3A%2F%2Fwww.androidpolice.com%2F2018%2F05%2F30%2Fandroid-app-bundles-dynamic-delivery-will-change-way-phone-gets-software%2F) for an illustrated breakdown.

In short, developers used to build one bulky "all-in-one" APK with every library and resource, or maintain multiple variants by hand (arm64 320dpi, x86 320dpi, arm64 640dpi, etc.). With App Bundles, Google splits each release into pieces (split APKs): a base APK plus one or more splits, such as `base.apk` + `arm64.split.apk` + `320dpi.split.apk` + `en-us.lang.split.apk` + `es-es.lang.split.apk`.

Tapping those splits on your device won't install them. Android only installs the base APK, and the app crashes from missing resources. That's where APKMirror Installer comes in.

## So what are .apkm files?

Split APKs can't be easily shared or installed without a companion app, so APKMirror created the `.apkm` format to keep sideloading simple and safe. Each `.apkm` file packs a base APK and its split APKs into a single download.

Once you've downloaded an `.apkm` file, tap it or find it in APKMirror Installer's file explorer to see exactly what's inside and install it.

## Why are there ads?

We've been developing APKMirror Installer and the infrastructure behind it since 2019 at a considerable cost, so we hope you understand why the app and site are ad-supported. For those who prefer to avoid in-app ads, there are various subscription options to go ad-free and unlock additional features.

## Issues and bugs

Please report any issues on our [GitHub bug tracker](https://github.com/Illogical-robot/apkmirror-public/issues).

**Note:** This app is a file manager utility that works with files already on your device. It has no app store features, such as browsing websites or downloading and updating apps directly, as that would be against the Play Store ToS.

---

### 2. Aurora Store

- **Package:** `com.aurora.store`
- **Version:** `4.8.4`
- **Icon:** https://www.apkmirror.com/wp-content/themes/APKMirror/ap_resize/ap_resize.php?src=https%3A%2F%2Fdownloadr2.apkmirror.com%2Fwp-content%2Fuploads%2F2026%2F05%2F02%2F6a19e6dfd685e_com.aurora.store.png&w=96&h=96&q=100
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0010.apk)

Aurora Store is an unofficial, FOSS client to Google Play with an elegant design. Aurora Store allows users to download, update, and search for apps like the Play Store. It works perfectly fine with or without Google Play Services or microG.

**Features:**

- **FOSS:** Has GPLv3 licence.
- **Beautiful design:** Built upon latest Material 3 guidelines.
- **Account login:** You can login with either personal or an anonymous account.
- **Device & Locale spoofing:** Change your device and/or locale to access geo locked apps.
- **Exodus Privacy integration:** Instantly see trackers in app.
- **Plexus integration:** Instantly see app compatibility without Google Play Services or with microG.
- **Updates blacklisting:** Ignore updates for specific apps.

---

### 3. ChatGPT

- **Package:** `com.openai.chatgpt`
- **Version:** `1.2026.328`
- **Icon:** https://play-lh.googleusercontent.com/T9J8e9oxxPd600j_KPM4KK2GHfNpUpGBdTy8lHPXBXpOUfGusRuZXj0UMgFNrP8we6LVt9V-AibEgcLootE6VK4=w240-h480-rw
- **Download:** [APKM](https://github.com/leonperriman/apprepo/releases/download/assets/0001.apkm)

Introducing ChatGPT for Android: OpenAI's latest advancements at your fingertips.

This official app is free, syncs your history across devices, and brings you the latest from OpenAI, including the new image generator.

With ChatGPT in your pocket, you'll find:

- **Image generation** — Generate original images from a description, or transform existing ones with a few simple words.
- **Advanced Voice Mode** — Tap the soundwave icon to have a real-time convo on the go. Settle a dinner table debate, or practice a new language.
- **Photo upload** — Snap or upload a picture to transcribe a handwritten recipe or get info about a landmark.
- **Creative inspiration** — Find custom birthday gift ideas or create a personalized greeting card.
- **Tailored advice** — Talk through a tough situation, ask for a detailed travel itinerary, or get help crafting the perfect response.
- **Personalized learning** — Explain electricity to a dinosaur-loving kid or easily brush up yourself on a historic event.
- **Professional input** — Brainstorm marketing copy or map out a business plan.
- **Instant answers** — Get recipe suggestions when you only have a few ingredients.
- **Screen share with Accessibility Services** — In limited availability, users can choose to let ChatGPT help answer questions about screen details without requiring screenshot uploads.

Join hundreds of millions of users and try the app captivating the world. Download ChatGPT today.

---

### 4. Chrome

- **Package:** `com.android.chrome`
- **Version:** `158.0.8127.44`
- **Icon:** https://play-lh.googleusercontent.com/gbkzfC3R1fXcGR4Uag1uRSN_123Tpo_KxhVZFLFCatmthFuO1bzPczUomFtxI42YYEQMJeAaZuIFVrTF58gZYg=w240-h480-rw
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0002.apk)

Chrome helps you do what's possible on the web. Choose the fast, secure browser by Google.

**GET THE BEST OF GOOGLE IN CHROME**

- **SEARCH WITH GOOGLE** - Search and get answers on Google fast. Use your voice to search hands-free.
- **GOOGLE LENS** - Search what you see around you with your camera.
- **GOOGLE TRANSLATE** - Explore the web in 130+ languages. Translate entire sites in one click.

**BROWSE WITH BEST-IN-CLASS SECURITY**

- **ENHANCED PROTECTION MODE** - Browse confidently with the highest level of Chrome's security.
- **SAFETY CHECK** - Get peace of mind with proactive safety alerts.
- **GOOGLE PASSWORD MANAGER** - Securely generate and save passwords for fast sign-in, and get alerts if your passwords are at risk.

**ACCESS YOUR CHROME ACROSS DEVICES**

- **SYNC ACROSS DEVICES** - Save your things (like bookmarks, tabs, and passwords) and easily access them when you sign in to Chrome on your phone, computer or tablet.
- **TAB GROUPS** - Create tab groups to stay organized across devices.
- **AUTOFILL** - Save time typing by autofilling your saved payments, addresses and passwords.

Feature availability varies by country and language. Compatibility varies. Check responses for accuracy.

---

### 5. Facebook

- **Package:** `com.facebook.katana`
- **Version:** `588.0.0.42.55`
- **Icon:** https://play-lh.googleusercontent.com/12KEJDhgk6oyE1VgmfCuFzFrQripZ_endElbvEhU1rZawQgV3RI-v3II8fDslI1sdC_WKBkmtxS3jxuIihk33Q=w240-h480-rw
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0006.apk)

Where real people propel your curiosity. Whether you're thrifting gear, showing reels to that group who gets it, or sharing laughs over fun images reimagined by AI, Facebook helps you make things happen like no other social network.

**Explore and expand your interests:**

- Shop Marketplace for hidden gems and take your hobbies to the next level.
- Personalize your Feed to see more of what you like, less of what you don't.
- Ask Meta AI for information and get answers instantly.
- Drive into reels that reflect the things you're interested in.
- Search Facebook on any topic and get more interactive results.

**Connect with people and communities:**

- Join groups to learn tips from real people who've been there, done that.
- Get inspired by creators, or catch up with Friends.
- Add new Friends to your world, but also decide how closely to keep up with them.
- Privately message relatable posts that only your BFF will get or that reels trend everyone's talking about.
- Catch up with your friends through video and voice calls.

**Share your world:**

- Use generative AI to create custom stickers and images to delight friends.
- Customize your profile to choose how you show up and who sees your posts.
- Effortlessly create reels from trending templates, or showcase your creativity with a full suite of editing tools.
- Capture moments on the fly with stories.

---

### 6. F-Droid

- **Package:** `org.fdroid.fdroid`
- **Version:** `2.0.3`
- **Icon:** https://f-droid.org/assets/favicon_AfYQ36xPEzFjJiCTyBFVmfWkajkehilUd2geASywhxM=.png
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0009.apk)

F-Droid is the app distribution ecosystem for Android where your freedom as a user comes first. Discover our app store, explore the world of free and open-source (FOSS) apps, and learn about our app distribution tools.

---

### 7. Geometry Dash Lite

- **Package:** `com.robtopx.geometryjumplite`
- **Version:** `2.2.148`
- **Icon:** https://www.apkmirror.com/wp-content/themes/APKMirror/ap_resize/ap_resize.php?src=https%3A%2F%2Fdownloadr2.apkmirror.com%2Fwp-content%2Fuploads%2F2022%2F06%2F37%2F62a20da28fdac.png&w=96&h=96&q=100
- **Download:** [APKM](https://github.com/leonperriman/apprepo/releases/download/assets/0012.apkm)

Jump and fly your way through danger in this rhythm-based action platformer!

Prepare for a near impossible challenge in the world of Geometry Dash. Push your skills to the limit as you jump, fly and flip your way through dangerous passages and spiky obstacles.

Simple one touch game play that will keep you entertained for hours!

Check out the full version for new levels, soundtracks, achievements, online level editor and much much more!

**Game Features**

- Rhythm-based Action Platforming!
- Unlock new icons and colors to customize your character!
- Fly rockets, flip gravity and much more!
- Use practice mode to sharpen your skills!
- Challenge yourself with the near impossible!

---

### 8. Instagram

- **Package:** `com.instagram.android`
- **Version:** `457.0.0.55.73`
- **Icon:** https://play-lh.googleusercontent.com/yHi59jmO_lVamcyJ1i3rM1_E8bAiAspShnGjjURq05ipQQSUksO3QVEsXTegRSqul038-4YNA7O644XAcx251Q=w480-h960-rw
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0005.apk)

Little moments lead to big friendships. Share yours on Instagram.

—From Meta

Connect with friends, find other fans, and see what people around you are up to and into. Explore your interests and post what's going on, from your daily moments to life's highlights.

**Share what you're up to and into on Insta®.**

- Keep up with friends on the fly with Stories and Notes that disappear after 24 hours.
- Start group chats and share unfiltered moments with your Close Friends.
- Share memories from recent events or trips in Feed.
- Turn your life into a movie and discover short, entertaining videos on Instagram with Reels.
- Customize your posts with exclusive templates, music, stickers and filters.

**Dive into your interests.**

- Watch videos from your favorite Creators and discover new content that's personalized to your interests.
- Get inspired by photos and videos from new accounts in Explore.
- Discover brands and small businesses, and shop products that are relevant to your personal style.

Some Instagram features may not be available in your country or region.

---

### 9. Roblox

- **Package:** `com.roblox.client`
- **Version:** `2.748.1527`
- **Icon:** https://play-lh.googleusercontent.com/QqZj22aXblAyYDxLQw-Gg0ycW0QkKhrDnwqgERZU9BMRXZnMlgXfq-94sikG5mEpt_I0lzZxcUzfLblmQgwYzUE=s48-rw
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0008.apk)

**ROBLOX – MILLIONS OF GAMES ACROSS EVERY GENRE. PLAY FREE.**

Roblox is home to every kind of game, for every kind of player. Compete in high-octane racing games, battle it out in hardcore tactical shooters, or put your survival skills to the test in unpredictable environments. Embark on an epic adventure in immersive RPGs, build massive empires in tycoons, or dive into horror, anime, and sports games with friends worldwide.

Roblox is constantly evolving, with unique experiences and ambitious, high-fidelity games built by a global community including professional studios, indie teams, and solo creators. There's always something new to discover every day.

Start playing some of the most popular games on Roblox today, including Dress to Impress, RIVALS, Steal a Brainrot, Brookhaven RP, Adopt Me! and more.

**WHAT YOU CAN DO ON ROBLOX**

**PLAY ONLINE MULTIPLAYER GAMES**

- Discover deep role-playing games, immersive simulators, action-packed adventures, and more.
- Explore trending experiences and new games daily.
- Compete in massive multiplayer battles, run your own digital business, or embark on epic quests.

**CREATE YOUR OWN AVATAR**

- Customize your avatar with detailed clothing, accessories, and dynamic hairstyles.
- Discover thousands of user-created 3D avatar items in the Marketplace.
- Express yourself with unique emotes, and fashion.

**CHAT, COMPETE, AND EXPLORE TOGETHER—ANYTIME, ANYWHERE**

- Hang out and play with friends in cross-platform multiplayer games on mobile, tablet, PC, console, and VR headsets.
- Join a Party and jump into competitive or social experiences together.
- Age-verified users can communicate in real-time via voice chat or text.

**CREATE, PLAY, AND SHARE ON ROBLOX**

- Design high-fidelity games and virtual spaces using the Roblox Studio engine on Windows or Mac.
- Publish your experiences and empower yourself as a creator in a massive global community.
- Dive into immersive 3D multiplayer games and safe, inclusive environments designed for users of all ages.
- Enjoy endless new content added daily and share your creations with millions of players.

**ELEVATE YOUR EXPERIENCE WITH ROBLOX PLUS**

- Get up to 20% discounts on in-game items, enjoy fee-free Robux transfers, and receive a distinct profile badge.
- Host free, unlimited private servers for your friends.
- Publish, trade, and resell your own custom avatar creations on the Marketplace.

**INDUSTRY-LEADING SAFETY, PRIVACY, AND CIVILITY**

- Advanced content filtering and age-appropriate moderation.
- Access age-verified spaces and manage your privacy with Roblox Kids and Select Accounts.
- Clear community guidelines promoting respectful interactions.
- Dedicated trust & safety teams working around the clock.

---

### 10. Spotify

- **Package:** `com.spotify.music`
- **Version:** `9.2.2.2593`
- **Icon:** https://play-lh.googleusercontent.com/IzQgYCcnCFCD08GR-3bdtcT8xzOvrNkC84avGT5CwTX2VIqmTmKKJcP_Cd4JoBOdmCMlTndlOzV6hrthg2fOWA=w240-h480-rw
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0007.apk)

With the Spotify music and podcast app, you can play millions of songs, albums and original podcasts for free. We have even added audiobooks, so you can enjoy thousands of stories wherever you are!

Stream music and podcasts, listen to audiobooks, discover albums, playlists or even single songs for free on your mobile or tablet. Subscribe to Spotify Premium to download and listen offline wherever you are.

Spotify gives you access to a world of free music, curated playlists, artists, and podcasts you love. Discover podcasts, new music, top songs or listen to your favorite artists and albums.

**WHY SPOTIFY FOR MUSIC AND PODCASTS?**

- Listen to over 80 million songs and 4 million podcasts (and counting).
- Enjoy over 300,000 newly added audiobook titles.
- Discover new music, albums, playlists and original podcasts.
- Search for your favorite song or artist by typing a lyric.
- Enjoy amazing sound quality on music and podcasts across all devices.
- Create and share your own music playlists to suit your mood or discover other playlists you might like.
- Listen to daily music mixes made just for you.
- Explore top songs from different genres, countries or decades.
- Subscribe to your favourite podcasts so that you never miss an episode, then curate your very own podcast library.
- Bookmark individual podcasts into Playlists.
- Listen to music and podcasts on your mobile, tablet, desktop, PlayStation, Chromecast, TV, Wear OS or wearable device.

**Listen and discover the latest music from artists like:**

- Bad Bunny
- Billie Eilish
- Renzo Pianciola
- The Temper Trap
- Harry Styles

Listen to your favorite music artists all day every day via the Popular Radio playlist feature. Here are just some of the artists we've already curated:

- Taylor Swift
- Drake
- Eminem
- Coldplay
- Paolo Nutini
- Fleetwood Mac

Listen to over 40 category genres - New Releases, Charts, Live Events, Made for You, At Home, Only You, Summer, Pop, Workout, Hip-Hop, Mood, Party, Pride, Dance/Electronic, Alternative, Indie, Equal, Wellness, Rock, Frequency, R&B, Disney,, Throwback, Radar, Chill, Sleep, In the car, Kids & Family, Caribbean, Classical, Romance, Jazz, Instrumental, Afro, Christian and Gospel and Country.

**Listen to popular and exclusive podcasts like:**

- The Joe Rogan Experience
- Modern Wisdom
- 2 Bears, 1 Cave with Tom Segura and Bert Kreischer
- Call Her Daddy and Crime Junkie

Search, discover and play music, podcasts and audiobooks from all over the world for free, anywhere, anytime or create your own music playlists with the latest songs to suit your mood.

**WHY GO PREMIUM?**

- Listen to albums and playlists without ad breaks.
- Download and listen to music and podcasts offline, wherever you are.
- Jump back in and listen to your top songs with on-demand playback.
- Choose from 4 subscription options – Individual, Duo, Family, Student. There's no commitment and you can cancel any time.

Audiobooks in Premium currently available in Australia, the UK & the US. Discover 250,000+ titles, 15 hours/month of available listening for Premium Individual subscribers and Duo & Family plan managers.

**Experience Spotify on your Wear OS device:**

- Enjoy your favourite music and podcasts without having your phone around.
- Control playback on your phone or any of your Spotify compatible devices.
- Download your favourite content for offline listening on the go (Premium only).
- Get instant access to Spotify with our Tiles and Complications.

---

### 11. TikTok

- **Package:** `com.zhiliaoapp.musically`
- **Version:** `48.0.4`
- **Icon:** https://play-lh.googleusercontent.com/2o7iuqPe-0msP3DvNhzoOgNo4eZ6GkL_RtGVeKyBn5UBQAW5cw-GW5V3wDOHB1yTQuqWzrFLFOv2u4_5ea1uhg=w480-h960-rw
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0004.apk)

TikTok is THE destination for mobile videos. On TikTok, short-form videos are exciting, spontaneous, and genuine. Whether you're a sports fanatic, a pet enthusiast, or just looking for a laugh, there's something for everyone on TikTok. All you have to do is watch, engage with what you like, skip what you don't, and you'll find an endless stream of short videos that feel personalized just for you. From your morning coffee to your afternoon errands, TikTok has the videos that are guaranteed to make your day.

We make it easy for you to discover and create your own original videos by providing easy-to-use tools to view and capture your daily moments. Take your videos to the next level with special effects, filters, music, and more.

**■ Watch endless amount of videos customized specifically for you**

A personalized video feed based on what you watch, like, and share. TikTok offers you real, interesting, and fun videos that will make your day.

**■ Explore videos, just one scroll away**

Watch all types of videos, from Comedy, Gaming, DIY, Food, Sports, Memes, and Pets, to Oddly Satisfying, ASMR, and everything in between.

**■ Pause recording multiple times in one video**

Pause and resume your video with just a tap. Shoot as many times as you need.

**■ Be entertained and inspired by a global community of creators**

Millions of creators are on TikTok showcasing their incredible skills and everyday life. Let yourself be inspired.

**■ Add your favorite music or sound to your videos for free**

Easily edit your videos with millions of free music clips and sounds. We curate music and sound playlists for you with the hottest tracks in every genre, including Hip Hop, Edm, Pop, Rock, Rap, and Country, and the most viral original sounds.

**■ Express yourself with creative effects**

Unlock tons of filters, effects, and AR objects to take your videos to the next level.

**■ Edit your own videos**

Our integrated editing tools allow you to easily trim, cut, merge and duplicate video clips without leaving the app.

---

### 12. WhatsApp

- **Package:** `com.whatsapp`
- **Version:** `2.26.47.72`
- **Icon:** https://play-lh.googleusercontent.com/Gqxk4T0uZsDwFp07DE-508hkyvcNmgFuRwPiwTEfF7D7OzGv1FdHDzEyMxNsSBZLOJlGpe3ULvVM2RgrRAlBqA=w240-h480-rw
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0000.apk)

WhatsApp from Meta is a FREE messaging and video calling app. It's used by over 2B people in more than 180 countries. It's simple, reliable, and private, so you can easily keep in touch with your friends and family. WhatsApp works across mobile and desktop even on slow connections, with no subscription fees*.

**Private messaging across the world**

Your personal messages and calls to friends and family are end-to-end encrypted. No one outside of your chats, not even WhatsApp, can read or listen to them.

**Simple and secure connections, right away**

All you need is your phone number, no user names or logins. You can quickly view your contacts who are on WhatsApp and start messaging.

**High quality voice and video calls**

Make secure video and voice calls with up to 32 people for free*. Your calls work across mobile devices using your phone's Internet service, even on slow connections.

**Group chats to keep you in contact**

Stay in touch with your friends and family. End-to-end encrypted group chats let you share messages, photos, videos and documents across mobile and desktop.

**Stay connected in real time**

Share your location with only those in your individual or group chat, and stop sharing at any time. Or record a voice message to connect quickly.

**Share daily moments through Status**

Status allows you to share text, photos, video and GIF updates that disappear after 24 hours. You can choose to share status posts with all your contacts or just selected ones.

Use WhatsApp on your Wear OS watch to continue conversations, reply to messages, and take calls - all from your wrist. And, leverage tiles and complications to easily access your chats and send voice messages.

---

### 13. YouTube

- **Package:** `com.google.android.youtube`
- **Version:** `21.47.483-SECONDARY`
- **Icon:** https://play-lh.googleusercontent.com/QNmuZQc9I6Zbe3mWnSr0hycnENqGFCI5p3yE29Hkxtf22T0IWS6zTrpxULLyyjWpB7ONAXDsDQXnXcVWokl3eg=s48-rw
- **Download:** [APK](https://github.com/leonperriman/apprepo/releases/download/assets/0003.apk)

Get the official YouTube app on Android phones and tablets. See what the world is watching -- from the hottest music videos to what's popular in gaming, fashion, beauty, news, learning and more. Subscribe to channels you love, create content of your own, share with friends, and watch on any device.

**Watch and subscribe**

- Browse personal recommendations on Home.
- See the latest from your favorite channels in Subscriptions.
- Look up videos you've watched, liked, and saved for later in Library.

**Explore different topics, what's popular, and on the rise (available in select countries)**

- Stay up to date on what's popular in music, gaming, beauty, news, learning and more.
- See what's trending on YouTube and around the world on Explore.
- Learn about the coolest Creators, Gamers, and Artists on the Rise (available in select countries).

**Connect with the YouTube community**

- Keep up with your favorites creators with Posts, Stories, Premieres, and Live streams.
- Join the conversation with comments and interact with creators and other community members.

**Create content from your mobile device**

- Create or upload your own videos directly in the app.
- Engage with your audience in real time with live streaming right from the app.

**Find the experience that fits you and your family (available in select countries)**

- Every family has their own approach to online video. Learn about your options: the YouTube Kids app or a new parent supervised experience on YouTube at [youtube.com/myfamily](https://www.youtube.com/myfamily).

**Support creators you love with channel memberships (available in select countries)**

- Join channels that offer paid monthly memberships and support their work.
- Get access to exclusive perks from the channel & become part of their members community.
- Stand out in comments and live chats with a loyalty badge next to your username.

**Upgrade to YouTube Premium (available in select countries)**

- Watch videos uninterrupted by ads, while using other apps, or when the screen is locked.
- Save videos for when you really need them – like when you're on a plane or commuting.
- Get access to YouTube Music Premium as part of your benefits.
