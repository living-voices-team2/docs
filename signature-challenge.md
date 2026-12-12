1. The problem:

The obvious approach for Living Voices is to check if a user has permission to access a recording when they request access to one. This, however, does not take into account that if consent for that recording has been revoked when someone like a transcriber or translator is working on it. They may still have access to the recording after consent has been revoked while their token is still valid. The solution is to check access permissions on every request to ensure proper access rules are enforced.

2. The design:

Recording Service controls consent and recording permissions and consent and community relationships are stored in the database.

Recording access is based on these rules:
* Consent must be granted before anyone can access a recording

* Public recordings are accessible to authorized roles

* Private recordings are accessible to committee members and users belonging to an approved community associated with the recording

* Revoking global consent overrides all other permissions.

These rules are in Recording Service's RecordingAccess.java and RecordingService.java. 

Transcription Service and Dictionary Service must call GET /recordings/{id} to verify access. This allows consent changes to take effect immediately. 

3. Evidence:

Integration tests were done with the transcribe and translate workflow to verify that users lose access after consent is revoked. The transcriber and translator used the same JWT before and after consent was revoked

| Test                                 | Result        |
|--------------------------------------|---------------|
| Transcriber access before revocation | 200 OK        |
| Translator access before revocation  | 200 OK        |
| Committee revokes consent            | 200 OK        |
| Transcriber access after revocation  | 403 Forbidden |
| Translator access after revocation   | 403 Forbidden |

The observed revocation times for the transcriber and translator were 26.97 ms and 44.36 ms. Both users were denied access on their first request after consent was revoked.

4. Limits

Our version does not handle requests that are already being processed when consent is revoked. These requests may still complete if access permissions were checked before revocation. Our system also cannot remove content that users have previously loaded and haven't refreshed their page. In the future, we could improve our implementation by handling concurrent requests during consent revocation and performing more extensive testing to identify any loopholes we may have missed in our access control and consent management.