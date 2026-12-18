7 CLUB - Firebase Starter (अभी लाइव earning app नहीं)

इस ZIP में:
1. index.html - Firebase Phone OTP login का शुरुआती पेज
2. firebase-config.js - Firebase Web App config भरने की जगह
3. firestore.rules - सदस्य अपने खाते का सीमित डेटा पढ़ सकता है; points बदल नहीं सकता

जरूरी:
- Firebase Console > Project settings > Your apps में Web App config लेकर firebase-config.js में भरें।
- Firebase Authentication में Phone provider चालू रखें और Authorized domains में bhaukalraj.github.io हो।
- Firestore Database पहले से मौजूद होना चाहिए।
- firestore.rules को Firebase Console के Rules टैब में सावधानी से लागू/Publish करें। इससे मौजूदा अन्य collections की access बंद रह सकती है; पहले backup और समीक्षा करें।
- GitHub Pages पर index.html और firebase-config.js एक ही folder में होने चाहिए।
- OTP/SMS पर Firebase/Google की billing, quota, country policy लागू हो सकती है।
- यह starter केवल फोन OTP login और user profile creation दिखाता है। इसमें admin role, automatic task verification, ads, points awarding, wallet withdrawal या payment शामिल नहीं हैं।
- वास्तविक points/withdrawals के लिए trusted backend (जैसे Cloud Functions) और वास्तविक revenue source चाहिए। कभी भी client-side code से points/admin role सुरक्षित न मानें।
- Firebase config की public web values कोई password नहीं हैं, फिर भी API restrictions और authorized domains लगाएँ। Service account private key कभी वेबसाइट या chat में न डालें।
