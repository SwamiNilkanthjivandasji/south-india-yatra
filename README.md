# Shree Narnarayan Dev South India Yatra — Aug 2027 Registration

Professional sepia / cream registration form, Firebase backend સાથે. Vercel પર deploy કરવા માટે તૈયાર છે.

Repository: https://github.com/SwamiNilkanthjivandasji/south-india-yatra.git

## GitHub repo private ચાલશે?

હા. **Vercel વાપરીએ તો GitHub repo private રાખી શકાય છે.** Vercel તમારા private repoમાંથી website deploy કરશે, પણ મુલાકાતીઓને ફક્ત Vercelની website link દેખાશે — repo કે તેનો કોડ તેઓ જોઈ શકશે નહીં.

નોંધ: website ચાલે તે માટે Firebase config browser સુધી પહોંચે છે, એ સામાન્ય છે. Entriesનો ડેટા Firebase Authentication અને Firestore rulesથી સુરક્ષિત રહે છે. કોઈ userનો password ક્યારેય repoમાં મૂકશો નહીં.

## Vercel પર deploy કરવાના steps

1. https://vercel.com પર GitHub accountથી login કરો.
2. **Add New → Project** પસંદ કરો.
3. `south-india-yatra` repo import કરો. Repo private હોય તો Vercelને તે repoનો access આપવો પડશે.
4. Framework Preset: **Other** રાખો.
5. Root Directory: `./` રાખો.
6. Build Command અને Output Directory ખાલી રાખો.
7. **Deploy** પર ક્લિક કરો.
8. Deploy થયા પછી મળેલી link, દા.ત. `https://south-india-yatra.vercel.app`, એ તમારી website છે.
9. પછી GitHub repoને **Private** કરી શકો છો: GitHub repo → **Settings → General → Danger Zone → Change visibility → Private**.

## Firebaseમાં એક setting બાકી રહેશે

Vercelની link મળ્યા પછી તેનું domain Firebaseમાં ઉમેરવું પડશે:

1. Firebase Console → **Authentication → Settings → Authorized domains**.
2. **Add domain**માં Vercelનું domain ઉમેરો, દા.ત. `south-india-yatra.vercel.app`.
3. `https://` કે પાછળનો path લખશો નહીં.

## શું છે?

- પહેલી વખત login, પછી એ જ browserમાં login યાદ રહે છે
- Login કર્યા પછી userની ID/email screen પર દેખાતી નથી
- એક સમયે એક વ્યક્તિનું જ registration form
- Entry save થયા પછી બીજી વ્યક્તિ માટે ખાલી form આપોઆપ આવે છે
- WhatsApp number માટે country code select કરવાનો વિકલ્પ
- Date of Birth પરથી Age આપોઆપ આવે છે, manually લખવાની જરૂર નથી
- દરેક વિગત ફરજિયાત: નામ, WhatsApp, India Gaam, સરનામું, દેશ, DOB, Age, વજન, Paid/Unpaid, બે emergency contacts, ફોટો અને passport copy
- Mobile અને tablet friendly responsive UI
- બધો ડેટા, ફોટો અને passport copy ફ્રી Cloud Firestoreમાં સેવ થાય છે
- Firebase Storage અને billingની જરૂર નથી

## Firebase setup

1. Authenticationમાં Email/Password enable કરી authorized users બનાવો.
2. Firestoreમાં `authorizedUsers` collection બનાવો. દરેક userના UIDને Document ID તરીકે મૂકીને `email`, `name` અને `active: true` fields ઉમેરો.
3. `firestore.rules`નો કોડ Firestore Rulesમાં paste કરી Publish કરો.
4. Vercelનું domain Authenticationના Authorized domainsમાં ઉમેરો.

Passportનો ફોટો આપોઆપ compressed થાય છે. PDF હોય તો 600 KBથી નાની હોવી જોઈએ.
