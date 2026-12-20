# J K Rao Farms – PhonePe (Indus Appstore) Repository

આ અલગ Repository ફક્ત **PhonePe (Indus Appstore)** ના `.aab` build અને release માટે છે.
મૂળ Direct APK repository (`virendrasinhrao/jk-rao-farms`) અને તેના `build-apk.yml` / `index (55).html` માં કોઈ ફેરફાર થતો નથી.

## Repository Structure
- `index.html` — PhonePe store માટે તૈયાર થયેલું HTML (Optional Update modal, `Later` થી એપ ચાલુ રહે, HTTPS listing URL ન મળે ત્યાં સુધી `Update Now` disabled/hidden).
- `app-update.json` — Optional update manifest (`phonepeStoreUrl` ખાલી રાખેલ છે).
- `.github/workflows/build-phonepe-store.yml` — Node 20, Java 17 અને Capacitor 6 સાથે PhonePe `.aab` workflow (`REQUEST_INSTALL_PACKAGES` દૂર કરવાની ચકાસણી સાથે).
- `backend/Code.gs-MASTER-OWNER-ISOLATION-PATCH.txt` — Master Owner Data Isolation માટે server-side patch.

## GitHub પર નવી Repo કેવી રીતે બનાવવી?
1. GitHub પર **New repository** બનાવો (દા.ત. `jk-rao-farms-phonepe`).
2. આ ZIP માંથી બધી ફાઇલો extract કરીને નવી repo માં push/upload કરો.
3. GitHub Secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`) સેટ કરો.
4. **Actions → Build J K Rao Farms - PhonePe Store (AAB) → Run workflow** ચલાવો.
