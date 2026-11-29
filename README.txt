SCHOOLTRACK EAPIHS — TWO MODES + SMART ITEM SCANNER

CONTENTS
- Guest Mode: view dashboard and inventory only.
- Admin Mode: add/edit/delete inventory, borrow/return items, track repair and missing/found items, submit reports, view history, backup/restore, and export CSV.
- Category-first item selection: choose an equipment category, then the Specific Item dropdown shows only items in that category. The form does not show technical category-level labels.
- Smart Photo Scanner: upload/take a photo and estimate the number of visible chairs. After administrator confirmation, the detected quantity is added to the matching item and location, or a new record is created.
- Dashboard totals: total, available, borrowed, repair, missing.
- Local storage, maroon and green theme, Times New Roman, click sound, dark mode, PWA/offline app shell.

IMPORTANT SCANNER NOTES
The scanner uses TensorFlow.js and the COCO-SSD Lite object-detection model in the browser. The first scan needs an internet connection to download the model and libraries. Once loaded, image detection runs in the browser; the selected photo is not sent to a SchoolTrack server. A chair detection is an estimate, not a guaranteed count. Overlapping, hidden, distant, or poorly lit chairs can be missed. The model detects the general class “chair”; it cannot guarantee that an object is specifically a monoblock chair. Always inspect the photo and confirm the count before adding stock.

ACCESS AND DATA LIMITATIONS
There is no login, password, Firebase, or Supabase. Guest and Admin are separate app modes, but Admin Mode is NOT password-protected: anyone who can open the app can choose Admin Mode. This is a mode switch for convenience, not secure access control. Do not use it to protect confidential records.

Inventory, reports, and history are stored only in the browser/device that is using the app. They do not automatically sync to other phones. Use Download Backup regularly and keep the backup file safe. Clearing browser/site data may erase local records.

GITHUB PAGES / INSTALLATION
1. Extract this ZIP.
2. Upload all files together to the root of your GitHub repository (keep the file names and folder level unchanged).
3. Enable GitHub Pages for the repository if it is not already enabled.
4. Open the published HTTPS website on the phone.
5. Choose Guest Mode or Admin Mode.
6. For the scanner, allow camera/photo access and use a clear photo. The first scan needs internet.
7. In Chrome, use the browser menu and choose Install app or Add to Home screen if offered.

This package has not been live-tested on your specific Android phone or GitHub Pages deployment. Test the scanner with actual school photos before using its count for official inventory.

UPDATED ADD ITEM CATEGORIES
ICT Equipment, Furniture, Electrical Equipment, Classroom Supplies, Sports Equipment, Cleaning Equipment, Maintenance Tools, Laboratory Equipment, Library Resources, and Safety and First Aid. Select a category first; the Specific Item dropdown then shows only matching items. A short branded loading animation appears when the app starts.
