# RstmMod Admin Panel + Firebase Setup

Ye ek baar ka setup hai, takreeban 10-15 minute lagega. Sab free hai
(Firebase **Spark** plan). Card nahi lagega, paid plan mat lena.

Panel ka kaam: serial banana, band/chalu karna, device reset karna,
aur ye dekhna ki serial kis phone par, pehli baar kab, aakhri baar
kab aur kul kitni baar khula. Panel me sirf serial ka **hash** save
hota hai, pura serial sirf banate waqt ek baar dikhta hai.

**Apna Google password ya panel password kahin mat bhejo, kisi ko
mat do.** Neeche kisi kadam me password bhejne ki zaroorat nahi hai.

---

## Kadam 1: Firebase project banao (free Spark)

1. Phone ya PC ke browser me kholo: `https://console.firebase.google.com`
2. Apne Google account se sign in karo.
3. **Create a project** (ya **Add project**) dabao.
4. Project ka naam likho, maslan `rstmmod`. **Continue** dabao.
5. Google Analytics ka switch **band (off)** kar do, zaroorat nahi hai.
   **Create project** dabao aur thoda ruko.
6. Project khul jaye to samjho ho gaya. Ye default **Spark (free)**
   plan par hai. Agar kahin **Upgrade** ya card mange to mat do,
   wapas aa jao, free me sab chalega.

## Kadam 2: Admin login banao (Authentication)

1. Left menu me **Build > Authentication** kholo, **Get started** dabao.
2. **Sign-in method** tab me **Email/Password** chuno, pehla switch
   **Enable** karo (dusra "Email link" wala band rakho), **Save** dabao.
3. **Users** tab me **Add user** dabao.
   - **Email:** apna admin email likho (wahi jo panel login me use hoga).
   - **Password:** mazboot password rakho aur apne paas mehfooz likh lo.
     Yehi panel ka password hai. Kisi ko mat bhejo.
   - **Add user** dabao.
4. Ab **Settings** tab (Authentication ke andar) > **User actions** me
   **Enable create (sign-up)** ka tick **hata do** aur **Save** dabao.
   Isse koi aur apna account nahi bana payega, sirf tumhara admin
   account rahega.

> Zaroori: admin user **pehle** banao, rules aur config baad me lagao.
> Isi order me karna, ulta mat karna.

## Kadam 3: Firestore database banao

1. Left menu me **Build > Firestore Database** kholo,
   **Create database** dabao.
2. **Production mode** chuno (test mode mat lena), **Next** dabao.
3. Location me `asia-south1 (Mumbai)` chuno. Ye baad me badla nahi
   ja sakta, isliye soch kar chuno. **Enable** dabao aur ruko.

## Kadam 4: Security rules lagao

1. Firestore khul jaye to upar **Rules** tab dabao.
2. Wahan jo likha hai use poora mita kar is folder ki
   **`firestore.rules`** file ka poora text paste karo.
3. Paste karne se **pehle** file me ye line dhoondho:

   ```
   YOUR_ADMIN_EMAIL@example.com
   ```

   Ise apne admin email se badal do (wahi email jo Kadam 2 me admin
   user banate waqt likha tha, chhote aksharon me). Ye email sirf
   ek jagah hai, `isAdmin()` wali line me.
4. **Publish** dabao.

In rules ka matlab: sirf tum (admin email se login karke) serial
dekh, bana aur mita sakte ho. Bina login koi list nahi dekh sakta.
App bina login sirf apne serial ke hash wale ek document ko padh
sakta hai aur sirf device bandhna, pehli/aakhri baar khulne ka time
aur open count badal sakta hai. Serial band/chalu karna app ke bas
me nahi hai, wo sirf panel se hoga.

## Kadam 5: Web app jodo aur config lo

1. Upar left me gear icon **Project settings** kholo.
2. Neeche **Your apps** me web wala icon **`</>`** dabao.
3. Nickname likho: `RstmMod Admin`. "Also set up Firebase Hosting"
   wala tick chaaho to laga sakte ho (Kadam 6 ke liye kaam aayega).
   **Register app** dabao.
4. Screen par `firebaseConfig` dikhega, kuch is tarah:

   ```js
   const firebaseConfig = {
     apiKey: "...",
     authDomain: "...",
     projectId: "...",
     storageBucket: "...",
     messagingSenderId: "...",
     appId: "..."
   };
   ```

5. Ye values is folder ki **`panel/firebase-config.js`** file me
   paste karo: `PASTE_...` wali jagahen badal do. Upar wali line me
   `YOUR_ADMIN_EMAIL@example.com` bhi apne admin email se badal do.

   **Admin email kul 2 jagah badalna hai:**
   1. `firestore.rules` me (Kadam 4)
   2. `panel/firebase-config.js` me (ye kadam)

   Note: ye config koi password nahi hai, ye sirf project ki
   pehchan hai. Asal suraksha login aur rules se aati hai. Phir bhi
   apna **password** is file me kabhi mat likho.

## Kadam 6: Panel ko online rakho (do raaste, ek chuno)

### Raasta A: Firebase Hosting (free, salah yahi hai)

PC par ek baar ye karna hoga (Node.js pehle se hona chahiye):

```
npm install -g firebase-tools
firebase login
```

Phir is folder (`rstmmod-firebase`) me:

1. `.firebaserc` file me `YOUR_FIREBASE_PROJECT_ID` ko apni asal
   project ID se badlo (config wali `projectId` value).
2. Ye command chalao:

   ```
   firebase deploy --only hosting,firestore:rules
   ```

3. Aakhir me ek link milega, maslan `https://rstmmod.web.app`.
   Wahi tumhara panel hai. Phone me bookmark kar lo.

Baad me panel ya rules badlo to yahi ek command dobara chalana hai.

### Raasta B: GitHub Pages (repo wala panel)

Panel GitHub repo **TechXtra/RstmMod-Apps** ke `admin/` folder me
bhi rakha hai. Wahan `admin/firebase-config.js` me wahi config aur
admin email paste karke push kar do, panel wahi se chalega.

Dhyan do: GitHub Pages ka link is waqt rabooks.me domain ki wajah
se atka hua hai. Use abhi mat chhedo. Jab wo theek ho jaye tab ye
raasta chalega. Tab tak Raasta A (Firebase Hosting) use karo.

## Kadam 7: Pehla istemal

1. Panel ka link kholo. Agar config sahi paste hui hai to login
   screen aayegi. Agar "Firebase is not connected yet" dikhe to
   samjho `firebase-config.js` me abhi placeholder hai, Kadam 5
   dobara dekho.
2. Admin email aur password se **Sign In** karo.
3. Left side me **Add 5 Ready raCut Serials** dabao aur confirm karo.
   Isse pehle se bane 5 taiyaar raCut serial Firestore me aa jayenge
   (sirf unke hash), taaki wo serial pehle ki tarah chalte rahen.
   Dobara dabane se kuchh bigdega nahi, jo pehle se hain wo chhoot
   jayenge.
4. Naya serial banana ho to **+ New Serial** dabao, app chuno
   (raCut/raInsta), note me bande ka naam likho, **Create Serial**
   dabao. Pura serial ek baar dikhega, **Copy Serial** karke turant
   bande ko bhej do. Band karne ke baad pura serial dobara nahi
   dikhega, sirf aakhri 4 akshar dikhenge.
5. Kisi serial ko rokna ho to **Disable**, wapas chalana ho to
   **Enable**. Phone badal gaya ho to **Reset Device**, phir naya
   phone usi serial se bandh jayega.

Agar login ke baad laal patti me "Firestore refused access" aaye to
matlab rules me admin email galat hai ya rules publish nahi hue.
Kadam 4 dobara dekho.

---

## Files kya hain

| File | Kaam |
|---|---|
| `panel/index.html` | Asal panel (login, serial list, stats) |
| `panel/firebase-config.js` | Tumhari Firebase config yahan paste hogi |
| `panel/logo.png` | RstmMod ka final skull logo |
| `firestore.rules` | Suraksha ke niyam, Firestore me paste/publish karne ke liye |
| `firebase.json` | Hosting (panel folder) + rules ki setting |
| `.firebaserc` | Project ID yahan likhni hai (deploy se pehle) |
| `SETUP.md` | Ye guide |

## Free plan ki had

Spark plan me Firestore ke roz ke free quota hote hain (padhna,
likhna). Serial jaisi chhoti cheez ke liye ye had bahut zyada hai,
aam istemal me khatm nahi hogi. Card lagane ki koi zaroorat nahi.

---

## App ke liye technical note (developer ke liye)

Firestore collection: `serials`
Document ID: serial ka SHA-256 hash (chhote hex aksharon me), jahan
serial ka exact roop hai `RSTM-XXXX-XXXX-XXXX` (bade akshar, beech
me dash). Maslan hash = `sha256("RSTM-AB12-CD34-EF56")`.

Document ke field:

| Field | Type | Matlab |
|---|---|---|
| `app` | string | `raCut` ya `raInsta` |
| `status` | string | `active` ya `disabled` (sirf admin badalta hai) |
| `note` | string | Bande ka naam / note (sirf admin) |
| `serialLast4` | string | Serial ke aakhri 4 akshar, panel me pehchan ke liye |
| `deviceCode` | string | Bandha hua phone, khaali matlab abhi bandha nahi |
| `firstSeenAt` | timestamp ya null | Pehli baar khula |
| `lastSeenAt` | timestamp ya null | Aakhri baar khula |
| `openCount` | number | Kul kitni baar khula |
| `createdAt` | timestamp | Serial kab bana |
| `createdBy` | string | Admin email |

App ko har baar khulne par ye karna hai (bina login chalega):

1. User ke serial ka hash banao, `serials/{hash}` document **get** karo.
2. Document na mile to serial galat hai. `status` `disabled` ho to
   app band rakho. `app` field apni app se milao.
3. `deviceCode` khaali ho to apna device code likh do (bandh gaya).
   `deviceCode` kisi aur phone ka ho to app band rakho, update mat karo.
4. Update me sirf ye field bhejo, warna rules rok denge:
   - `deviceCode`: wahi purana, ya khaali tha to naya. Khaali kabhi mat bhejo.
   - `lastSeenAt`: server time (`serverTimestamp()`), phone ka time nahi.
   - `openCount`: purani value + 1 (ya `increment(1)`).
   - `firstSeenAt`: sirf pehli baar, jab pehle `null` ho, server time
     se. Baad me ise chhuo hi mat ya waisa hi rehne do.
5. `status`, `app`, `note` badalne ki koshish rules se ruk jayegi.

Panel me naya serial bante waqt bhi yahi hash wala tareeka use hota
hai, isliye panel aur app ke serial ek dusre se milte hain.
