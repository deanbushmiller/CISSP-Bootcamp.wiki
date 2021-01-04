b1
<p>PLEASE review best practices for Pen testing and be prepared to report on what went wrong with this test.<br></p>
<p>A penetration testing story<br></p>
<ol>  
I am the new help-desk/ junior incident responder at XYZ company. I was walking down the hall and my boss Bob waved me into his meeting. He was in there with a salesperson Sal from ABC penetration testing company. This was his third and final meeting. I knew Bob was about to choose this vendor.  Here is what I heard:
</li><li>Sal "We hire the best prior black hats available every month from a pool of about 10,000 in the piratebay. We have found items like M&A reports for the two largest credit unions in Arlington, Texas. We also did a few reports on-spec and found serious flaws in the way a company handled the online Japanese reverse auctions." Bob seems impressed with Sal.
</li><li>Bob "You asked for the last pen test report and I emailed it to your boss last week. Did he review it so we can set the scope today?"
</li><li>Sal "Yes, he forwarded it on to me." Sal and Bob looked at the report for a few minutes on Sal's iPad. They talked about the items that were not fix from last time (like the Apache Struts bug) and set them out of scope. I noticed the dora-the-explorer stickers and made a comment as he was leaving. Sal's only comment, "yeah my daughter and I swapped iPads by mistake yesterday"
</li><li>The scope of the test was determined and the contract was really short: ABC wilk test the XYZ.com web server and database server that directly supports the webserver in the next 3 days. Sal's brother Al was the only one authorised to contact me and do the testing. ABC was given 2 sets of credentials: a user and customer service account.
</li><li>My job was to capture all the packets to and from the web server for the next 5 days. My job was to take a call from ABC whenever they called, remote into the laptop and turn on the wireshark. My host was a big machine with a stack of drives shoved in it.
</li><li>Day 1- Nothing
</li><li>I get a call from Al saying they are delayed getting started because of another test. Nice! I get a long lunch and go home early.
</li><li>Day 2- Charlie calls
</li><li>Charlie is one of ABC's new testers who calls and asked me for the passwords. "Yeah it is userABC with password of userABC and CSR with a password of csrABC." Charlie says they will start at noon and will be done at 6PM. I turn on my wireshark and go home for the night. I remote in at 8 PM, I see Charlie's IP address is still pounding away. I call and ask how much longer. Charlie says "I need 2 more hours."  Forget waiting around, I am going to bed.
</li><li>Day 3- My laptop dies
</li><li>I go in about 6AM and get to work turning off the capture. Yep, my hard drives are full and Charlie is still at it. He has pivoted to my laptop's IP and is working on our Mail server. I call Charlie and ask if they can stop. "sure, I could not get anything from the web interface and the mail server is yielding nothing. I have set up the phishing attack for your users, I can start fresh tonight"
</li><li>Day 4- Done
</li><li>I am really happy this is over. I have had to restore the customer database three times and our phone lines have been packed with pissed off customers. I call Al to make sure they are done. Yep- He ask me to send over my captures so he can verify a few attacks.
</li><li>Day 5- The report
</li><li>Charlie send the report to me via email. I have to scroll forever to get to the report attachment, it looks like Charlie, Sal, Al and two other people are passing it back and forth to confirm the results. It looks like the indent email forward chain from hell. It looks like a bunch of NMAP/Nessus scans. (I could have done that) I clean it up pull the report, print it, and plop it on Bob's desk. Bob is on to the next thing. He says, "I will get to it next month."
</li><li>Post-mortum
</li><li>I get a call from Charlie. "Hey, do you know if XYZ paid ABC? Will you poke around for me? I never got a check." I connect with Bob trying to be cool about it. "How did you like the report? Do you think we will hire them again?" I can see by our conversation this was a giant waste of time. Oh well, another early lunch for me.
</li>
</ol>