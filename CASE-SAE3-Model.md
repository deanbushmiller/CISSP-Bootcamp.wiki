h2
20180530
<p></p>
<p><br>Source: https://docs.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control?redirectedfrom=MSDN<br></p>

<p>All content is the property of the original sourced author – Case concept is Property of ExpandingSecurity.com please see VMLT.com website for input of case data and analysis techniques.</p>
<p>NOTE: Which model does this case describe? (NOT MAC/DAC/RBAC)</p>
<ol>
    <li>Mandatory Integrity Control (MIC) provides a mechanism for controlling access to securable objects. This mechanism is in addition to discretionary access control and evaluates access before access checks against an object's <a href="https://docs.microsoft.com/windows/desktop/SecGloss/d-gly"
            data-linktype="external"><em>discretionary access control list</em></a> (DACL) are evaluated.</li>
    <li>MIC uses integrity levels and mandatory policy to evaluate access. <a href="https://docs.microsoft.com/windows/desktop/SecGloss/s-gly" data-linktype="external"><em>Security principals</em></a> and securable objects are assigned integrity levels that
        determine their levels of protection or access. For example, a principal with a low integrity level cannot write to an object with a medium integrity level, even if that object's DACL allows write access to the principal.</li>
    <li>Windows defines four integrity levels: low, medium, high, and system. Standard users receive medium, elevated users receive high. Processes you start and objects you create receive your integrity level (medium or high) or low if the executable file's
        level is low; system services receive system integrity. Objects that lack an integrity label are treated as medium by the operating system; this prevents low-integrity code from modifying unlabeled objects. Additionally, Windows ensures that processes
        running with a low integrity level cannot obtain access a process which is associated with an app container.</li>
    <li><b>Integrity Labels</b></li>
    <li>Integrity labels specify the integrity levels of securable objects and security principals. Integrity labels are represented by <a href="https://docs.microsoft.com/windows/desktop/SecGloss/i-gly" data-linktype="external"><em>integrity SIDs</em></a>.
        The integrity SID for a securable object is stored in its <a href="https://docs.microsoft.com/windows/desktop/SecGloss/s-gly" data-linktype="external"><em>system access control list</em></a> (SACL). The SACL contains a <a href="https://docs.microsoft.com/en-us/windows/desktop/api/Winnt/ns-winnt-system_mandatory_label_ace"
            data-linktype="absolute-path"><strong>SYSTEM_MANDATORY_LABEL_ACE</strong></a> <a href="https://docs.microsoft.com/windows/desktop/SecGloss/a-gly" data-linktype="external"><em>access control entry</em></a> (ACE) that in turn contains the integrity
        SID. Any object without an integrity SID is treated as if it had medium integrity.</li>
    <li>The integrity SID for a security principal is stored in its access token. An access token may contain one or more integrity SIDs.</li>
    <li>For detailed information about the defined integrity SIDs, see <a href="https://docs.microsoft.com/en-us/windows/win32/secauthz/well-known-sids" data-linktype="relative-path">Well-known SIDs</a>.</li>
    <li><b>Process Creation</b></li>
    <li>When a user attempts to launch an executable file, the new process is created with the minimum of the user integrity level and the file integrity level. This means that the new process will never execute with higher integrity than the executable file.
        If the administrator user executes a low integrity program, the token for the new process functions with the low integrity level. This helps protect a user who launches untrustworthy code from malicious acts performed by that code. The user data,
        which is at the typical user integrity level, is write-protected against this new process.</li>
    <li><b>Mandatory Policy</b></li>
    <li>The <a href="https://docs.microsoft.com/en-us/windows/desktop/api/Winnt/ns-winnt-system_mandatory_label_ace" data-linktype="absolute-path"><strong>SYSTEM_MANDATORY_LABEL_ACE</strong></a> ACE in the SACL of a securable object contains an access mask
        that specifies the access that principals with integrity levels lower than the object are granted. The values defined for this access mask are <strong>SYSTEM_MANDATORY_LABEL_NO_WRITE_UP</strong>, <strong>SYSTEM_MANDATORY_LABEL_NO_READ_UP</strong>,
        and <strong>SYSTEM_MANDATORY_LABEL_NO_EXECUTE_UP</strong>. By default, the system creates every object with an access mask of <strong>SYSTEM_MANDATORY_LABEL_NO_WRITE_UP</strong>.</li>
    <li>Every access token also specifies a mandatory policy that is set by the <a href="https://docs.microsoft.com/windows/desktop/SecGloss/l-gly" data-linktype="external"><em>Local Security Authority</em></a> (LSA) when the token is created. This policy
        is specified by a <a href="https://docs.microsoft.com/en-us/windows/desktop/api/Winnt/ns-winnt-token_mandatory_policy" data-linktype="absolute-path"><strong>TOKEN_MANDATORY_POLICY</strong></a> structure associated with the token. This structure
        can be queried by calling the <a href="https://msdn.microsoft.com/en-us/library/Aa446671(v=VS.85).aspx" data-linktype="external"><strong>GetTokenInformation</strong></a> function with the value of the <em>TokenInformationClass</em> parameter set
        to <strong>TokenMandatoryPolicy</strong>.</li>
</ol>
<p><br></p>
<p><br></p>
<p><br></p><br>
<p></p>