# Temporary Persistence and Session Management in ZiphraIdEncoder

## Overview

ZiphraIdEncoder provides a secure mechanism to obfuscate real database IDs by encoding and mutating them into session-specific identifiers. This prevents clients from seeing true IDs, enhances security, and introduces session-unique ID mappings.

To improve fault tolerance and maintain session continuity, the system optionally supports **Temporary Persistence** using MongoDB. This persistence stores the last session state, allowing backend modules to recover seamlessly from failures or restarts without interrupting user sessions.

---

## Session Lifecycle

### Session Initialization (Login)

- When a user logs in, a new session is created.
- Session state includes:
  - Random seeds for ID ordering and mutation (`ziphraIdOrderSeed`, `orderRamdomNumber`).
  - Mutation maps (`porLetra`, `porNro`) used by `MutateDigitUtil`.
  - The encoding base and other cryptographic parameters.
- If persistence is enabled, this state is saved to MongoDB to ensure durability.
- This setup guarantees that all obfuscated IDs are consistent for the session but differ between sessions.

### Active Session Operation

- Throughout the session, all ID transformations (encryption, mutation, mixing) rely on the in-memory session state.
- When the backend receives requests with obfuscated IDs, it decodes them by applying the inverse transformations using the session state.
- If any backend module fails or restarts unexpectedly, it retrieves the session state from MongoDB (if persistence is enabled).
- This recovery process allows the session to continue without data loss or client-side disruptions.

### Session Termination (Logout)

- Upon logout, all session-related data is immediately erased from both memory and MongoDB.
- This action ensures no residual mappings or keys remain that could compromise security.
- Subsequent sessions receive fresh seeds and mappings, preventing ID reuse or prediction.

---

## Configuration

The temporary persistence behavior is controlled by a configuration flag, commonly named `persistSession` (boolean):

| Value  | Behavior                                                              |
|--------|-----------------------------------------------------------------------|
| true   | Session state is saved to and restored from MongoDB for fault tolerance. |
| false  | Session state is kept in memory only; no persistence is used.         |

When `persistSession` is set to `true`, all session state updates (including ID mutation maps and seeds) are synchronized to MongoDB in real time or at appropriate intervals.

---

## Technical Components Involved

- **ZiphraIdEncoder**: Main class responsible for encoding and decoding IDs with session-specific logic.
- **MutateDigitUtil**: Handles character-level mutation mappings for ID obfuscation.
- **MathBaseConverter**: Converts IDs between numeric and alphanumeric representations.
- **MixBytesUtil**: Applies mixing (permutation) to byte arrays as part of encryption/decryption.
- **AESToUse**: Interface/class managing AES encryption and decryption.
- **MongoDB**: External datastore used optionally for session state persistence.

---

## Security and Usability Advantages

- **Enhanced Security**: Real database IDs are never exposed to clients; all identifiers are unique per session.
- **Session Isolation**: Different sessions produce different ID mappings even for the same database entity.
- **Fault Tolerance**: Persistence allows backend recovery without forcing clients to reauthenticate or lose session continuity.
- **Complete Cleanup**: Upon logout, all session data including persisted states are purged, preventing leakage or replay attacks.

---

## Summary of Session State Flow

| Event           | Action                                              | Persistence Layer                      |
|-----------------|-----------------------------------------------------|--------------------------------------|
| Login           | Create fresh session seeds and mutation maps        | Save to MongoDB if enabled            |
| During Session  | Encode and decode IDs using in-memory session state | Update MongoDB with changes if enabled |
| Backend Restart | Reload session state from MongoDB                    | Restore in-memory state from persisted data |
| Logout          | Delete all session data                              | Remove from MongoDB and memory        |

---

## Additional Notes

- The system assumes that clients never store or reuse real IDs and always operate using obfuscated IDs.
- The `encryptIds` flag globally enables or disables the entire encoding/decoding mechanism.
- The annotations `@ZiphraId` and `@ZiphraIdOrder` mark fields to apply simple obfuscation or order-preserving obfuscation, respectively.
- Mutation mappings (`porLetra` and `porNro`) are regenerated per session and kept secret to prevent reverse engineering.
- Performance considerations include balancing frequency of persistence updates with system load.

---

## Conclusion

ZiphraIdEncoder’s temporary persistence mechanism provides a robust, secure, and fault-tolerant way to maintain session-specific ID obfuscations. By combining in-memory speed with optional MongoDB durability, it supports seamless client experiences even during backend disruptions, while guaranteeing security through per-session unique ID encodings and comprehensive cleanup on logout.
