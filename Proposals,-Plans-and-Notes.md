Downstream notes, proposals, plans, ruminations, "brain-storming"

* more and more clear comments
* method(s) of CRUD for hosts.txt (other than ssh to use text editor on hosts.txt)
* if HTTP get "ping" fails without any HTTP code (tcp connect failure) THEN do a fall-back regular ping on the hostname (e.g., is the host up, but apache is down)
* Intent: Enumerate registered (network|node|IP|address) aliases
* Create settingsmeta.json for hosts set, and provide a merge/concat of local hosts.txt with those
* Intent: "extended ping" intent/option (maybe evene automatic after initial ping results come back) with 10 packets, report back percentage dropped, max and avg ping, etc.
* Intent: "ping watch" intent where mycroft will create a background task to execute every 30 seconds, for a duration of 1 hour or less, notifying user IFF a drop is detected. Accumulate stats and give final report at end of watch.
	if already down, mycroft asks if he should keep watch for node coming up. then same thing in reverse.

* line 53: parse and give some detail. at a minimum, we should report:
  * (512, 'ping: horkl.com: Name or service not known')
	this is not a "ping" problem per se, but name resolution. But we should tell the user that.

* if "no registered network alias matches that name" then maybe make one medium effort to see if user gave too much, but reasonable
  * as in : google.com use the hosts list to search for first-word-match/left-side-match.

