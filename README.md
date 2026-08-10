import { initializeApp } from "https://www.gstatic.com/firebasejs/12.1.0/firebase-app.js";
import {
  getAuth, RecaptchaVerifier, signInWithPhoneNumber, onAuthStateChanged, signOut
} from "https://www.gstatic.com/firebasejs/12.1.0/firebase-auth.js";
import {
  getFirestore, doc, getDoc, setDoc, updateDoc, increment
} from "https://www.gstatic.com/firebasejs/12.1.0/firebase-firestore.js";

// अपनी Firebase Console की Web App config यहाँ डालें.
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.firebasestorage.app",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);

let confirmationResult = null;
let recaptchaVerifier = null;

const $ = id => document.getElementById(id);

function setupRecaptcha() {
  if (!recaptchaVerifier) {
    recaptchaVerifier = new RecaptchaVerifier(auth, "recaptcha", { size: "normal" });
  }
}

$("sendOtp").onclick = async () => {
  try {
    setupRecaptcha();
    const phone = $("phone").value.trim();
    confirmationResult = await signInWithPhoneNumber(auth, phone, recaptchaVerifier);
    $("loginMsg").textContent = "OTP भेज दिया गया है।";
  } catch (e) {
    $("loginMsg").textContent = e.message;
  }
};

$("verifyOtp").onclick = async () => {
  try {
    if (!confirmationResult) throw new Error("पहले OTP भेजें।");
    await confirmationResult.confirm($("otp").value.trim());
  } catch (e) {
    $("loginMsg").textContent = e.message;
  }
};

onAuthStateChanged(auth, async user => {
  if (!user) {
    $("login").classList.remove("hidden");
    $("home").classList.add("hidden");
    return;
  }
  $("login").classList.add("hidden");
  $("home").classList.remove("hidden");
  $("userPhone").textContent = user.phoneNumber || user.uid;
  await loadWallet(user.uid);
});

async function loadWallet(uid) {
  const ref = doc(db, "users", uid);
  const snap = await getDoc(ref);
  if (!snap.exists()) {
    await setDoc(ref, { balance: 0, createdAt: Date.now() });
    $("balance").textContent = "0";
  } else {
    $("balance").textContent = snap.data().balance || 0;
  }
}

// Demo reward: केवल ₹10–₹20 के बीच।
// Production में reward server-side Cloud Function से देना चाहिए,
// ताकि कोई user browser बदलकर balance न बढ़ा सके.
$("claim").onclick = async () => {
  const user = auth.currentUser;
  if (!user) return;
  const reward = Math.floor(Math.random() * 11) + 10; // 10..20
  const ref = doc(db, "users", user.uid);
  try {
    await updateDoc(ref, { balance: increment(reward) });
    await loadWallet(user.uid);
    $("rewardMsg").textContent = `आज का reward: ₹${reward}`;
  } catch (e) {
    $("rewardMsg").textContent = e.message;
  }
};

$("logout").onclick = () => signOut(auth);
