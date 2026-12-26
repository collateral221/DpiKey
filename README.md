# DpiKey

Change your Logitech mouse DPI and polling rate with a keyboard button.

Download the latest **DpiKey.exe** from the [Releases](https://github.com/collateral221/DpiKey/releases/latest) page and run it. First launch opens a setup window where you pick a mouse, a button, and the DPI / polling-rate steps to cycle.

DpiKey updates itself automatically when a new release is published here.

## If Windows blocks it

DpiKey is a brand-new, unsigned program, so Windows may warn about it or delete it the first time you run it. It is a false alarm, not a virus (the source is right here in this repo). Here is how to allow it.

### 1. Run it past SmartScreen
If you see a blue **"Windows protected your PC"** box: click **More info**, then **Run anyway**.

### 2. Get the file back if Defender deleted it
1. Open **Windows Security** (search it in the Start menu).
2. Go to **Virus & threat protection -> Protection history**.
3. Find the DpiKey item, open it, and choose **Restore** (or **Allow on device**).

### 3. Allow it permanently so it stops getting deleted
Restoring alone is not always enough - Defender can flag it again. Adding an **exclusion** tells Windows to leave DpiKey alone for good. Pick either way:

**The easy way (Windows Security):**
1. **Windows Security -> Virus & threat protection -> Manage settings**.
2. Scroll to **Exclusions -> Add or remove exclusions -> Add an exclusion -> File**.
3. Select your **DpiKey.exe**. (Click **Yes** on the admin prompt.)

**The one-command way (PowerShell as Administrator):**
Right-click Start -> **Terminal (Admin)** or **PowerShell (Admin)**, then paste the path to where you keep DpiKey.exe:
```powershell
Add-MpPreference -ExclusionPath "C:\Path\To\DpiKey.exe"
```

Both just add DpiKey to Windows' allow list on your own PC - the same thing you would do by hand. Nothing here disables your antivirus.

## Help clear the false alarm for everyone

Because the detection is a mistake, you can report it to Microsoft and they will usually clear it for all users:

1. Go to the [Microsoft false-positive submission page](https://www.microsoft.com/en-us/wdsi/filesubmission).
2. Upload **DpiKey.exe**, choose **Software developer** (or Home user), and mark it as an **incorrect detection / false positive**.
3. Link this repository as the source.

Once Microsoft reviews it, Defender stops flagging that build. Code-signing the app with a paid certificate would prevent the warnings up front; until then the steps above are the fix.