# 🏥 Hospital Management System

## 📦 What's Included

This folder contains everything you need to deploy a complete hospital management system.

### Files:
- **index.html** - Main website (Patient Kiosk + Admin Dashboard)
- **README.md** - This file (instructions)

---

## 🚀 DEPLOYMENT STEPS

### Deploy to Netlify (EASIEST - 30 seconds)

1. **Go to:** https://app.netlify.com/drop

2. **Drag this entire folder** to the upload area

3. **Wait 10 seconds** - Your site is live!

4. **Get your link:** `https://random-name.netlify.app`

5. **Share this link** with everyone!

---

## 🎯 HOW TO USE THE WEBSITE

### For Patients:
1. Open the website
2. You'll see "Patient Kiosk" (default view)
3. Fill in the registration form
4. Select an available room (green)
5. Click "Book Room"
6. Get your token number!

### For Admin/Staff:
1. Open the same website
2. Click "🔒 Admin Dashboard" button (top right)
3. Enter password: **admin123**
4. See all rooms, bookings, and statistics
5. Release rooms when consultations are complete
6. Click "Logout" when done

---

## 🔐 CHANGE ADMIN PASSWORD

To change the default password:

1. Open `index.html` in any text editor (Notepad, VS Code, etc.)
2. Find this line (around line 612):
   ```javascript
   const ADMIN_PASSWORD = 'admin123'; // Change this!
   ```
3. Change to your password:
   ```javascript
   const ADMIN_PASSWORD = 'yourpassword123';
   ```
4. Save the file
5. Re-upload to Netlify

---

## ✨ FEATURES

### Patient Kiosk:
- ✅ Self-service registration
- ✅ Real-time room availability
- ✅ Instant token generation
- ✅ Visual feedback (colors)
- ✅ Mobile-friendly

### Admin Dashboard:
- ✅ Password protected
- ✅ Live statistics (total patients, revenue, available rooms)
- ✅ Room management
- ✅ Patient details
- ✅ Booking history
- ✅ Release controls
- ✅ Real-time sync

### Security:
- ✅ Admin section hidden behind password
- ✅ Patients cannot see admin controls
- ✅ Secure logout
- ✅ Session-based access

---

## 🔄 REAL-TIME SYNC

The system updates automatically every second when:
- ✅ Patient books a room
- ✅ Admin releases a room
- ✅ Multiple tabs are open
- ✅ Works on same browser/computer

**Note:** For true cross-device sync (tablets, phones in different locations), you need PHP hosting. Contact support for upgrade.

---

## 📱 SHARING YOUR WEBSITE

After deployment, you'll get a link like:
`https://hospital-system-abc123.netlify.app`

### Share this link:
- **With Patients:** For self-service registration
- **With Staff:** They can access admin view with password
- **On Social Media:** Share for online bookings
- **As QR Code:** Use qr-code-generator.com

---

## 💡 PRO TIPS

### For Reception:
- Keep website open on reception computer
- Leave it on "Patient Kiosk" view
- Patients can self-register
- Staff can switch to admin view when needed

### For Tablets:
- Set up a tablet at reception
- Lock browser to kiosk mode
- Patients use for walk-in registration

### For QR Codes:
1. Go to: https://qr-code-generator.com
2. Enter your Netlify link
3. Download QR code
4. Print and display at hospital entrance

---

## 🆘 TROUBLESHOOTING

### Website not updating?
- Wait 1-2 seconds (auto-sync)
- Refresh the page
- Check internet connection

### Can't login to admin?
- Default password: **admin123**
- Check if you changed it in code
- Password is case-sensitive

### Room stuck as occupied?
- Admin can manually release
- Use "Release All Rooms" button
- Refresh page if needed

---

## 📊 STATISTICS

The system tracks:
- Total patients registered
- Active consultations
- Revenue generated (₹)
- Available rooms
- Complete booking history

---

## 🎨 CUSTOMIZATION

Want to customize?
- **Change password:** Edit line 612 in index.html
- **Change colors:** Edit CSS styles (lines 10-400)
- **Add rooms:** Edit JavaScript (lines 650-655)
- **Change fees:** Edit department dropdown (lines 350-360)

---

## 📞 SUPPORT

Need help?
- Check this README first
- Test locally before deploying
- Verify password is correct
- Make sure using latest browsers

---

## 🔄 UPDATING THE WEBSITE

To update:
1. Edit `index.html` locally
2. Test changes in browser
3. Go to Netlify dashboard
4. Drag the updated folder
5. Website updates instantly!

---

## ✅ CHECKLIST AFTER DEPLOYMENT

- [ ] Website opens correctly
- [ ] Can register a patient
- [ ] Can select and book a room
- [ ] Admin login works with password
- [ ] Can see bookings in admin view
- [ ] Can release rooms
- [ ] Sync works between tabs
- [ ] Shared link with team

---

## 🎉 YOU'RE READY!

Your hospital management system is ready to use!

**Next Steps:**
1. Deploy to Netlify (30 seconds)
2. Test the website
3. Change admin password
4. Share the link
5. Start using!

---

**Made with ❤️ for efficient hospital management**
