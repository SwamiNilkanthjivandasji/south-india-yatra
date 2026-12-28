# Shree Narnarayan Dev South India Yatra — Aug 2027 Registration

GitHub Pages પર મૂકી શકાય એવું એક જ ફાઇલનું (`index.html`) રજિસ્ટ્રેશન ફોર્મ.

Repository: https://github.com/SwamiNilkanthjivandasji/south-india-yatra.git

## કોણ એન્ટ્રી ઉમેરી શકે?

ફક્ત નીચેના 5 authorized users login કરીને એન્ટ્રી ઉમેરી શકે છે.

| Username | નામ | Default Access Code |
|---|---|---|
| sevak1 | Sevak 1 | Yatra2027@1 |
| sevak2 | Sevak 2 | Yatra2027@2 |
| sevak3 | Sevak 3 | Yatra2027@3 |
| sevak4 | Sevak 4 | Yatra2027@4 |
| sevak5 | Sevak 5 | Yatra2027@5 |

**મહત્વનું:** લિંક બીજાને આપતા પહેલા `index.html` માં `CONFIG.authorizedUsers` માં દરેકનું સાચું નામ અને નવો access code મૂકી દો. કયો યુઝર એન્ટ્રી ઉમેરે છે એ CSV / JSON / WhatsApp સંદેશમાં `Added By` તરીકે દેખાશે.

> નોંધ: GitHub Pages એ static પેજ છે, એટલે આ login એક સામાન્ય દરવાજો છે — કોડ જોનાર વ્યક્તિ તેને પાર કરી શકે છે. સાચી સુરક્ષા જોઈતી હોય તો ડેટા Google Apps Script / Firebase જેવા backend પર મોકલી ત્યાં username અને code ચેક કરાવવો પડે. એ ગોઠવણ માટે `submitEndpoint` વપરાય છે.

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
- Passport Copy attach (ફોટો / PDF, વધુમાં વધુ 5 MB)
- Paid / Unpaid
- વજન (કિલો)
- પરપોર્ટ સાઇઝ ફોટો અને ID નંબર (ID કાર્ડ માટે)

## ફંક્શન

- 5 authorized users માટે login / logout
- એક ફોર્મમાં 1 થી 5 વ્યક્તિ ઉમેરી / કાઢી શકાય
- ID કાર્ડ live પ્રિવ્યૂ + પ્રિન્ટ / PDF (Paid/Unpaid badge સાથે)
- Validation: નામ, WhatsApp, સરનામું, DOB, ઉંમર, વજન, બંને emergency contacts, ફોટો, passport copy
- ડ્રાફ્ટ બ્રાઉઝરમાં આપોઆપ સેવ (passport copy સિવાય — તે ફરી attach કરવી પડે)
- WhatsApp પર વિગત મોકલવી, CSV ડાઉનલોડ (Excel), JSON ડાઉનલોડ (ફોટા + passport copy સાથે)
- મોબાઇલ અને કમ્પ્યુટર બંને પર ચાલે એવી ડિઝાઇન

## GitHub Pages પર મૂકવાના સ્ટેપ્સ

1. આ ફોલ્ડરમાંથી `index.html` અને `README.md` repository માં push કરો.
2. Repository માં **Settings → Pages** ખોલો.
3. **Source: Deploy from a branch**, Branch: `main`, Folder: `/ (root)` પસંદ કરી Save કરો.
4. લિંક તૈયાર થશે: `https://swaminilkanthjivandasji.github.io/south-india-yatra/`
5. આ લિંક ફક્ત 5 authorized users ને તેમના username અને access code સાથે આપો.

## ડેટા ઓનલાઇન સેવ કરવા માટે

GitHub Pages ડેટા સેવ કરતું નથી. બેમાંથી એક રીત વાપરો:

1. **WhatsApp / ડાઉનલોડ:** એન્ટ્રી ઉમેરનાર WhatsApp બટનથી વિગત મોકલે, અથવા CSV/JSON ડાઉનલોડ કરી મોકલે. Passport copy JSON માં જાય છે, WhatsApp/CSV માં ફક્ત ફાઇલનું નામ જાય છે.
2. **Google Sheet:** Apps Script Web App બનાવી તેનું URL `index.html` માં મૂકો:

```js
const CONFIG = { submitEndpoint: 'અહીં-તમારું-URL', ... };
```

પછી "ફોર્મ સબમિટ કરો" દબાવતા બધી વિગત, ફોટો અને passport copy backend પર જશે.
