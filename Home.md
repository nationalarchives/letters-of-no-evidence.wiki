Workflow diagram https://github.com/nationalarchives/letters-of-no-evidence/blob/master/documentation/LNE%20backend%20workflow.png

**User research - front end**
<p>7 user interviews with people who had been through the process and willing to report back</p>

Users primarily - one off users or can be a third party i.e. law firm doing it on someone's behalf

Summary of findings:
* Letters of no evidence are just part of a much larger process of applying for an (Italian) passport which has a large cost involved in itself 
* It is very important to them and they want to be sure it’s right. 
* Here is one of the major referrers to us http://www.conslondra.esteri.it/consolato_londra/en/i_servizi/per_i_cittadini/cittadinanza/cittadinanzadiscendenzauk.html
* When people land on our website it is unclear where to go and I think some people combine it with help via the phone. Please see below for an example of how confusing it can be  
* The naturalisation from which exists does not immediately jump put to them as the form they need – therefore we need to carefully think about the positioning and naming of the new form. People frequently (I think) fill out a records and research enquiry. 
* Naturalisation seems to be a term they are familiar with 
* Alternative names seem to be a key field as people frequently anglicised there name on arrival 
* People tend to want the letter to include place and date of birth. This apparently helps the Italian authorities. Is this something we could/should provide on the letter/ ask for? 
* The email people receive is quite dense and key info is buried. Could we review this as we do the form? 
* There were 2 interesting cases of people wanting a duplicate letter for their sibling. I.e. they want two letters addressed to different people. I’m not sure how frequently requests like this come through.  Do we need to accommodate it somehow? 

**Usability testing of the form** 
<p>3 tested onsite (not familiar with the idea of non nats), 1 remotely (had been through the old process before)
All were able to complete the form.</p>

Limitations: not all were target users and we only tested part of the process

* Struggled with date format as no indication of how it should be formatted [help text updated to address this] 
* Onsite users didn't fully get the title [is this an issue because they were not the intended audience]
* Confusion by 2 over "subject's personal details" - only clarified by the fact that they see contact details below [potentially need help text?]
* Payment info sometimes missed 



**User research and decisions- back end**

<p>There is back and forth clarifying details and not everyone wants a letter hence difficult to go straight into SW as end up with redundant stuff there </p>
<p>We amend the InfoService form and database to have an “additional notes” field that the A&A team can copy notes into – the app will need to then be amended so that it can add this as XML to the existing block of XML . Go with this at present but check if it could break existing forms. Seems the lowest risk option </p>