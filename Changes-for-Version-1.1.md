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
* FAU_GEN.1. Changes reflect the new audit table structure and appendix structure.
* FAU_GEN.1. Presentation of audit events from Functional Packages.
* FCS_CKM.1. Key generation. Allows FFC key generation schemes to align with something. 
* FCS_CKM.2. Key establishment. Added DH Group 14. Clarified RSA. Removed 800-56B.
* FCS_COP.1/UDE. Added AES-CTR back in as selection. Needed for SSH.
* FDP_PPR_EXT.1 Physical Platform Resource Controls. App Note clarification what goes in the assignments.

* FDP_RIP_EXT.2 Need to discuss changes. 

A Guest VM is created.  The evaluator should allocate a new disk of size Y and prefill it with non-zero data.  Without attaching this disk to the guest VM, this disk should be destroyed and returned back to the hypervisor's allocation pool.  The evaluator should then allocate a new disk of size X << Y and associate it with the Guest VM attached as read-only.  Without partitioning or formatting the disk, the evaluator (as a privileged guest VM user) will directly dump the device of the second disk and determine whether the bits have been set to all zero or not.

* FDP_VMS_EXT.1 VM Separation. VM-to-VM data transfer must be configurable. No longer an attestation requirement. Explain how data transfer is prevented outside of the mechanism in 1.1. Test the ability to enable/disable the mechanisms. Merged with MSA.
* FDP_VNC_EXT.1 Virtual Networking. No more attestation. TSS clarified.
* FIA_AFL_EXT.1 This does not catch multiple login failures using certs. Do we want this?
* FPT_DVD_EXT.1 Is this clear? 
* FPT_HCL_EXT.1 No end of trouble with this one.
* FMT_MSA_EXT.1 Default Data Sharing Configuration. No sharing by default. Tight with FDP_VMS_EXT. - REMOVED comb w/ VMS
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

 

