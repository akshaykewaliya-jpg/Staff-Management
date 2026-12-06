# Golden Yug – Staff Rooms (Android app)

An Android app that opens the Golden Yug Staff Accommodation app
(https://claude.ai/artifact/K2YipDmy3agQp8sG4MXWLX) with its own icon.
GitHub builds the APK for you. Nothing to install on your computer.

## 1. Put this project on GitHub
1. Sign in at https://github.com (create a free account if needed).
2. Click **+** (top right) → **New repository**. Name it `golden-yug-staff-rooms`,
   choose **Private**, and click **Create repository**.
3. On the new page click **uploading an existing file**.
4. Unzip `golden-yug-staff-rooms.zip` on your computer. Open the folder, select
   **everything inside it** (including the `.github` folder) and drag it into the
   GitHub page. Click **Commit changes**.
   - The `.github` folder can be hidden. On Windows: File Explorer → View → Show →
     Hidden items. On Mac: press Cmd + Shift + . (dot).
   - If GitHub won't take the folder, use **Add file → Create new file**, type the
     name `.github/workflows/build-apk.yml`, and paste in that file's contents.

## 2. Let GitHub build the APK
1. Open the **Actions** tab of your repository. If asked, click to enable workflows.
2. Open the run called **Build APK**. If none is listed, click **Build APK** on the
   left → **Run workflow**.
3. Wait about 3–5 minutes for the green tick.
4. Scroll down to **Artifacts** and click **GoldenYug-StaffRooms-APK** to download a
   zip. Inside it is `GoldenYug-StaffRooms.apk`.

## 3. Install it on the phone
1. Send the `.apk` to the phone (WhatsApp to yourself, Google Drive, or USB cable).
2. Tap the file. Android will ask to allow installs from this source: tap
   **Settings → Allow**, then go back and tap **Install**.
3. If Play Protect warns that the app is unknown, tap **More details → Install anyway**.
   That warning shows because this is a private app, not one from the Play Store.

## Before the first use
- The app opens inside **Google Chrome**, so Chrome must be installed and signed in
  to claude.ai with an account that has access to the Staff Accommodation app.
- A thin address bar shows at the top of the app. That is normal for a private app
  like this one.
- To point the app at a different link later, change `app_url` in
  `app/src/main/res/values/strings.xml`, commit, and download the new APK from Actions.
