# Microsoft Entra Conditional Access

## Objective

I configured three Conditional Access policies for a pilot group in the Roberts Financial Group lab tenant. The policies modeled an MFA requirement, a block on sign-ins outside the United States, and a compliant-device requirement for macOS. I tested the MFA policy against a real sign-in and used What If to compare policy scope across users, locations, and device platforms. All three policies stayed in Report-only mode.

### Skills Learned

- Scoped Conditional Access policies to a dedicated security group.
- Configured MFA, named-location exclusions, and a platform-specific compliant-device requirement.
- Used sign-in logs to distinguish successful authentication from a policy's report-only result.
- Tested policy scope by changing one sign-in condition at a time.

### Tools Used

- [Microsoft Entra admin center](https://entra.microsoft.com/) to manage users, groups, named locations, and policies.
- [Microsoft 365 admin center](https://admin.microsoft.com/) to activate the Entra ID P1 trial and assign a license to the pilot user.
- [Microsoft Authenticator](https://support.microsoft.com/en-us/authenticator/how-to-add-your-accounts-to-microsoft-authenticator) to register an MFA method for the test account.
- [Microsoft My Apps](https://myapps.microsoft.com/) to generate a real interactive sign-in.
- [Report-only sign-in results](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only) and the [Conditional Access What If tool](https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool) to validate the policies.

- ## Policy Design and Business Justification

The Roberts Financial Group pilot evaluated three decisions about cloud access: how users prove their identity, which sign-in locations fit the operating model, and which devices are suitable for handling company data. I scoped the policies to one pilot group and used Report-only mode to evaluate the proposed controls before enforcement.

| Policy | Business justification | What I verified |
| --- | --- | --- |
| **Require MFA** | A stolen password could let someone impersonate an employee and reach company resources. Requiring a second factor reduces reliance on the password alone. A small pilot lets IT assess the sign-in experience and identify support needs before a wider rollout. | A real My Apps sign-in returned **Report-only: User action required**. What If also showed that the policy matched the pilot user and was out of scope for a user outside the group. |
| **Block access outside the United States** | The simulated pilot team works from the U.S., so sign-ins from abroad fall outside its expected operating pattern. Restricting those sign-ins reduces exposure from locations the team does not normally use. Before enforcement, IT would need to account for approved travel and remote work. | The U.S. simulation was excluded because of **Location**. The Canada simulation matched the **Block access** policy in Report-only mode. |
| **Require a compliant macOS device** | A valid employee sign-in does not establish that the device meets company security requirements. Requiring a compliant Mac supports the business goal of limiting cloud access to devices that meet approved settings, such as disk encryption and minimum OS versions. The macOS scope models a rollout to one device platform first. | What If showed the compliant-device requirement for macOS and listed **Device platform** as the reason the policy did not apply to Windows. The lab verified targeting and the configured requirement. Device enrollment and actual compliance were outside the test scope. |

## Steps

### 1. Scope the MFA pilot and verify a real sign-in

I assigned an Entra ID P1 trial license to Keshawn Bolt and made him the sole member of `RFG-CA-MFA-Pilot`. I scoped `RFG - Require MFA - Pilot` to that group across all resources and selected **Require multifactor authentication**.

<img width="1440" height="814" alt="01-mfa-policy" src="https://github.com/user-attachments/assets/df919785-5285-44e7-84b6-cdfd1de5ef2b" />

*Ref 1. The policy uses Require multifactor authentication and is configured for Report-only.*

I registered Authenticator for Keshawn and signed in to My Apps. His sign-in succeeded. In the corresponding policy details, Entra matched the user and Microsoft Graph resource and reported **Report-only: User action required**. The pilot would have required an additional MFA step for that request if enforced.

<img width="1440" height="811" alt="02-mfa-sign-in" src="https://github.com/user-attachments/assets/348d508a-8482-45c5-af93-9a24529d4b9c" />

*Ref 2. The policy matched the live sign-in and recorded User action required.*

In What If, the MFA policy matched Keshawn. With the same app, browser, and platform, Andrea Jones was out of scope because of the **Users and groups** assignment.

<img width="1149" height="647" alt="03-mfa-what-if" src="https://github.com/user-attachments/assets/68de14f1-f068-44eb-b339-42ec2324d310" />

*Ref 3. The MFA pilot appears under Policies that will apply for the in-scope simulation.*

### 2. Compare sign-ins from the United States and Canada

I created the IP-based named location `RFG - United States`. I then configured `RFG - Block Outside US - Pilot` to include any network or location, exclude that named location, and use **Block access** in Report-only mode.

<img width="1440" height="813" alt="04-us-named-location" src="https://github.com/user-attachments/assets/d76f74fb-5516-48f3-914c-8320f152d2fd" />

*Ref 4. The named location defines the U.S. exception to the block policy.*

I ran What If with the same pilot user, app, browser, and platform, changing the simulated IP and country together. The U.S. run showed **Location** as the reason the policy was out of scope. The Canadian run matched the policy and listed **Block access**.

<img width="1440" height="812" alt="05-us-what-if" src="https://github.com/user-attachments/assets/5ee85fb3-9287-41f1-be63-335cecf4c5eb" />

*Ref 5. The U.S. simulation falls outside the block policy because of Location.*

<img width="1440" height="774" alt="06-canada-what-if" src="https://github.com/user-attachments/assets/4acda707-0915-4a50-b3f2-4b0793df7d3d" />
*Ref 6. The Canada simulation matches the block policy in Report-only mode.*

### 3. Compare macOS and Windows policy scope

I configured `RFG - Require Compliant macOS Device - Pilot` with macOS as the device platform and **Require device to be marked as compliant** as the grant control. I kept macOS in scope and saved the policy in Report-only mode.

<img width="1440" height="771" alt="07-device-policy" src="https://github.com/user-attachments/assets/21f9c678-2a19-4f25-aa5b-258383e516fe" />
*Ref 7. The policy retains the selected platform configuration in Report-only.*

With the same pilot user, app, and client, I ran What If for macOS and Windows. The macOS run matched the policy and showed **Require compliant device**. The Windows run listed **Device platform** as the reason the policy was out of scope. This verified platform targeting and the configured grant control. Actual compliance on an enrolled device was outside the test scope.

<img width="1440" height="773" alt="08-macos-what-if" src="https://github.com/user-attachments/assets/7acecb3f-0fc3-47d8-a056-ed76bf574934" />

*Ref 8. What If returns the compliant-device grant control for the macOS simulation.*

<img width="1440" height="770" alt="09-windows-what-if" src="https://github.com/user-attachments/assets/9825086d-37f3-4a8f-b64a-4c06a18a151e" />

*Ref 9. What If lists Device platform as the reason the policy falls outside scope for Windows.*
