<ol> 
<p>All content is the property of the original sourced author – Case concept is Property of ExpandingSecurity.com please see VMLT.com website for input of case data and analysis techniques.</p>
<p>NOTE: You are a CISO for STATE OF TEXAS<br></p>
<p>SOURCE: https://www.crn.com/news/security/connectwise-tool-used-as-entry-point-in-texas-ransomware-attack<br></p>
<p>These articles have been snipped- Pleas read to stop point for class<br></p>
    <li>An on-premises version of ConnectWise Control was used to seed the endpoints in a ransomware attack in Texas last month, and ConnectWise is working with law enforcement as it investigates how the attack happened and who carried it out, ConnectWise
        Chief Information and Security Officer John Ford told CRN.</li>
    <li>In the case of the Aug. 16 Lone Star State ransomware attack—which resulted in portions of 22 town and county networks being locked behind encryption keys—Ford said that because the MSP partner used an on-premises version of ConnectWise Control he
        isn’t sure if it had the most up-to-date version of the product, if it had multifactor authentication turned on, or if it was vigilant with patches.</li>
    <li>“We literally don’t have any access to the logs or the configuration,” Ford said. “Unless they call us and ask us for support, we don’t have the ability to see that. I wasn’t trying to be intentionally vague. I’m sure that in the investigation that
        is going on those logs will be collected. It’s possible at some point that ConnectWise will have availability to that. We just don’t have the data, unfortunately.”</li>
    <li>With an increasing number of attackers using the power of remote access tools, ConnectWise—which has been leading an industrywide effort to educate and secure MSPs from the scourge of ransomware—has opted as of Oct. 1 to implement multifactor authentication
        by default.</li>
    <li>Ford said while requiring multifactor authentication (MFA) by default as opposed to sitting on the system as an option could create some “abrasion” among customers, it’s “the right thing to do.”</li>
    <li>“We’ve been stressing for quite some time, for a year, maybe two, the need to use MFA and to enable it, but given the velocity and changes to the threat environment, we no longer can rely on some of the folks to make that decision so we’re making
        it for them,” he said. “The question of whether it’s too late or not, I wouldn’t think so. I think you’ll see some of our competitors and non-competitors in other industires all moving towards this approach. It’s really tough when you force something
        down on your partners because that’s generally not what you want to do. A lot of our partners use MFA on their own.”</li>
    <li>ConnectWise is hardly alone when it comes to falling victim to hackers. Webroot, Kaseya, Continuum and NinjaRMM all have MSPs that have been hit and their products hijacked by bad actors who have flipped ill-gotten credentials to cash.</li>
    <li>“I’ve been chatting with some of my peers. Last year at this time you might hear about one a month,” Ford said. “There’s well over three dozen MSPs who are hit right now as you and I are on the phone, and there are more coming. Those are the ones
        we know about. Not to mention the ones we don’t.”</li>
    <li>When looked at industrywide, in the second quarter of 2019 the average ransom payment increased 184 percent to $36,295, compared with $12,762 in the first quarter of 2019, according to Coveware, a cybersecurity company that helps mitigate damage after
        a ransomware attack.</li>
    <li>The monetary incentives are so huge, in fact, that ransomware as an industry is beginning to take the shape of a dark reseller channel with software vendors carving out sales perks for their top infectors, Ford said.</li>
    <li>“So what they’ve done is they’ve said, ‘Hey, I’m going to give you this malware that you can execute on any of your customers, and if you get a certain number of endpoints you get to keep 85 percent of whatever the ransom is and we’ll only take 15%.
        But if you get less than that, we want to take 35 percent,’” Ford said. “They not only have a channel and have partners, they have tech support. They have 1-800 numbers that can be called where if you are having a problem, they will walk you through
        it. … There’s really no reason to stop doing this until someone or something presents a barrier.”
    </li>
    <li>As much as the company has been battered by the spike in ransomware attacks nationwide, ConnectWise has moved to become recognized as a leader in best security practices and educating MSPs about the risks to their networks, said Ford.</li>
    <li>ConnectWise recently said that it is forming a Technology Solution Provider Information Sharing and Analysis Organization to “join hands with all of the vendors out there.”</li>
    <p><b>STOP READING FOR CLASS<b/><p/>
    <li>Techical details from Infraguard</li>
    <li>This is new information that we have asked to be able to share specifically with this group.&nbsp; The MSP was using a Remote Monitoring and Management product called ScreenConnect (now called ConnectWise).&nbsp; This software gave administrative
        rights to the machines it was installed on.&nbsp; We learned on Monday it has been used in another event (non-governmental) that has not yet made it into the public domain.&nbsp; Other RMM tools we've seen reports on having been used in other
        events are Kaseya, Continuum, Webroot and NinjaRMM.&nbsp; </li>
    <li>The State of Texas has released the following statement on the ransomware event affecting several entities within the state.</li>
    <li>"The attack in Texas was limited to the customers of a private sector IT managed service provider through their remote management system.&nbsp; The Texas Emergency Operations Center has identified and engaged with all potential targets for this event.&nbsp;
        </li>
    <li>Of note and particularly sensitive to the investigation, there were two methods of delivering the Sodinobiki ransomware. The first was a 2-stage malware with a timing mechanism built into the attack. The malware was contained in memory and was set
        to keep a PowerShell process running for 10 days while the ransomware ran. Texas was fortunate that the second stage had some errors and the script failed. Within 40 minutes they changed tactics and moved to a Nullsoft wrapped executable file.
        If the first script had worked, it would have been extremely difficult to find the malware, and anti-virus would not have stopped it. To detect the first attack, you should monitor PowerShell usage and any downloads from Pastebin.&nbsp; </li>
    <li>More information on the Sodinobiki ransomare can be found in the attached TLP: Green FBI Private Industry Notification and TLP: Amber Malware Analysis Report.</li>
    <li>#4</li>
    <li>https://www.insurancejournal.com/news/southcentral/2019/09/10/539237.htm</li>
    <li>Texas authorities say they aren’t aware of any money paid to hackers who used ransomware to target more than 20 communities last month.</li>
    <li>The Texas Department of Information Resources said in a statement that more than half of the local governments hit by ransomware in August have returned to normal operations. The department didn’t detail what the remaining governments are doing to
        recover from the attacks.</li>
    <li>Federal authorities are still investigating.</li>
    <li>The statement didn’t provide any information about the hackers’ demands or explain how the local governments were compromised. The department has said it’s likely the “coordinated” attacks came from a single source.</li>
    <li>Ransomware is a type of malware, or malicious software, typically spread through emails containing links or attachments that encrypt a user’s files or systems, preventing them from accessing the information.</li>
    <li>#5</li>
    <li>https://dir.texas.gov/View-About-DIR/Article-Detail.aspx?id=213</li>
    <li>Update on Texas Local Government Ransomware Attack</li>
    <li>Sep 05 2019</li>
    <li>AUSTIN – While the federal investigation into this ransomware attack continues, the Texas Department of Information Resources (DIR), as the agency that led the state’s response to this event, can provide the following updated information on the event.</li>
    <li>In the early morning hours of August 16, 2019, more than 20 entities in Texas reported a ransomware attack. The majority of these entities were smaller local governments.
    </li>
    <li>As a result, the State Operations Center (SOC) was activated to Level II Escalated later that morning.</li>
    <li>By 7:00 pm on Friday, August 23rd, 2019, all impacted entities had transitioned from assessment and response to remediation and recovery with business-critical services restored.</li>
    <li>The transition to remediation and recovery signals the end of the State of Texas' response from the State Operations Center.</li>
    <li>More than half of the impacted entities are back to operations as usual.</li>
    <li>DIR is scheduling follow-up visits with the impacted entities to ensure their rebuild efforts have been successful.</li>
    <li>DIR is unaware of any ransom being paid in this event.</li>
</ol>