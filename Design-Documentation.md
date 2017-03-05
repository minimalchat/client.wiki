These pages are intended to elaborate on the design decisions and feature-set built and/or planned for the Embedded Client script (mnml-client)

<style type="text/css">table tr, table td, table th { border: 0; }</style>
<table border="0" style="border-color:#ffffff;"><tr style="border-color:#ffffff;">
<td style="border-color:#ffffff;" valign="top">
<h2>Lifecycle</h2>
<ol>
<li>Page Load</li>
<li>DOM Content Loaded</li>
<li>Socket attempts connection to API server</li>
<li>Closed state rendered</li>
<li>Socket recieves Operator message or canned initiator</li>
<li>Callout state rendered</li>
<li>User interacts with Client: click, touch</li>
<li>Open state rendered</li>
<li>User interacts with Input box, click, keydown, keypress, etc</li>
<li>Socket sends/recieves messages to and from the Operator</li>
</ol><br />
<span><i>i</i> Disconnection attempts to reconnect 10 times before giving up</span></td>
<td style="border-color:#ffffff;"><img src="http://mnml.chat/images/lifecycle.png" style="float:right" /></td>
</tr></table>
<table><tr>
<td colspan="2"><h2>Wireframes & States</h2>
<img src="http://mnml.chat/images/wireframe-client-states.png" /></td>
</tr></table> 

### Terminology
**User**

Referring to the current user browsing a Minimal Chat enabled webpage, Also referred to as the website visitor.

**Operator**

The Operator is the person, bot, or integration that receives the communication sent through the Embedded client
script

**Browser/Embedded Client**

Browser client or Embedded client is the Minimal Chat script added to the bottom of a webpage

