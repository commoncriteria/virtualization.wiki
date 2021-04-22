**Changes for Version 1.1**

Reflects changes since the changes made in response to the last round of comments in December.

***Front Matter***

* Sec 1.3.4. Vendor Attestation removed
* Sec 2. Conformance Claims. Now claims FPs for TLS and SSH.
* Threats. T.3P_SOFTWARE, T.VMM_COMPROMISE, T.WEAK_CRYPTO. Re-worded to include consequences.
* Assumptions: A.COVERT_CHANNELS. Sufficient assurance relative to the value of the assets. - REMOVED
* Security Objectives. O.AUDIT. 

***Security Functional Requirements***

* Audit table presentation
* X FAU_GEN.1. Changes reflect the new audit table structure and appendix structure.
* X FAU_GEN.1. Presentation of audit events from Functional Packages.
* X FCS_CKM.1. Key generation. Allows FFC key generation schemes to align with something. 
* X FCS_CKM.2. Key establishment. Added DH Group 14. Clarified RSA. Removed 800-56B.
* X FCS_COP.1/UDE. Added AES-CTR back in as selection. Needed for SSH.
* X FDP_PPR_EXT.1 Physical Platform Resource Controls. App Note clarification what goes in the assignments.
* X FDP_RIP_EXT.2 Edited as discussed on 4/15 call.  

* FDP_VMS_EXT.1 VM Separation. VM-to-VM data transfer must be configurable. No longer an attestation requirement. Explain how data transfer is prevented outside of the mechanism in 1.1. Test the ability to enable/disable the mechanisms. Merged with MSA.
* FDP_VNC_EXT.1 Virtual Networking. No more attestation. TSS clarified.
* FIA_AFL_EXT.1 This does not catch multiple login failures using certs. Do we want this?

* O FPT_DVD_EXT.1 Added PCI Bus to kinds of interfaces to test.

* FPT_HCL_EXT.1 No end of trouble with this one.
* FMT_MSA_EXT.1 Default Data Sharing Configuration. No sharing by default. Tight with FDP_VMS_EXT. - REMOVED comb w/ VMS
* FMT_SMO_EXT.1 Two things: Definitions of logical network seems wrong. Update AppNote and tests to cover the case of VMs being transmitted over management networks (either for backup, live migration, or deployment). Because VMs may contain user data, and because they are probably not separated logically or physically from networks that carry other VMs. So, VMs should be encrypted when transferred over a management network.
* FPT_TUD_EXT.1 Clarification of when to include X509 requirements. For automation. Tightened up.
* FPT_VDP_EXT.1. Virtual Device Parameters. No more attestation. TSS: Describe expected behavior. Tests: Call with an out of range value. Make sure it's caught.
* FPT_VIV_EXT.1. VMM Isolation from VMs. No more attestation. No tests. TSS only.
* FTP_ITC_EXT.1. Specific selections for certificate-based authentication.
* FCS_IPSEC_EXT. Updated to conform to vpnclient. 

***Appendixes***

* Now has an Extended Component Definition Appendix.
* Implicitly satisfied requirements appendix
* There will probably be a "Rules" Appendix.

***Server Virtualization Module***

* Audit event for FMT_MOF_EXT.1 requires report of attempts to invoke management functions. Identity of actor. Success or failure.

***Client Virtualization Module***
* Same

 

