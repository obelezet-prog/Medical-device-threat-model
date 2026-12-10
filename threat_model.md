# STRIDE Threat Model: Connected Insulin Pump

## 1. System Overview
The device is a wearable insulin pump that communicates via Bluetooth Low Energy (BLE) to a patient's mobile app. The mobile app syncs data to a cloud server for the patient and their doctor to view.
*   **Assets to protect:** Patient safety (dosage integrity), personal health information (PHI), device battery life, and cloud authentication tokens.
*   **Trust Boundaries:** The BLE connection between the pump and the phone; the internet connection between the phone and the cloud.

## 2. STRIDE Analysis
*Note: STRIDE stands for Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege.*

### S - Spoofing (Pretending to be someone/something else)
*   **Threat:** An attacker spoofs the BLE signal of the insulin pump, tricking the mobile app into connecting to a malicious device that sends fake data.
*   **Mitigation:** Implement mutual authentication (the pump must verify the phone, and the phone must verify the pump) using BLE pairing and strong encryption.

### T - Tampering (Modifying data)
*   **Threat:** A man-in-the-middle (MitM) attack intercepts the BLE communication and alters the insulin dosage command from "1 unit" to "10 units."
*   **Mitigation:** Digitally sign all dosage commands so the pump can verify they haven't been altered.

### R - Repudiation (Denying an action was taken)
*   **Threat:** An attacker changes the dosage and deletes the log file, so there is no proof of the malicious action.
*   **Mitigation:** Use append-only, cryptographically signed audit logs that cannot be deleted by the user or attacker.

### I - Information Disclosure (Exposing data)
*   **Threat:** The mobile app stores unencrypted health data locally. If the phone is lost, anyone can read the patient's glucose levels and insulin history.
*   **Mitigation:** Encrypt all PHI (Personal Health Information) at rest on the mobile device using iOS Keychain or Android Keystore.

### D - Denial of Service (Making the system unavailable)
*   **Threat:** An attacker floods the pump with BLE connection requests, draining the battery or causing the device to freeze, preventing the patient from receiving insulin.
*   **Mitigation:** Implement rate-limiting and connection timeouts on the pump's BLE module.

### E - Elevation of Privilege (Gaining unauthorized access)
*   **Threat:** A vulnerability in the cloud API allows an attacker to bypass authentication and gain admin access to the patient's cloud dashboard, allowing them to view or alter prescription settings.
*   **Mitigation:** Implement Role-Based Access Control (RBAC) and strict API input validation.

## 3. Clinical Impact Analysis (Biochemistry Context)
*This is where your unique background shines.*
*   **Hypoglycemia Risk:** If a Tampering attack causes an overdose of insulin, the patient's blood glucose will drop rapidly, leading to severe hypoglycemia, seizures, and potential coma.
*   **Data Integrity Impact:** Altered glucose readings can cause the patient to administer incorrect doses manually.sss