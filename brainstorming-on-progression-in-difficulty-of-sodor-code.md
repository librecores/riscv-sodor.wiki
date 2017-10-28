One thing we'd like to discuss is the progression of Sodor
Sodor's value is being training wheels -- it is simple compared to Rocket
So, one idea is to have a progression of Sodor versions
Start with dead simple version, that has flat memory arrays that are loaded from hex files.
And have a selection of CPU implementations, from micro-coded up to 5 stage
Then, create a second dimension of progression.
at the system level.
So, first add real caches.
then add tilelink between caches, with snooping
10:34 AM
Samuel Falvo II (sam.falvo@gmail.com)
Non sequitor -- anyone know how (on android at least) to mute notifications from this chat w/out leaving it or muting other events? I'm in a meeting, need to be available for work events, but also don't want to lose my place here. 😃
Samuel • 10:33 AM
then add atomic instr support 
A third dimension is code complexity -- Rocket uses cake pattern and it uses sophisticated parameterization system 
It would be awesome to have a progression in that direction, as well..  but not seeing right away how that might be practical, from the standpoint of the amount of work required.. 
10:36 AM
Kritik Bhimani
sodor is now completely on parameterization we just need to find different ways in which could teach the complex ways in which rocket-chip uses through sodor
Kritik • 10:36 AM
Maybe just take one part of sodor, and add the cake pattern to it, showing the hierarchy that piles on top of the end-point.
Okay..
I think one thing that may be important may be to focus on the parameterization system in Sodor.  We did a session on that a few weeks back..  and it was, honestly, not easy to grok.
I feel it may be too advanced to fit with the goal of easy entry.
10:39 AM
vivek nunna (svnunna@gmail.com)
It seems like adding that parameterization feature may be more helpful if it was only introduced in a more advanced version of Sodor..?
10:40 AM
Kritik Bhimani
or we could have different branches with different levels of complexity
Kritik • 10:39 AM
Oh, yes, I like that ☺
10:40 AM
Kritik Bhimani
just like parameterization is currently only there in the fpga branch
Kritik • 10:40 AM
Let's see..  the important things are that code changes in one part get pulled into the other parts..
so, different branches works for that aspect..
Another important thing is mental model for beginners..  so.. maybe if we put "sentinal" files in the directories that make it clear which branch you're in..  that might help.
Right..  
10:43 AM
Kritik Bhimani
just like i have not yet done that but having a branch which points to chisel2 version of sodor so that those who are still on projects using chisel2 can use that as a reference
Kritik • 10:42 AM
Oh..  okay..  interesting..  a web of branches..
If we can figure out a way to make it simple for newbies to keep their head straight about which version of the code they're looking at..  that might be an idea..
For example, some script that does all the cloning..  and it make several directories, and checks out a different branch in each directory..
That way, a person has visual and spatial way to progress between versions.
Does that make sense?
10:45 AM
Kritik Bhimani
Ya that would be better than branches since one negative point is that if a bug is found in one that could lead to changes in other branches and it might become difficult to maintain all of them
Kritik • 10:45 AM
The thing is about getting lost..  I, myself, find it confusing often, losing track of which version I have checked out..
Right..  the branch idea is good because we can merge bug fixes into the other branches.
10:47 AM
Kritik Bhimani
or it may not be difficult to maintain them all. i am not sure about this
Kritik • 10:46 AM
Carl Hewitt
But branches are easy to get lost in, and easy to get confusing..  losing track of which one is currently checked out.
10:48 AM
Kritik Bhimani
i thinking we are thinking to ahead and at present there are way too less features that sodor supports
Kritik • 10:47 AM
So, the best of both could be by having a file in every directory whose name is the name of the branch.  When you check out a new branch, all these file's names change.  So it's always clear.  That could be automatic with a simple script -- create those files in all directories of a given branch.
Another approach could be a script that creates a directory for each branch, then does a separate clone into each directory, then checks out a particular branch in each directory.
Or, we could do both, just to be double sure ☺
Right..  we don't have a bunch of feature yet..  I just hate to paint into a corner, and look back and wish I'd done some thinking up front ☺
It may be worth a few minutes of thinking now, to see if we can find something really simple to solve the problem..?