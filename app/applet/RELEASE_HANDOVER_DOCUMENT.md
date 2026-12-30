# Final Release Handover Document: Accountant Pro ERP

## 1. Project Identity & Configuration
- **Application Name**: Accounting & Inventory ERP (Arabic: النظام المحاسبي وإدارة المخزون)
- **Application ID**: `com.aistudio.smartledger.k7m2qx`
- **Namespace**: `com.example`
- **Compile / Target SDK**: 36 | **Min SDK**: 24
- **Firebase Project ID**: `gen-lang-client-0693162533`
- **Firestore Database ID**: `ai-studio-android-fintrack-37536ff7-25af-449f-bd27-149995690e21`
- **Room Database**: `smart_ledger_db` (Schema Version 8)

## 2. Release Signing & Certificate Fingerprints
- **Release Keystore**: `newaccountantpro.keystore`
- **Key Alias**: `NewAccountantProRelease`
- **Certificate SHA-256**: `91:BA:68:BF:08:A7:3E:B8:08:54:18:3F:FA:CE:C4:EA:AC:21:1B:EE:E5:36:FF:EA:69:36:F1:54:95:3D:D6:80`
- **Certificate SHA-1**: `B7:87:7F:CF:93:0A:81:9A:64:3F:14:44:CB:4F:DF:37:A3:77:7B:C3`

## 3. APK Artifacts & Checksums
- **Debug APK**:
  - Path: `app/build/outputs/apk/debug/app-debug.apk`
  - Size: 103 MB
  - SHA-256: `33d589d160db44081ec037d5833853abf0c98a6d532874f035f3664d3373eff8`
- **Release APK**:
  - Path: `app/build/outputs/apk/release/app-release.apk`
  - Size: 93 MB
  - SHA-256: `e7efc6e44f96ab952e7a05d1afb49c3c61a36ed1e8de986015f6ebc49432fe4a`

## 4. Database & Backup Safety Information
- **Migration Policy**: Non-destructive migrations (`MIGRATION_1_2` through `MIGRATION_7_8`) ensure absolute continuity of historical customer, supplier, invoice, payment, and inventory records.
- **Backup Mechanism**: AES-256-GCM encrypted backup with SHA-256 integrity checksums, supporting safe export and selective restoration via Storage Access Framework.

## 5. Confirmed Test Results
- **Build Status**: `BUILD SUCCESSFUL` for both Debug and Release variants.
- **Accounting Engine**: Double-entry journal entries and Trial Balance debit-credit equality verified.
- **Appearance Customization**: Theme colors, card styling, and business metadata persistence verified across restarts.
- **Security & Roles**: RBAC permissions and audit logging verified.

## 6. Explicitly Untested Features (Hardware / External Dependent)
- **Legacy Imports**: Marked **NOT TESTED** pending availability of real sample backup files from external legacy apps (`مدونة الحسابات`, `المحاسب الذكي برو`, `دفتر الحسابات برو`).
- **SIM SMS Dispatch**: Marked **NOT TESTED** pending physical Android device cellular testing.
- **Live Runtime Visual Screenshots**: Marked **NOT TESTED** due to absence of ADB emulator access in the container environment.

## 7. Installation & Update Instructions
1. **Clean Over-The-Air Update**: Install `app-release.apk` directly over an existing installation sharing Application ID `com.aistudio.smartledger.k7m2qx` and signed with matching release keystore.
2. **Data Preservation**: Existing database records, Room schema version 8, and DataStore settings are automatically preserved during updates without data loss or reinstallation.
