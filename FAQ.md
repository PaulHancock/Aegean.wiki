Frequently Asked (and answered) Questions:

Q: Why ....
* A: Read the [[docs|home]].

Q: Ok but ...
* A: Read the [[FAQ|FAQ]].

Q: I have a problem with ...
* A: Look for it in the known [[issues|https://github.com/PaulHancock/Aegean/issues]], or submit a new one.

Q: So none of the above are helping.
* A: Send me an email.

Q: <insert program here> isn't working right at all. I get lots of errors, or no errors, or simply just the wrong output.
* A: This is know as a 'mixed-up python install'. It occurs when more than one version of python is installed on your system, and the different versions are interacting with each other in unknown and undocumented ways. Users with this problem have found success by:
  * Using a [[virtualenv|http://docs.python-guide.org/en/latest/dev/virtualenvs/]] to keep the modules loaded to the system version of python, and the user version of python separate.
  * Using Anaconda to do the same.
* A: This problem is not specific to Aegean, there is something wrong with the way that python is installed or linked on your system. You'll eventually run into strange errors with other codes as well.