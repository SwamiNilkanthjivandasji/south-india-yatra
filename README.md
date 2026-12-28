# Shree Narnarayan Dev South India Yatra — Aug 2027 Registration

સાફ અને minimal registration form, Firebase backend સાથે.

Online: https://swaminilkanthjivandasji.github.io/south-india-yatra/

Repository: https://github.com/SwamiNilkanthjivandasji/south-india-yatra.git

## GitHub repo public કે private?

GitHubના **free planમાં GitHub Pages માટે repo public રાખવું પડે છે**. Private repoથી GitHub Pages વાપરવું હોય તો paid GitHub plan જોઈએ.

Repo public હોય તો કોડ અને `firebase-config.js` બધા જોઈ શકે છે. આ સામાન્ય છે: Firebase config છુપાવવાનું નથી, ડેટાની સુરક્ષા Firebase Authentication અને Firestore rulesથી થાય છે. કોઈ userનો password, private key અથવા service-account key ક્યારેય repoમાં મૂકશો નહીં.

કોડ private રાખવો જ હોય તો GitHub Pagesને બદલે Firebase Hosting અથવા Cloudflare Pages જેવી hosting વાપરવી પડે.

## શું છે?

- ફક્ત 5 authorized users માટે email/password login
- જેટલી entries ઉમેરવી હોય તેટલી
- દરેક વ્યક્તિ માટે નામ, WhatsApp, India Gaam, સરનામું, દેશ, DOB, ઉંમર, વજન, Paid/Unpaid, બે emergency contacts, ફોટો અને passport copy
- ID કાર્ડ preview
- સેવ થયેલી entriesની યાદી
- બધો ડેટા, ફોટો અને passport copy ફ્રી Cloud Firestoreમાં સેવ થાય છે
- Firebase Storage અને billingની જરૂર નથી

## Firebase setup

1. Authenticationમાં Email/Password enable કરી 5 users બનાવો.
2. Firestoreમાં `authorizedUsers` collection બનાવો. દરેક userના UIDને Document ID તરીકે મૂકીને `email`, `name` અને `active: true` fields ઉમેરો.
3. `firestore.rules`નો કોડ Firestore Rulesમાં paste કરી Publish કરો.
4. Authenticationના Authorized domainsમાં `swaminilkanthjivandasji.github.io` ઉમેરો.

Passportનો ફોટો આપોઆપ compressed થાય છે. PDF હોય તો 600 KBથી નાની હોવી જોઈએ.
