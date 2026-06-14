# Vineeth Portfolio — Firebase Cloud Sync

## 📁 Two Versions

### **vineeth_portfolio_firebase.html** (Use NOW)
✅ Works immediately — no Firebase setup needed  
- IndexedDB + localStorage (offline-capable)
- Login: `vineeth00701@gmail.com` / `vineeth@01`
- Perfect for testing locally

### **vineeth_portfolio_firebase_CLOUD.html** (Use AFTER Firebase)
✅ True cross-device sync via Firebase  
- Firestore + Cloud Storage
- Data persists across all devices
- Requires valid Firebase config (won't run without it)

---

## 🚀 Two Paths

**Path A: Start Local (5 min)**
1. Open `vineeth_portfolio_firebase.html`
2. Login with email/password above
3. Upload, edit, test — everything works
4. Later upgrade to Firebase when ready

**Path B: Set Up Firebase Now (5 min)**
1. Follow `FIREBASE_SETUP_GUIDE.md`
2. Get your config from Firebase Console
3. Paste into `vineeth_portfolio_firebase_CLOUD.html`
4. Cross-device sync works immediately!

---

## ☁️ What Syncs to Cloud

Once Firebase is set up:
- Profile picture (Cloud Storage)
- Skills list (Firestore)
- Categories (Firestore)
- Certificates (Storage + Firestore)

All changes appear on other devices instantly.

---

## 🔐 Security

- **Public read** — anyone sees your portfolio
- **Admin write** — only you can edit (email + password)
- Rules included and ready to deploy

---

**Start with `vineeth_portfolio_firebase.html` now, upgrade later!**
