# Shree Narnarayan Dev South India Yatra — Aug 2027 Registration

GitHub Pages પર ચાલતું રજિસ્ટ્રેશન ફોર્મ, Firebase backend સાથે.

Repository: https://github.com/SwamiNilkanthjivandasji/south-india-yatra.git

## ડેટા ક્યાં સેવ થાય છે?

- નામ, WhatsApp, ગામ, સરનામું, દેશ, ઉંમર, DOB, emergency contacts, Paid/Unpaid અને વજન: **Cloud Firestore**ના `registrations` collectionમાં
- પરપોર્ટ સાઇઝ ફોટો અને passport copy: compressed કરીને એ જ Firestore documentમાં `photoData` અને `passportData` તરીકે
- Firebase Storage વાપરવામાં આવતું નથી, એટલે ફ્રી Spark planમાં billing વગર ચાલી શકે છે. Firestoreના એક documentની મર્યાદાને કારણે passportનો ફોટો આપોઆપ નાનો થાય છે અને PDF 600 KBથી નાની હોવી જોઈએ.
- કઈ entry કયા userએ ઉમેરી: Firestore documentમાં `addedBy` અને `addedByUid`
- Authorized user જેટલી entries ઉમેરવી હોય તેટલી ઉમેરી શકે છે. એક વખતમાં અનેક વ્યક્તિઓ પણ ઉમેરી શકાય છે, અને સેવ કર્યા પછી ફરી નવી entries ઉમેરી શકાય છે.
- સેવ થયેલી entries ફોર્મની નીચે યાદીમાં દેખાય છે અને શોધી શકાય છે.

## કોણ એન્ટ્રી ઉમેરી શકે?

ફક્ત Firebase Authenticationમાં બનાવેલા અને Firestoreના `authorizedUsers` collectionમાં ઉમેરેલા 5 users.

ફક્ત login હોવું પૂરતું નથી: security rules દરેક userનો UID `authorizedUsers`માં છે કે નહીં એ પણ ચેક કરે છે. એટલે બીજું કોઈ account બની જાય તો પણ તે entries જોઈ કે ઉમેરી શકશે નહીં.

## Firebase setup — એક વખત કરવાનું

### 1. Firebase project અને Web app

1. https://console.firebase.google.com પર નવું project બનાવો.
2. Projectમાં **Web app** (`</>`) ઉમેરો.
3. ત્યાં મળેલું `firebaseConfig` કૉપી કરીને આ repoની `firebase-config.js` ફાઇલમાં મૂકો.

`firebase-config.js`માં config જાહેર હોય છે, એ સામાન્ય છે. ડેટાની સુરક્ષા નીચેના Authentication અને security rulesથી થાય છે. કોઈનો password અથવા private key ક્યારેય repoમાં મૂકશો નહીં.

### 2. Authentication — 5 users બનાવો

1. Firebase Consoleમાં **Authentication → Sign-in method** ખોલો.
2. **Email/Password** enable કરો.
3. **Authentication → Users → Add user**થી 5 usersના email અને password બનાવો.
4. દરેક userનો **User UID** નોંધી લો.

### 3. Firestore database અને authorized users

1. **Firestore Database → Create database** કરો.
2. `authorizedUsers` નામનું collection બનાવો.
3. દરેક user માટે એક document બનાવો:
   - **Document ID:** તે userનો UID
   - Fields: `email` (string), `name` (string), `active` (boolean, `true`)
4. **Firestore → Rules**માં આ repoની `firestore.rules` ફાઇલનો આખો કોડ paste કરી **Publish** કરો.

`registrations` collection પહેલી entry સેવ થતાં આપોઆપ બની જશે.

### 4. Firebase Storage ચાલુ કરવાની જરૂર નથી

ફ્રી રાખવા માટે Storage વાપરવામાં આવતું નથી. ફોટો અને passport copy compressed કરીને Firestoreમાં જ સેવ થાય છે, એટલે Blaze plan કે billing cardની જરૂર નથી.

### 5. GitHub Pages domainને મંજૂરી આપો

1. **Authentication → Settings → Authorized domains** ખોલો.
2. **Add domain**માં `swaminilkanthjivandasji.github.io` ઉમેરો.

### 6. GitHub પર push અને Pages

આ ફાઇલો repoમાં push કરો:

- `index.html`
- `firebase-config.js`
- `firestore.rules`
- `README.md`

પછી GitHub repoમાં **Settings → Pages → Deploy from a branch → main → / (root) → Save** કરો.

Online link: `https://swaminilkanthjivandasji.github.io/south-india-yatra/`

આ link અને દરેક userનું પોતાનું email/password ફક્ત તે 5 usersને જ આપો.

## દરેક વ્યક્તિ માટે ફીલ્ડ

- Full Name
- WhatsApp No
- India Gaam
- Current Residential Address
- Country
- Age (Date of Birth પરથી આપોઆપ ભરાય)
- Date of Birth
- Emergency Contact 1: Full Name + Phone No
- Emergency Contact 2: Full Name + Phone No
- Passport Copy attach (ફોટો આપોઆપ compressed થાય છે; PDF વધુમાં વધુ 600 KB)
- Paid / Unpaid
- વજન (કિલો)
- પરપોર્ટ સાઇઝ ફોટો અને ID નંબર (ID કાર્ડ માટે)

## બીજા ફંક્શન

- ID કાર્ડ live પ્રિવ્યૂ + પ્રિન્ટ / PDF
- Validation: નામ, WhatsApp, સરનામું, DOB, ઉંમર, વજન, બંને emergency contacts, ફોટો, passport copy
- Browserમાં draft આપોઆપ સેવ (passport copy સિવાય — તે ફરી attach કરવી પડે)
- Firebaseમાં સેવ થયેલી entriesની live યાદી અને search
- WhatsApp પર વિગત મોકલવી, CSV ડાઉનલોડ (Excel), JSON ડાઉનલોડ
- મોબાઇલ અને કમ્પ્યુટર બંને પર ચાલે એવી ડિઝાઇન

## ધ્યાન રાખવા જેવું

- Passport copy સંવેદનશીલ દસ્તાવેજ છે. ફક્ત જરૂરી 5 usersને જ access આપો.
- કોઈ userનો access બંધ કરવો હોય તો Firestoreના `authorizedUsers`માંથી તેનો UID document કાઢી નાખો અને Authenticationમાં તે userને disable/delete કરો.
- Entries કાઢી નાખવાની છૂટ rulesમાં બંધ રાખી છે, જેથી ભૂલથી ડેટા delete ન થાય. જરૂર પડે તો Firebase Consoleથી સંચાલક કાઢી શકે છે.
