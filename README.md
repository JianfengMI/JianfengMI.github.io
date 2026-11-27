# jianfengmi.github.io

Root website for my games. Google Play and AdMob use it as the developer website:
AdMob reads `app-ads.txt` from the **root** of this site (https://jianfengmi.github.io/app-ads.txt).

## Set up (once)

1. On GitHub, create a new **public** repository named exactly `JianfengMI.github.io`
   (your username + `.github.io`). Don't add a README there; this folder already has one.
2. In this folder, run:
   ```
   git init -b main
   git add .
   git commit -m "Root site"
   git remote add origin https://github.com/JianfengMI/JianfengMI.github.io.git
   git push -u origin main
   ```
3. On GitHub: repository **Settings → Pages**. Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
4. After a minute, open https://jianfengmi.github.io/ and check the page shows.

## Later: app-ads.txt (after you create your AdMob account)

1. In AdMob go to **Apps → View all apps → app-ads.txt**. AdMob shows a line like:
   ```
   google.com, pub-0000000000000000, DIRECT, f08c47fec0942fa0
   ```
2. Create a file named `app-ads.txt` in this folder containing exactly that line, then commit and push.
3. Check it opens at https://jianfengmi.github.io/app-ads.txt
4. In Play Console, set your developer **Website** to `https://jianfengmi.github.io/`
   (Play Console → Settings → Developer account → Contact details / Store listing).
   AdMob finds `app-ads.txt` through this website; it can take up to 24 hours to verify.

Keep this site online for as long as the game is on Google Play: AdMob re-checks `app-ads.txt` regularly.
