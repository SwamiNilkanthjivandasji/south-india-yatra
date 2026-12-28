# Shree Narnarayan Dev South India Yatra — Aug 2027 Registration

Professional sepia / cream registration form, Firebase backend સાથે. Vercel પર deploy કરવા માટે તૈયાર છે.

Repository: https://github.com/SwamiNilkanthjivandasji/south-india-yatra.git

## GitHub repo private ચાલશે?

હા. **Vercel વાપરીએ તો GitHub repo private રાખી શકાય છે.** Vercel private repoમાંથી website deploy કરશે, પણ મુલાકાતીઓને ફક્ત Vercelની website link દેખાશે.

Firebase config browser સુધી પહોંચે છે, એ સામાન્ય છે. Entriesનો ડેટા Firebase Authentication અને Firestore rulesથી સુરક્ષિત રહે છે. કોઈ userનો password ક્યારેય repoમાં મૂકશો નહીં.

## શું છે?

- પહેલી વખત login, પછી એ જ browserમાં login યાદ રહે છે
- ધીમું internet હોય અને loading અટકે તો refresh કરવાનો વિકલ્પ દેખાય છે
- Login કર્યા પછી userની ID/email screen પર દેખાતી નથી
- એક સમયે એક વ્યક્તિનું registration form
- Entry save થયા પછી બીજી વ્યક્તિ માટે ખાલી form આપોઆપ આવે છે
- WhatsApp અને બંને Emergency Phone માટે country code select કરવાનો વિકલ્પ (Kenya, Uganda, Tanzania, India, UK, Australia ઉપર)
- Country માટે dropdownમાંથી પસંદગી
- Date of Birth પરથી Age આપોઆપ આવે છે
- દરેક વિગત ફરજિયાત છે
- ભરાયેલી entriesની live યાદી
- નામ, ગામ, દેશ અને WhatsAppથી search
- Paid/Unpaid, Country અને India Gaam પ્રમાણે filter
- નવી/જૂની entry, નામ અને ઉંમર પ્રમાણે sorting
- Main screenની ઉપર કુલ, Paid, Unpaid, Male, Female અને filterમાં દેખાતી entriesનો live summary; summary card પર click કરવાથી તે પ્રમાણે list filter થાય છે
- Gender (Male/Female) ફરજિયાત છે અને filterમાં અલગથી પસંદ કરી શકાય છે
- Emergency Contact 1 ફરજિયાત છે, Emergency Contact 2 મરજિયાત છે
- ભરાયેલી Entriesમાં search સાથે compact Filter dropdown અને નીચે entries list
- Entryની બધી વિગતો, ફોટો અને passport copy જોવી/download કરવી
- Entry edit/update કરવી; ફોટો અથવા passport copy બદલવી હોય તો જ નવી પસંદ કરવી
- યાદીમાંથી સીધું Paid/Unpaid બદલવું
- Entry delete કરવી; delete કરતા પહેલા નામ સાથે confirmation આવે છે
- Websiteને app તરીકે install કરવી; ઉપર **Install** બટન દેખાય ત્યારે તે દબાવવું. iPhone/iPad પર Safariમાં **Share → Add to Home Screen** કરવું
- Filter થયેલી યાદી CSV download અને print કરવી
- Mobile અને tablet friendly responsive UI
- બધો ડેટા, ફોટો અને passport copy ફ્રી Cloud Firestoreમાં સેવ થાય છે
- Firebase Storage અને billingની જરૂર નથી

## Vercel પર deploy

1. Vercelમાં `south-india-yatra` repo import કરો.
2. Framework Preset **Other**, Root Directory `./` રાખો.
3. Build Command અને Output Directory ખાલી રાખી Deploy કરો.
4. Vercelનું domain Firebaseમાં **Authentication → Settings → Authorized domains**માં ઉમેરો.

## Firebase setup

1. Authenticationમાં Email/Password enable કરી authorized users બનાવો.
2. Firestoreમાં `authorizedUsers` collection બનાવો. દરેક userના UIDને Document ID તરીકે મૂકીને `email`, `name` અને `active: true` fields ઉમેરો.
3. `firestore.rules`નો કોડ Firestore Rulesમાં paste કરી Publish કરો.
4. Vercelનું domain Authenticationના Authorized domainsમાં ઉમેરો.

Firestore rules authorized usersને entries વાંચવા, ઉમેરવા, update અને delete કરવાની છૂટ આપે છે. Delete ચાલુ કરવા માટે `firestore.rules`નો નવો code Firebase Consoleમાં **Firestore Database → Rules**માં paste કરીને **Publish** કરવો જરૂરી છે.

Passportનો ફોટો આપોઆપ compressed થાય છે. PDF હોય તો 600 KBથી નાની હોવી જોઈએ.
