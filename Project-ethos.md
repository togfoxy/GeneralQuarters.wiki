
- community before code
- game focus is on the players experience (make it fun for the player)
- iterative improvements are encouraged. Small iterations brings small improves to the player experience quickly.
- new code/functions needs to be described in an issue and then approved before commencing work
- any functioning code is good code. If it works - it works. (contentious issue, but supports point 1)
- any code not aligning to agreed styles will be accepted but is a candidate for future refactoring
- code in pull requests need comments in the code, even if it's just one line
- questions around how the code works are encouraged. Asking = learning.

## Coding rules

When we code, we follow these rules as best we can:

- don't hide native functions behind custom functions

Don't:
 
`rndnum = love.math.random()`

`local myrandomnumber = rndnum`


Do:

`local myrandomnumber = love.math.random()`




